|             | |
|-------------|---|
| Feature     | Rate Limiting and Throttling |
| Submitted   | 2026-11-26 |
| Accepted    | No |
| Issue       | [KTOR-8024](https://youtrack.jetbrains.com/issue/KTOR-8024), [KTOR-8103](https://youtrack.jetbrains.com/issue/KTOR-8103), [KTOR-9534](https://youtrack.jetbrains.com/issue/KTOR-9534), [KTOR-6248](https://youtrack.jetbrains.com/issue/KTOR-6248) |
| Preceded by | |
| Followed by | |

### Contents

1. [Summary](#summary)
2. [Motivation](#motivation)
3. [Current Solutions](#current-solutions)
4. [Design Overview](#design-overview)
5. [Design and Technical Details](#design-and-technical-details)
6. [Drawbacks](#drawbacks)
7. [Advantages](#advantages)
8. [Open Questions](#open-questions)
9. [Future Directions](#future-directions)

<hr />

# Summary
[summary]: #summary

Improve server-side rate limiting in Ktor by adding a limiter that refills its bucket gradually, by giving Ktor users access to rate limiter stats, and by using `kotlin.time`. Add client-side rate limiting and throttling to control how often requests are sent.

# Motivation
[motivation]: #motivation

The server rate limiter has just one refill policy: the whole bucket is refilled at once after a set time. Gradual refills would let requests start again sooner and keep the load steadier ([KTOR-8024](https://youtrack.jetbrains.com/issue/KTOR-8024)).

One of the requested features is exposing rate limiter stats to show end users how much of their limit is left and track where and when limits are reached. Most of the classes that hold these stats are internal, so the stats are hard to get today ([KTOR-8103](https://youtrack.jetbrains.com/issue/KTOR-8103)).

Rate limiters track time with a lambda that returns `getTimeMillis()` by default and can be replaced in tests to use fake time. The types in `kotlin.time` are a better fit for both tracking time and setting fake time in tests ([KTOR-9534](https://youtrack.jetbrains.com/issue/KTOR-9534)).

Ktor Client has no built-in support for rate limiting or throttling, so users have to develop their own solutions or use third-party plugins to control how often requests are sent ([KTOR-6248](https://youtrack.jetbrains.com/issue/KTOR-6248)). Building this into Ktor would let the client share rate limiting code with the server, so both gain from the same changes and fixes.

# Current Solutions
[current-solutions]: #current-solutions

## Server

Users can introduce a rate limiter with gradual refills by implementing the `RateLimiter` interface. This gives them control over the refill policy but requires them to write and test the code.

The plugin has no public API to expose stats of its rate limiters, so the users cannot query them through the plugin.

Users can track time with `kotlin.time`, but they must wrap it in a `() -> Long` lambda and convert time values to milliseconds to fit the current API.

## Client

The [Ktor Client Throttle plugin](https://github.com/brudaswen/ktor-client-throttle) lets users set how many requests the client can send, how often the limit resets, and whether to retry when the limit is reached. Its [last release](https://github.com/brudaswen/ktor-client-throttle/releases/tag/1.0.0) was on October 29, 2025, about a year ago.

On the JVM, [Resilience4j's Kotlin support](https://resilience4j.readme.io/docs/getting-started-4) lets users cap how many times a suspend function can be called in a given time span and delay calls when that cap is reached. Using it with Ktor Client requires manual integration. It supports only full resets at fixed intervals, with no option for gradual refills.

# Design Overview
[design-overview]: #design-overview

Pain points:

- **Refill choice:** The server has only one built-in refill policy, so users who need gradual refills must implement their own.
- **Stats access:** Ktor users cannot query stats to show end users if they have hit their limit, or to track which routes hit limits, how often, and when.
- **Time handling:** Raw `Long` timestamps do not express their time unit or clock source, which makes time math prone to errors. Using wall-clock timestamps to measure elapsed time may lead to refills being affected when the system clock is adjusted.
- **Client support:** Ktor Client has no built-in rate limiting or throttling, so users must add a third-party plugin or implement the plugin themselves.
- **Separate APIs:** Users who need rate limiting on both the client and server must work with different APIs and refill rules, and may need to duplicate custom logic.

Outline:

- **Shared core:** Move the rate limiter API and shared code into a module that both client and server plugins can use.
- **Provider setup:** Rate limit providers can be applied to routes the same way as typed `Authentication` providers do.
- **Refill policies:** Keep the current full refill policy and add gradual refills.
- **Stats API for the Server:** Let each rate limiter expose its current state and add Micrometer metrics support to track use over time. Ktor users can also subscribe to rate limiting events to store their own stats.
- **Time handling:** Use `kotlin.time` types and a monotonic time source to measure elapsed time, with support for fake time in tests.
- **Client plugin:** Add rate limiting and throttling, with a choice to reject requests or wait when the limit is reached and an ability to set a maximum wait time per provider, with per-request overrides for selected providers.

# Design and Technical Details
[design-and-technical-details]: #design-and-technical-details

## Shared RateLimiter Interface

Move `RateLimiter` to the `io.ktor.ratelimit` package in the shared `ktor-rate-limit` module so both client and server plugins use the same interface.

A rate limiter uses tokens to track how many requests it can allow, and its refill policy sets when new tokens become available. The interface has two suspend functions:

```kotlin
public suspend fun tryConsume(tokens: Int = 1): State
public suspend fun snapshot(): RateLimiterSnapshot
```

The `tryConsume` is the existing method moved from the server's `RateLimiter` interface. It tries to consume the requested number of tokens and returns `State.Available` with the state after consumption, or `State.Exhausted` if there are not enough tokens.

The client and server plugins decide how to handle an exhausted limiter, such as rejecting the request or waiting before trying again.

The `snapshot` method reads the limiter's current quota without consuming tokens. It throws `UnsupportedOperationException` by default so existing custom server rate limiters can keep working without implementing it. All built-in rate limiters implement this method.

## Shared Types

The types in this section live in the `io.ktor.ratelimit` package in the shared `ktor-rate-limit` module.

`RateLimitName` labels a provider for diagnostics. On the server, it labels providers in rate limit events and metrics; on the client, it identifies the provider in `RateLimitRejectedException`. `RateLimitName` is not used to select providers or look them up. Provider names are optional: when omitted, Ktor generates a unique name for the server or client, such as `server-rate-limit-1` or `client-rate-limit-1`. Explicit names must be unique within that server or client. `RateLimitName.global` is reserved for the global provider. The old server `RateLimitName` is deprecated; the `rateLimit` functions that create providers on the server and client take an optional `String` provider name.

```kotlin
@JvmInline
public value class RateLimitName(public val name: String) {
    public companion object {
        public val global: RateLimitName
    }
}
```

`RateLimiterKey` combines the provider name and request key to identify a limiter.

```kotlin
public class RateLimiterKey(
    public val providerName: RateLimitName,
    public val key: Any,
)
```

`State` represents a result of trying to consume tokens. `Available` means the limiter had enough tokens for the request. `Exhausted` means it did not and the bucket is exhausted.

```kotlin
public sealed class State {
    public class Available(
        public val remainingTokens: Int,
        public val limit: Int,
        // The time when the bucket becomes full.
        public val fullRefillAt: Instant,
    ) : State()

    public class Exhausted(
        // The duration until enough tokens are available for the request.
        public val toWait: Duration,
    ) : State()
}
```

`RateLimiterSnapshot` holds the number of tokens left and the maximum number the limiter can hold.

```kotlin
public class RateLimiterSnapshot(
    public val remainingTokens: Int,
    public val limit: Int
)
```

The client plugin throws `RateLimitRejectedException` when a request could not get enough tokens within its maximum wait time.

```kotlin
public class RateLimitRejectedException(
    // The maximum time the request was allowed to wait for tokens
    public val maxWaitTime: Duration,
    message: String,
    // The name of a provider that rejected the request, or null if unknown
    public val providerName: RateLimitName? = null,
) : IllegalStateException(message)
```

## Providers and Rate Limiters

A provider is a handle that creates rate limiters based on request keys. The handle can be created with the `rateLimit` method on the server or client, then applied directly to routes or requests.

The request key groups requests that share a rate limiter. For example, if the key is a user ID, the limiter refills 10 tokens in full every minute, and each request's weight is 1, then each user can make up to 10 requests per refill period.

Both client and server providers have four main properties:

- **Name:** A label used in events, metrics, and client rejection messages. It is optional; Ktor generates a unique name when omitted.
- **Request key:** A function that calculates the key from the request.
- **Limiter factory:** A function that creates a rate limiter for each distinct key.
- **Request weight:** A function that calculates how many tokens the request consumes.

Key and weight functions accept `ApplicationCall` on the server and `HttpRequestBuilder` on the client.

The default weight is 1, and a weight of 0 uses no tokens. Both plugins throw `IllegalArgumentException` if `requestWeight` returns a negative value, before the request reaches that provider's limiter.

Requests with equal keys share the same limiter within a provider. By default, the request key is the same (`Unit`) for all requests within a provider, so they share one rate limiter.

A provider can be applied by invoking its handle in a suitable context. On the server, the handle can be invoked within a route block to apply the provider to the routes declared in that block. On the client, the handle can be invoked in a request builder to select the provider for that request.

Applying the same provider to several routes or requests makes them share one limiter per request key. A handle can only be used with the server or client that created it.

More than one provider can be applied to a route or a request. On the server, nested providers are applied in parent-to-child order. On the client, selected providers are applied in the call order. The global provider runs first. Applying the same handle multiple times has no additional effect.

A global provider is configured separately. On the server, installing the `RateLimit` plugin is optional, unlike on the client, where it is required before creating or using providers.

## Incremental Refill ([KTOR-8024](https://youtrack.jetbrains.com/issue/KTOR-8024))

Propose to add an incremental refill policy to the shared module, so both client and server providers can use it.

The existing `DefaultRateLimiter` restores all tokens at once after each `refillPeriod`. The new `IncrementalRefillRateLimiter` adds 1 token every `refillInterval` instead:

```kotlin
val fullRefill = RateLimiter.default(limit = 10, refillPeriod = 50.seconds)
val incrementalRefill = RateLimiter.incrementalRefill(limit = 10, refillInterval = 5.seconds)
```

If all 10 tokens are spent at once, the full refill limiter has no tokens until the 50-second period ends. With incremental refills, one token is added after 5 seconds, another after the next 5 seconds, and so on.

When `tryConsume` cannot consume enough tokens for a request, it returns `State.Exhausted` with a `toWait` duration. For full refills, `toWait` is the duration needed to refill the whole bucket; for incremental refills, it is the duration needed to replenish enough tokens for the request to proceed.

### Server Example

In the following code snippet, the login provider allows each IP address make up to 5 login attempts at once, replenishing one attempt every 30 seconds:

```kotlin
val login = rateLimit(name = "login") {
    incrementalRefillRateLimiter(limit = 5, refillInterval = 30.seconds)
    requestKey { call -> call.request.origin.remoteAddress }
}

routing {
    login("/login") {
        post {
            // Check credentials and respond
        }
    }
}
```

### Client Example

In the following code snippet the client sends up to 10 requests to a weather API at once, replenishing one token every second. When no tokens are left, requests wait up to 2 seconds before failing with `RateLimitRejectedException`:

```kotlin
val client = HttpClient {
    install(RateLimit)
}
val weather = client.rateLimit(name = "weather") {
    incrementalRefillRateLimiter(limit = 10, refillInterval = 1.seconds)
    maxWaitTime = 2.seconds
}

client.get("https://weather.example.com/forecast?city=London") {
    weather()
}
```

## Time Handling with kotlin.time ([KTOR-9534](https://youtrack.jetbrains.com/issue/KTOR-9534))

Server rate limiters currently use a `() -> Long` lambda, which returns `getTimeMillis()` by default, for both refill timing and timestamps. Tests replace it to supply fake time. A `Long` timestamp carries no time unit, and conversion between units is error-prone. Using the system clock to measure elapsed time can affect refills when the system clock is adjusted.

Propose to use `TimeSource.WithComparableMarks` to measure elapsed time for refills and `Clock` to supply timestamps for response headers. By default, these are `TimeSource.Monotonic` and `Clock.System`. The only timestamp in the shared limiter API is `RateLimiter.State.Available.fullRefillAt`, an `Instant` produced from `Clock`.

The `RateLimiter.default()` and `RateLimiter.incrementalRefill()` factories and their provider configuration helpers (`rateLimiter` and `incrementalRefillRateLimiter`) accept optional `timeSource` and `clock` parameters on the client and server.

Tests can use `TestTimeSource` to advance refill time without waiting. This is an updated version of the existing `testNestedRateLimitsWithSameNameAndTimeSource` server test:

```kotlin
@Test
fun testRefillWithFakeTime() = testApplication {
    val timeSource = TestTimeSource()
    application {
        val hello = rateLimit {
            rateLimiter(limit = 1, refillPeriod = 5.seconds, timeSource = timeSource)
        }
        routing {
            hello {
                get("/hello") { call.respondText("Hello") }
            }
        }
    }

    assertEquals(HttpStatusCode.OK, client.get("/hello").status)
    assertEquals(HttpStatusCode.TooManyRequests, client.get("/hello").status)
    timeSource += 5.seconds
    assertEquals(HttpStatusCode.OK, client.get("/hello").status)
}
```

Tests that check timestamps can also supply a custom `Clock`. Advancing the time source controls refills, while the clock controls the timestamps.

Propose deprecation of the old server overloads that take `clock: () -> Long`. Existing user code that passes only `limit` and `refillPeriod` parameters will select the new overload by default.

## Server Stats ([KTOR-8103](https://youtrack.jetbrains.com/issue/KTOR-8103))

### Showing quota for the user

One of the use cases is to let an app show a user's remaining quota without consuming tokens. Propose `RateLimitProvider.getRateLimiter(key)` to get the limiter for a request key, creating it if it does not exist yet. For the global provider, use `Application.getGlobalRateLimiter(key)`. The shared `RateLimiter` interface has a `snapshot()` method that returns the number of tokens left and the maximum number the bucket can hold.

The following code snippet shows how to let each signed-in user download up to 10 reports in each one-hour refill period and check how many downloads they have left. Authentication is assumed to be configured:

```kotlin
val reports = rateLimit(name = "reports") {
    rateLimiter(limit = 10, refillPeriod = 1.hours)
    requestKey { call -> call.principal<UserIdPrincipal>()!!.name }
}

routing {
    authenticate {
        reports {
            get("/reports/download") {
                // Generate and send the report
            }
        }
        get("/reports/quota") {
            val userId = call.principal<UserIdPrincipal>()!!.name
            val quota = reports.getRateLimiter(userId).snapshot()
            call.respondText("${quota.remainingTokens} of ${quota.limit} downloads left")
        }
    }
}
```

Both routes use the same user ID as the key. The quota route is outside the `reports` block, so checking the quota spends no tokens and still functions after the user reaches the limit.

To read the user's quota, we need the same rate limiter object that limits their other requests. If the rate limiter doesn't exist yet, we need to create it. However, the deprecated factory takes an `ApplicationCall`, and we cannot reliably use the `ApplicationCall` from a quota request to identify the rate limiter for the other endpoints, since those call objects may differ. We therefore propose `rateLimiterFactory { key -> ... }` to create limiters from the request key alone. The key must contain all the data needed to create the limiter, so `reports.getRateLimiter(userId)` can create it if needed and the provider can reuse it for requests with the same key. We would deprecate the old `rateLimiter { call, key -> ... }` overload and keep it as a fallback when handling requests subject to limit.

The `RateLimitProvider.getRateLimiter()` method throws `IllegalStateException` if the limiter doesn't exist yet and the provider uses only the deprecated factory. To allow `RateLimitProvider.getRateLimiter(key)` to create a missing limiter, users must migrate their custom limiters to the shared `RateLimiter` interface and configure `rateLimiterFactory`, which receives only the request key.

### Collecting Server Stats

Backend teams need to track when and how often requests hit rate limits on each route, for example, to decide if those limits need to change.

The server rate limit interceptors emit `RateLimitEvent` through `Application.monitor` each time a limiter allows or rejects a request. Each provider applied to a request raises one event.

```kotlin
// Event definition used with the application's Events instance (Application.monitor).
public val RateLimitEvent: EventDefinition<RateLimitEventData> = EventDefinition()

// Represents the data carried by the event.
public sealed class RateLimitEventData(
    public val limiter: RateLimiterKey,
    public val route: Route?,
    public val method: HttpMethod,
) {
    public class Allowed(
        limiter: RateLimiterKey,
        route: Route?,
        method: HttpMethod,
        public val tokensLeft: Int,
        public val tokensTotal: Int,
        public val fullRefillAt: Instant,
    ) : RateLimitEventData(limiter, route, method)

    public class Rejected(
        limiter: RateLimiterKey,
        route: Route?,
        method: HttpMethod,
        public val toWait: Duration,
    ) : RateLimitEventData(limiter, route, method)
}
```

The `limiter` property identifies the provider and request key. `route` is the selected route, or `null` when the limiter runs before routing, as with the global provider. `fullRefillAt` is the time when the bucket becomes full. The unlimited limiter uses `Instant.fromEpochMilliseconds(Long.MAX_VALUE)`. `toWait` is the duration until enough tokens are available for the rejected request. `Allowed` and `Rejected` correspond to `RateLimiter.State.Available` and `RateLimiter.State.Exhausted`.

The following example uses `RateLimitEvent` to count rejections by route and reports the counts.

```kotlin
val rejectionsByRoute = java.util.concurrent.ConcurrentHashMap<String, Long>()

monitor.subscribe(RateLimitEvent) { event ->
    if (event !is RateLimitEventData.Rejected) return@subscribe
    val path = event.route?.path() ?: return@subscribe
    rejectionsByRoute.merge(path, 1L) { count, increment -> count + increment }
}

routing {
    get("/stats/rejections") {
        val stats = rejectionsByRoute.entries.joinToString("\n") { (path, count) ->
            "$path: $count"
        }
        call.respondText(stats)
    }
}
```

The handler increments the count for each `Rejected` event that has a route. `ConcurrentHashMap` keeps those updates safe when several requests arrive at once.

### Micrometer Metrics

The Micrometer integration lets backend teams track rate limit metrics alongside their other server metrics. They can collect the metrics with [Prometheus](https://prometheus.io/) and view them in [Grafana](https://grafana.com/oss/grafana/), or send them to [Datadog](https://www.datadoghq.com/). They can compare rejection rates by route over time and set alerts when rejections spike.

The new `ktor-server-rate-limit-micrometer` module provides `RateLimitMetrics`, a Micrometer binder. When bound to a registry, it subscribes to `RateLimitEvent` and updates the registry's metrics each time a limiter allows or rejects a request.

The following example limits requests to `/inventory` and exposes rate limit metrics at `/metrics` for Prometheus to collect.

```kotlin
val prometheusRegistry = PrometheusMeterRegistry(PrometheusConfig.DEFAULT)
val inventory = rateLimit(name = "inventory") {
    rateLimiter(limit = 10, refillPeriod = 1.minutes)
}

install(MicrometerMetrics) {
    registry = prometheusRegistry
    meterBinders += RateLimitMetrics(monitor)
}

routing {
    inventory {
        get("/inventory") {
            // Inventory response
        }
    }

    get("/metrics") {
        call.respondText(
            prometheusRegistry.scrape(),
            ContentType.Text.Plain.withParameter("version", "0.0.4"),
        )
    }
}
```

Prometheus regularly scrapes the server's `/metrics` endpoint. Grafana can use the Prometheus server as a data source to plot rejection rates by route over time.

`RateLimitMetrics` uses two meter names by default.

- `ktor.rate.limit.requests` is a counter that increments each time a rate limiter allows or rejects a request.
- `ktor.rate.limit.retry.after` is a timer that records the retry delay that the limiter reports for rejected requests. It can be used to spot routes with long retry delays and review their limits or refill policies.

Both meters have `limiter`, `route`, and `method` tags. The `limiter` tag stores the provider name. The global limiter runs before routing, so its `route` tag is `n/a`. The request counter also has a `result` tag with the value `allowed` or `rejected`.

`RateLimitMetrics` accepts an event monitor and an optional configuration lambda with a `RateLimitMetricsConfig` receiver.

```kotlin
public class RateLimitMetrics(
    monitor: Events,
    configure: RateLimitMetricsConfig.() -> Unit = {},
) : MeterBinder

@KtorDsl
public class RateLimitMetricsConfig {
    public var metricName: String = "ktor.rate.limit"
    public fun addTag(key: String, value: (RateLimitEventData) -> String)
}
```

The `metricName` property sets the prefix for the rate limit meter names. The `addTag()` method adds a custom tag. Custom tags work best with a small set of values because each distinct tag combination creates a separate time series.

The following example adds an `api_version` tag so a Grafana dashboard can show separate rejection rates for `/v1` and `/v2` during a rollout.

```kotlin
install(MicrometerMetrics) {
    meterBinders += RateLimitMetrics(monitor) {
        metricName = "catalog.rate.limit"
        addTag("api_version") { event ->
            val version = event.route?.path().orEmpty().trimStart('/').substringBefore('/')
            if (version == "v1" || version == "v2") version else "other"
        }
    }
}
```

## Client Rate Limiting and Throttling ([KTOR-6248](https://youtrack.jetbrains.com/issue/KTOR-6248))

An app can exceed an API’s request quota when it sends several requests to it at once. The client `RateLimit` plugin lets the app control how often it sends requests and choose if a request should wait or fail when the limit is reached. It also honors response headers such as `Retry-After` by delaying further requests to the same origin.

The new `ktor-client-rate-limit` module provides the client `RateLimit` plugin. The plugin uses the shared limiter API, supports a global provider and server cooldowns, and lets requests select providers created with `HttpClient.rateLimit`.

```kotlin
@KtorDsl
public class RateLimitConfig {
    // Sets the global provider.
    public fun global(block: RateLimitProviderConfig.() -> Unit)
    // Sets how to delay further requests based on the server response
    public fun serverCooldown(extract: suspend (HttpResponse) -> Duration?)
}
```

The `global()` method takes a configuration lambda with the `RateLimitProviderConfig` class as the receiver.

```kotlin
@KtorDsl
public class RateLimitProviderConfig internal constructor() {
    public var maxWaitTime: Duration = 5.seconds
    public fun requestKey(block: suspend (HttpRequestBuilder) -> Any)
    public fun requestWeight(block: suspend (HttpRequestBuilder, key: Any) -> Int)
    public fun rateLimiterFactory(factory: (key: Any) -> RateLimiter)

    public fun rateLimiter(
        limit: Int,
        refillPeriod: Duration,
        timeSource: TimeSource.WithComparableMarks = TimeSource.Monotonic,
    )

    public fun rateLimiter(
        limit: Int,
        refillPeriod: Duration,
        clock: Clock,
        timeSource: TimeSource.WithComparableMarks = TimeSource.Monotonic,
    )

    public fun incrementalRefillRateLimiter(
        limit: Int,
        refillInterval: Duration,
        timeSource: TimeSource.WithComparableMarks = TimeSource.Monotonic,
    )

    public fun incrementalRefillRateLimiter(
        limit: Int,
        refillInterval: Duration,
        clock: Clock,
        timeSource: TimeSource.WithComparableMarks = TimeSource.Monotonic,
    )
}
```

The `HttpClient.rateLimit` function creates a provider and returns a handle. The `RateLimit` plugin must be installed before creating or using a handle. A handle can only be used with the client that created it.

```kotlin
public fun HttpClient.rateLimit(
    name: String? = null,
    configure: RateLimitProviderConfig.() -> Unit,
): RateLimitProvider

public class RateLimitProvider {
    public val name: RateLimitName

    context(request: HttpRequestBuilder)
    public operator fun invoke(configure: RateLimitRequestConfig.() -> Unit = {})
}
```

The global provider applies to every outgoing request attempt. Invoking the handle returned by `client.rateLimit` in a request builder makes that provider apply to the request, so the request can be sent only if the provider's rate limiter allows it. A request can select several providers, and the selection carries over to retries and redirects. Applying the same provider more than once has no additional effect.

The plugin tries to consume tokens from the global provider first, then from each selected provider in the order they were selected. For each provider, the request key identifies the limiter and the request weight determines how many tokens to consume. The client sends the request only after all applicable limiters allow it. If a later limiter rejects the request, tokens consumed by earlier limiters stay spent.

The server applies the same model to incoming requests, with routes selecting which providers apply after the global provider if configured.

The following example sends search requests as new queries arrive. The catalog API client has a global limit of 100 requests per minute, and the search limiter starts with 20 tokens and replenishes one every 3 seconds. Each search that passes both limits uses one token from each limiter.

```kotlin
val client = HttpClient {
    install(RateLimit) {
        // Applies to every outgoing request.
        global {
            rateLimiter(limit = 100, refillPeriod = 1.minutes)
        }
    }
}

// Applies only to requests that select this provider.
val search = client.rateLimit(name = "search") {
    incrementalRefillRateLimiter(limit = 20, refillInterval = 3.seconds)
}

suspend fun observeSearchQueries(
    queries: Flow<String>,
    showResults: suspend (String) -> Unit,
) {
    queries.collectLatest { query ->
        val response = client.get("https://api.example.com/search") {
            parameter("q", query)
            search()
        }
        showResults(response.bodyAsText())
    }
}
```

### Waiting and Rejection

Each provider has a queue for each request key. Once enough tokens are available for the request at the front of the queue, the limiter deducts them, removes the request from the queue, and lets it proceed. There is no cap on how many requests can wait at once.

The `maxWaitTime` of a provider sets how long each request attempt can wait, 5 seconds by default. The timer starts just before the request joins the queue and covers the wait time to reach the front of the queue and get enough tokens. `Duration.INFINITE` allows waiting without a time limit. If the request cannot proceed within the allowed time, the plugin throws the shared `RateLimitRejectedException`, which exposes `maxWaitTime` and the rejecting provider's `providerName`.

With a `maxWaitTime` of 0 or negative, the request fails before joining the queue if the queue is not empty.

If a queued request is canceled, the plugin removes it from the queue. If it was at the front of the queue, the next request will try to consume tokens. Closing the client cancels all queued requests and their callers get `CancellationException`.

A configuration block passed when invoking a provider's handle can override `maxWaitTime` for that request, including its retries and redirects. A `null` value resets the override. `global {}` can override the global provider's wait time.

```kotlin
@KtorDsl
public class RateLimitRequestConfig {
    public var maxWaitTime: Duration? = null
}

public fun HttpRequestBuilder.global(configure: RateLimitRequestConfig.() -> Unit)
```

The `HttpRequestBuilder.global` can set a per-request override for the global provider’s `maxWaitTime`.

In the following example, the wait time is set to 0, so the status request fails immediately if the rate limiter doesn't have enough tokens.

```kotlin
val client = HttpClient {
    install(RateLimit)
}
val status = client.rateLimit(name = "status") {
    rateLimiter(limit = 10, refillPeriod = 1.minutes)
}

client.get("https://api.example.com/status") {
    status {
        maxWaitTime = Duration.ZERO
    }
}
```

### Server Cooldowns

A response from the server can delay further requests to the same origin (scheme, host, and port). For example, a `429 Too Many Requests` response with `Retry-After: 30` tells the client to wait 30 seconds before sending more requests to that origin. The client will respect the cooldown even if no providers are configured.

The client waits for the cooldown to end before it tries to consume tokens. While the request waits for tokens, the client will use the latest response from the same origin to decide if it should start or extend the cooldown. After it consumes tokens, the client checks the cooldown again and waits for it to end before sending the request.

The timer of `maxWaitTime` starts after any initial server cooldown ends, so the request can wait up to that duration in addition to the cooldown. Canceling a request ends its cooldown wait, and closing the client cancels all cooldown waits.

By default, the plugin reads the delay with a `HttpResponse.rateLimitDelay()` method. The method is public so a custom `serverCooldown` handler can check its own headers first and fall back to Ktor's built-in header parsing.

```kotlin
public fun HttpResponse.rateLimitDelay(): Duration?
```

The method parses the following headers:

- `Retry-After`, with a delay in seconds or an HTTP date.
- The IETF draft `RateLimit` header.
- `RateLimit-Remaining` and `RateLimit-Reset`, with the reset given in seconds.
- `X-RateLimit-*` and `X-Rate-Limit-*`, with `Reset` as a Unix timestamp in seconds or `Reset-After` as seconds until reset.

If the method extracts multiple delays, it returns the longest one. The method returns `null` if it finds no valid cooldown hint.

The `serverCooldown { ... }` method can be used to replace the default handler. The `serverCooldown { null }` will ignore server hints.

```kotlin
public class RateLimitConfig {
    public fun serverCooldown(extract: suspend (HttpResponse) -> Duration?)
}
```

The handler runs before the response reaches the caller, so it should not consume the response body.

Suppose a file service sends a custom `X-Backoff-Seconds` header with a delay in seconds. In the following example, the client respects that delay if it's positive and otherwise falls back to Ktor's built-in parser.

```kotlin
val client = HttpClient {
    install(RateLimit) {
        serverCooldown { response ->
            val seconds = response.headers["X-Backoff-Seconds"]?.toIntOrNull()
            seconds?.takeIf { it > 0 }?.seconds ?: response.rateLimitDelay()
        }
    }
}
```

# Drawbacks

This design would require deprecating several public server APIs and adapting some of them to work with the shared types.

| Deprecated server API | Migration |
| --- | --- |
| `RateLimitName` | Pass a `String` name to `Application.rateLimit` and use the returned provider handle in routing. The shared `RateLimitName` is only a label for events and metrics. |
| `RateLimitConfig.register` with the old `RateLimitName` | Create providers with `Application.rateLimit { ... }` and apply the returned handle to routes. |
| `Route.rateLimit` with the old `RateLimitName` | Invoke the provider handle returned by `Application.rateLimit { ... }` instead of selecting a provider by name. |
| `RateLimitRouteSelector` | Apply the provider handle to the route. |
| `RateLimitProviderConfig` constructor | Configure providers inside `Application.rateLimit` or `RateLimitConfig.global`. |
| `RateLimiter` | Import or implement `io.ktor.ratelimit.RateLimiter`. |
| `RateLimiter.State` | Use the shared `io.ktor.ratelimit.RateLimiter.State`. |
| `RateLimiter.Unlimited` | Use the shared `RateLimiter.Unlimited`. |
| `RateLimiter.default` with `clock: () -> Long` | Use the shared `RateLimiter.default` with `kotlin.time`. |
| `RateLimitProviderConfig.rateLimiter` with `clock: () -> Long` | Use the `kotlin.time` overload. |
| `RateLimitProviderConfig.rateLimiter { call, key -> ... }` | Use `rateLimiterFactory { key -> ... }` and include the data needed to create the limiter in the key. |
| `RateLimitProviderConfig.modifyResponse` | Use `modifySharedResponse` with the shared `RateLimiter.State`. The separate method keeps old callbacks compatible and avoids a JVM signature clash because both callback types erase to `Function2`. |

- **Negative weights fail.** Server code that relied on negative weights to add tokens needs to change its weight calculation.
- **Unused limiters can build up.** Both plugins keep rate limiters for the life of the client or server application, even after requests stop using their keys. As more distinct keys arrive, the number of stored limiters can grow without bound, which increases memory use and can hurt performance.
- **Client queue growth.** A burst of requests can leave many requests in the queue at once, which can lead to high memory use.
- **Heavy requests can hold up lighter ones.** A request at the front of the queue can hold up lighter requests even if the limiter has enough tokens for the lighter ones.
- **An infinite wait can block the queue.** With `maxWaitTime = Duration.INFINITE`, a request that needs more tokens than the bucket can hold stays at the front of the queue until it is canceled.
- **Rejected requests can still spend tokens.** A request can consume tokens from one provider and then be rejected by another, leaving fewer tokens for later requests.
- **Cooldowns can affect other endpoints.** A server hint from one endpoint can delay calls to other endpoints on the same origin, even when they use different providers.
- **Context parameters.** Kotlin context parameters are used to apply a provider on the server and to select one on the client. Kotlin 2.4 and later support them without extra configuration, while Kotlin 2.3 and earlier require the `-Xcontext-parameters` compiler option.

# Advantages

A shared `RateLimiter` API lets Ktor users write and test a custom limiter once and use it in both plugins. Provider handles connect providers directly to routes and requests, avoiding string-name lookups and preventing a provider from being used with the wrong server or client. The server also gains quota lookup, rate limit events, and Micrometer metrics.

# Open Questions

Should we remove idle rate limiters? If so, when is it safe to remove one? A new limiter starts with a full bucket, so removing the old one too soon can give extra tokens to the next request with the same key. In general, coordinating eviction with concurrent access to rate limiters is hard to get right.

# Future Directions

- Add a cap on how many requests can wait in each client queue.
- Let the client apply a cooldown to a single endpoint so requests to other endpoints on the same origin can still proceed.
- Make the `HttpRequestRetry` plugin be able to parse the `Retry-After` header as HTTP date.
- Make the `HttpRedirect` plugin honor `Retry-After` before following a redirect.
- Remove the deprecated named-provider APIs after the migration period.
