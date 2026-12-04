|             |                                                                                                                 |
|-------------|-----------------------------------------------------------------------------------------------------------------|
| Feature     | Rich errors: validation                                                                                         |
| Submitted   | 2026-11-12                                                                                                      |
| Accepted    | No                                                                                                              |
| Issue       | https://youtrack.jetbrains.com/issue/KTOR-9977/Exception-Handling-Request-Validation-and-Status-Pages-Workgroup |
| Preceded by | 0011 Rich errors on the server: error and exception handling; 0012 Typed parameters                             |
| Followed by |                                                                                                                 |

### Contents

1. [Summary](#summary)
2. [Motivation](#motivation)
3. [Current Solutions](#current-solutions)
4. [Design Overview](#design-overview)
5. [Design Details](#design-details)
6. [Technical Details](#technical-details)
7. [Drawbacks](#drawbacks)
8. [Advantages](#advantages)
9. [Open Questions](#open-questions)
10. [Future Directions](#future-directions)

<hr />

# Summary

[summary]: #summary

Validation becomes an explicit step that a route applies to a request body or to decoded parameters (0012). The step
returns either the valid value or every violation, as a rich error `ValidationFailed`
([KEEP-0462](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0462-rich-errors.md)).

- **A validator is a value** that a route passes to the function that reads the request.
- **A validator reports every violation,** not only the first one.
- **A validator can return a different type from the one it takes.** This follows the "parse, don't validate" idea:
  the unchecked input and the checked value are two classes, so code that needs the checked one can't be given the
  unchecked one.

Validation errors go to handlers as described in 0011. Each function also has a throwing twin. The proposal replaces
RequestValidation.

# Motivation

[motivation]: #motivation

- **RequestValidation is untyped.** Its `Validator.validate` takes `Any`, and a failure is a `List<String>` that
  carries no field paths and no codes.
- **It runs only inside `receive`,** so parameters can't be validated with it.
- **Its exception becomes a 500** unless StatusPages maps it.
- **Matching is implicit.** Every validator that matches the value by subtype runs, and the results are merged.
- **A validated value looks like an unvalidated one.** Both are a `User`, so nothing stops a route from using a value
  that was never checked.

# Current Solutions

[current-solutions]: #current-solutions

```kotlin
// runs only inside call.receive(); a failure throws RequestValidationException
install(RequestValidation) {
    validate<User> { user ->
        if (user.name.isBlank()) ValidationResult.Invalid("name must not be blank") else ValidationResult.Valid
    }
}
```

# Design Overview

[design-overview]: #design-overview

The examples use things from the other proposals:

- `respondError(error)` sends an error to the error handler of the enclosing `errorBoundary` (0011).
- `receiveOrError<T>()` and its error `ReceiveFailure` come from the server core follow-up KLIP (0012, Server).

### 1. A validator is a value

```kotlin
val userValidator = validator<User> { user ->
    ensure(user.name.isNotBlank(), at = "name") { "must not be blank" }
}
```

### 2. A route applies it by passing it

```kotlin
post("/users") {
    // with a validator, receiveOrError returns User | ReceiveFailure | ValidationFailed
    val user = call.receiveOrError(userValidator).ifError { return@post respondError(it) }
    call.respond(users.create(user))
}
```

### 3. A validator can return a checked type

```kotlin
@Serializable
data class SignUpRequest(val name: String, val email: String) // what arrives

class SignUp(val name: String, val email: String)              // what the application uses

val signUpValidator = validator<SignUpRequest, SignUp> { request ->
    ensure(request.name.isNotBlank(), at = "name") { "must not be blank" }
    ensure('@' in request.email, at = "email") { "not an email address" }

    build { SignUp(request.name.trim(), request.email.lowercase()) } // runs only if no check failed
}

post("/signup") {
    val signUp = call.receiveOrError(signUpValidator).ifError { return@post respondError(it) }
    accounts.create(signUp) // takes a SignUp; a SignUpRequest doesn't compile here
}
```

### 4. Parameters validate the same way

```kotlin
// searchValidator is a Validator<Search>, for a class that is decoded from the query (0012)
val search = call.queryParameters.decodeOrError(searchValidator) // Search | InvalidParameters | ValidationFailed
```

# Design Details

[design-details]: #design-details

## Violations

```kotlin
public sealed interface ViolationLocation {
    public class Body(public val pointer: String) : ViolationLocation  // a JSON pointer, for example "#/address/city"
    public class Parameter(public val name: String, public val location: ParameterLocation) : ViolationLocation
}
public class Violation(
    public val location: ViolationLocation?,
    public val message: String,
    public val code: String? = null,
)
public error class ValidationFailed(public val violations: List<Violation>)
```

- **The function that applies the validator sets the location.** A validator only names a property, such as
  `at = "city"`. `receiveOrError` turns that name into a body pointer. The functions from 0012 turn it into a
  parameter name with its `ParameterLocation`, for example "page" in the query, or a field of a form.

## Validators

```kotlin
public fun interface ParsingValidator<I, O> {
    public suspend fun validate(value: I): O | ValidationFailed // the checked value, or every violation
}

public typealias Validator<T> = ParsingValidator<T, T>
```

The `validator` function builds both. The number of type arguments picks the kind, so `validator<User> { }` and
`validator<SignUpRequest, SignUp> { }` each match exactly one function. The two functions need different JVM names.

```kotlin
// one type: the lambda only checks, and a valid value is returned as it is
public fun <T> validator(check: suspend ValidationScope.(T) -> Unit): Validator<T>

// two types: the lambda checks and returns the new value
public fun <I, O> validator(parse: suspend ValidationScope.(I) -> O | ValidationFailed): ParsingValidator<I, O>
```

- **A validator keeps running after a failed check,** so one request reports every problem.

### Checks

```kotlin
val addressValidator = validator<Address> { address ->
    ensure(address.city.isNotBlank(), at = "city") { "must not be blank" }
}

val userValidator = validator<User> { user ->
    ensure(user.name.isNotBlank(), at = "name", code = "user.name.blank") { "must not be blank" }

    if (user.email.isBlank()) {
        violation(at = "email") { "must not be blank" }
        return@validator // the format check below needs a non-blank email
    }
    ensure('@' in user.email, at = "email") { "invalid format" }

    nested(user.address, addressValidator, at = "address")

    each(user.tags, at = "tags") { tag ->
        ensure(tag.length <= 20) { "too long" }
    }
}
```

- **`ensure` checks a condition, and `violation` records a failure that other code found.** `violation` is the same as
  `ensure(false)`. It reads better in a branch, as before the early return above.
- **A validator stops early with ordinary code:** it returns from the lambda.
- **Nested objects aren't validated automatically.** A validator checks only what its lambda says. `nested` runs
  another validator on one property, and `each` runs checks on every element of a collection.
- **`nested` and `each` put their own name in front of the violations they collect.** The address validator reports
  "city", and through `nested(..., at = "address")` it becomes `#/address/city`. An element of `tags` is reported as
  `#/tags/2`.

### Returning a checked type

A two-type validator has to build its result from parts that may each be invalid. A part that failed has no value, so
the parts are read first and the result is built last:

```kotlin
class AccountRequest(val email: String, val address: AddressRequest, val age: Int)
class Account(val email: Email, val address: Address, val age: Int)

// addressParser is a ParsingValidator<AddressRequest, Address>
val accountValidator = validator<AccountRequest, Account> { request ->
    val email by field(at = "email") { Email.parse(request.email) }      // Email.parse returns Email | InvalidEmail
    val address by nested(request.address, addressParser, at = "address")
    ensure(request.age >= 18, at = "age") { "must be an adult" }

    build { Account(email, address, request.age) }
}
```

```kotlin
public class Parsed<T> {
    public operator fun getValue(thisRef: Any?, property: KProperty<*>): T
}

public interface ValidationScope {
    public fun ensure(condition: Boolean, at: String? = null, code: String? = null, message: () -> String)
    public fun violation(at: String? = null, code: String? = null, message: () -> String)

    public suspend fun <T, E : Error> field(
        at: String,
        code: String? = null,
        message: (E) -> String = { it.toString() },
        parse: suspend () -> T | E,
    ): Parsed<T>

    public suspend fun <I, O> nested(value: I, validator: ParsingValidator<I, O>, at: String): Parsed<O>
    public suspend fun <T> each(values: Iterable<T>, at: String, check: suspend ValidationScope.(T) -> Unit)

    public suspend fun <O> build(block: suspend () -> O): O | ValidationFailed
    public fun invalid(): ValidationFailed // the violations recorded so far
}
```

- **`field` runs a function that returns a value or a rich error.** An error is recorded as a violation, and the
  validator keeps running. The violation's message is the error's `toString()` unless `message` is given, so pass
  `message` when the text goes to a client.
- **`Parsed<T>` holds a value that may be missing.** `field` and `nested` return it, and a property takes it with
  `by`. The property is read inside `build`, where every part is known
  to be present. Reading it anywhere else is a programming mistake and throws.
- **`build` runs its block only if no violation was recorded.** Otherwise it returns `ValidationFailed`.
- **`invalid()` stops a parser early.** It returns the violations recorded so far:
  ```kotlin
  if (request.email.isBlank()) {
      violation(at = "email") { "must not be blank" }
      return@validator invalid()
  }
  ```
- **A two-type lambda should end in `build` or `invalid()`.** Both return an ordinary value, so no exception is
  needed to stop a validator.

## Applying a validator

The `OrError` functions that read a request get an overload that takes a validator. They read the validator's input
type and return its output type. The types come from the validator, as they come from the argument in today's
`receive(typeInfo)`.

```kotlin
public suspend inline fun <reified I, O> ApplicationCall.receiveOrError(
    validator: ParsingValidator<I, O>,
): O | ReceiveFailure | ValidationFailed

public suspend inline fun <reified I, O> Parameters.decodeOrError(
    validator: ParsingValidator<I, O>,
): O | InvalidParameters | ValidationFailed

public suspend inline fun <reified I, O> Parameters.getOrError(
    name: String,
    validator: ParsingValidator<I, O>,
): O | MissingParameter | InvalidParameter | ValidationFailed
// receiveFormOrError and the functions for headers and cookies get the same overload (0012)
```

```kotlin
val to = call.queryParameters.getOrError("to", emailValidator) // emailValidator is a Validator<String>

// a value that is already in hand: call the validator
val checked = signUpValidator.validate(requestData) // SignUp | ValidationFailed
```

## Types that check themselves

A class can also be checked while it is decoded, with no validator. The check lives in a property's type. This is a
second way to write a checked type; it is a different class from the `Email` above.

```kotlin
@Serializable
@JvmInline
value class EmailAddress(val value: String) {
    init {
        require('@' in value) { "not an email address" }
    }
}

@Serializable
data class Invite(val to: EmailAddress, val page: Int = 1)

call.queryParameters.decodeOrError<Invite>()
// GET /invite?to=bob&page=x  ->  InvalidParameters([to: "bob", not an email address; page: "x" isn't an Int])
```

This needs no API from this proposal. 0012's decoder records a property whose constructor or serializer throws as a
problem for that parameter, and continues with the next one. It has three limits, so it doesn't replace validators:

- **A body reports one problem.** JSON decoding stops at the first failure, so `receiveOrError<SignUp>()` returns a
  `ReceiveFailure` with only that one.
- **It is reported as a decoding error:** `InvalidParameters`, not `ValidationFailed`. The decoder can't tell a bad
  format from a broken rule.
- **A constructor can't suspend,** so a rule that needs the database can't live there.

## Throwing twins

```kotlin
call.receive(signUpValidator)                           // throws what receive throws, or ValidationException
call.queryParameters.decodeOrThrow(searchValidator)     // throws InvalidParametersException or ValidationException
call.queryParameters.getOrFail("to", emailValidator)    // throws what getOrFail throws, or ValidationException
signUpValidator.validateOrThrow(request)                // throws ValidationException

public suspend fun <I, O> ParsingValidator<I, O>.validateOrThrow(value: I): O
public class ValidationException(public val error: ValidationFailed) : BadRequestException("...")
```

- **`ValidationException` is a `BadRequestException`,** so a route that doesn't handle it answers 400, as for other
  bad input. The 422 default belongs to the rich error `ValidationFailed`.

# Technical Details

[technical-details]: #technical-details

## First version without rich errors

The module can ship as experimental before Kotlin has rich errors. In that version nothing returns an error.
`validate` returns the checked value, or throws `ValidationException`:

```kotlin
public class ValidationFailed(public val violations: List<Violation>) // an ordinary class in this version

public fun interface ParsingValidator<I, O> {
    public suspend fun validate(value: I): O // throws ValidationException
}

public fun <I, O> validator(parse: suspend ValidationScope.(I) -> O): ParsingValidator<I, O>

public interface ValidationScope {
    public suspend fun <O> build(block: suspend () -> O): O // throws if a violation was recorded
    public fun invalid(): Nothing                            // always throws

    // field takes a function that returns null for a bad value, and a message is required
    public suspend fun <T : Any> field(
        at: String,
        code: String? = null,
        message: () -> String,
        parse: suspend () -> T?,
    ): Parsed<T>
}
```

|                                       | First version                           | With rich errors                      |
|---------------------------------------|-----------------------------------------|---------------------------------------|
| `validate` and `build`                | return `O`, or throw                    | return `O \| ValidationFailed`        |
| `invalid()`                           | throws                                  | returns `ValidationFailed`            |
| In a route                            | `call.receive(validator)`, which throws | also `call.receiveOrError(validator)` |
| A value that is already in hand       | `validator.validate(value)`             | also `validator.validateOrThrow(...)` |
| `field` takes a function that returns | the value, or `null` for a bad one      | the value, or a rich error            |

- **A validator still collects every violation.** `ensure`, `field`, `nested` and `each` only record. The exception
  is thrown once, by `build`, by `invalid()`, or at the end of a one-type validator, and it carries all of them.
- **Validators don't change between the two versions.** Their bodies use `ensure`, `nested`, `build` and `invalid`,
  and a lambda that ends in `build` or `return@validator invalid()` compiles in both. Only calls to `field` change.
- **`ValidationFailed` is an ordinary class here** and becomes an error class later. `ValidationException` carries it
  in both versions.
- **`field` needs a message,** because `null` says nothing about what was wrong. The function it calls is the
  application's own:
  ```kotlin
  val email by field(at = "email", message = { "not an email address" }) { Email.parseOrNull(request.email) }
  ```
- **`validate` changes its behaviour when rich errors arrive.** It stops throwing and returns
  `O | ValidationFailed`, and `validateOrThrow` takes over the throwing. A call that ignores the result of `validate`
  would then stop failing on bad input, so such calls have to move to `validateOrThrow`. The module is experimental
  until then, so the change is allowed.

# Drawbacks

[drawbacks]: #drawbacks

- **It depends on KEEP-0462.** The throwing twins don't, and a first version can ship without it.
- **Validation is explicit.** `receive<User>()` no longer validates, so a route has to pass a validator.
- **Two types cost code:** a second class, and a `build` block that copies the properties over.
- **A parsed property is checked at runtime.** Reading it outside `build` compiles and throws.

# Advantages

[advantages]: #advantages

- **Checked and unchecked values can have different types,** so the compiler stops a route from using input that was
  never validated.
- **Violations are typed.** Each one has a location and an optional code, for bodies and for parameters.
- **There is nothing to set up.** A validator is a value, and applying it is one argument. No plugin is installed.

# Open Questions

[open-questions]: #open-questions

- Should this proposal be shared between the server and the client? A validator is a plain value with no
  server types in it, so the client could call `validator.validate(value)` to check an object before sending it. Only
  the functions that read a request belong to the server.
- Who registers the default response for `ValidationFailed`? Validation installs no plugin, so nothing runs at
  startup that could call `defaultErrorResponse` (0011).
- Should the validator come first in a route? With a `RoutingContext` in context, `signUpValidator.receiveOrError()`
  would replace `call.receiveOrError(signUpValidator)`. It reads well for a body. It fits parameters less well,
  because they have several sources, and it works only inside a route.
- Names: `ParsingValidator`. Other libraries call the two-type idea a schema, a decoder or a parser.

# Future Directions

[future-directions]: #future-directions

- **Problem details** (0011, Future Directions): a `ValidationFailed` would become one entry per violation.
