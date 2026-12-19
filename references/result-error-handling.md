# Result and Error Handling

`Result<T, E extends AppFailure>` declares both the success type `T` and the failure type `E` in every method signature. `Success<T, E>` stores `value`; `Err<T, E>` stores `error`. Keep variant constructors private, mark `Success` and `Err` as `final class`, and create results only through `Result.success(...)` / `Result.error(...)`. Because `Result` is `sealed`, a `switch` over `Success` and `Err` is exhaustive. `core/error/app_failure.dart` defines only the abstract `AppFailure` diagnostic root — do not put concrete failures (`NetworkFailure`, `TimeoutFailure`, `ValidationFailure`, `UnknownFailure`, etc.) in core. Each feature extends `AppFailure` with its own sealed failure base under `features/<feature>/domain/failures/`.

## Error-Handling Responsibilities by Layer

| Layer | May Throw | Must Catch / Handle | Returns |
| :--- | :--- | :--- | :--- |
| `DataSource` | Technical exceptions (network, timeout, format, DB) | Let exceptions propagate to `RepositoryImpl` | Raw `DTO` / `void` |
| `RepositoryImpl` | Never throw business exceptions | Catch specific `AppFailure` subtypes before the general `Exception` fallback; never catch `Error` | `Future<Result<Entity, E>>` |
| `UseCase` | Never throw feature failures; programming `Error`s propagate | Validate inputs; catch feature failures thrown by domain factories/value objects; short-circuit on `Err` during orchestration | `Future<Result<T, E>>` |

## Core Result Contract

```dart
// core/result/result.dart
import '../error/app_failure.dart';

sealed class Result<T, E extends AppFailure> {
  const Result();

  const factory Result.success(T value) = Success<T, E>._;
  const factory Result.error(E error) = Err<T, E>._;
}

final class Success<T, E extends AppFailure> extends Result<T, E> {
  const Success._(this.value);
  final T value;

  @override
  bool operator ==(Object other) =>
      identical(this, other) || (other is Success<T, E> && other.value == value);

  @override
  int get hashCode => value.hashCode;

  @override
  String toString() => 'Success($value)';
}

final class Err<T, E extends AppFailure> extends Result<T, E> {
  const Err._(this.error);
  final E error;

  @override
  bool operator ==(Object other) =>
      identical(this, other) || (other is Err<T, E> && other.error == error);

  @override
  int get hashCode => error.hashCode;

  @override
  String toString() => 'Err($error)';
}
```

For side-effect-only operations with no payload, return `Future<Result<void, E>>` and yield `const Result.success(null)` on success.

## Core AppFailure Root

```dart
// core/error/app_failure.dart
abstract base class AppFailure implements Exception {
  const AppFailure({
    required this.message,
    this.code,
    this.cause,
    this.stackTrace,
  });

  final String message;
  final String? code;
  final Object? cause;
  final StackTrace? stackTrace;

  @override
  String toString() => code != null
      ? '$runtimeType(code: $code, message: $message)'
      : '$runtimeType(message: $message)';
}
```

`AppFailure` implements `Exception`, so every feature failure subtype is also an `Exception`. Always catch specific feature failures (`on <Feature>Failure`) before a general `on Exception` fallback so they pass through unchanged.

## Feature Failure Hierarchies

Each feature declares a `sealed` failure base extending `AppFailure`, plus its concrete `final` variants in the same library. Name the base after the feature (`AuthFailure`, `UserFailure`, `OrderFailure`) and keep concrete business and technical variants under it:

```dart
// features/auth/domain/failures/auth_failure.dart
import '../../../../core/error/app_failure.dart';

sealed class AuthFailure extends AppFailure {
  const AuthFailure({
    required super.message,
    super.code,
    super.cause,
    super.stackTrace,
  });
}

final class InvalidCredentialsFailure extends AuthFailure {
  const InvalidCredentialsFailure({
    required super.message,
    super.code,
  });
}

final class AuthTimeoutFailure extends AuthFailure {
  const AuthTimeoutFailure({
    required super.message,
    super.code,
    super.cause,
    super.stackTrace,
  });
}

final class AuthNetworkFailure extends AuthFailure {
  const AuthNetworkFailure({
    required super.message,
    super.code,
    super.cause,
    super.stackTrace,
  });
}

final class AuthDataParseFailure extends AuthFailure {
  const AuthDataParseFailure({
    required super.message,
    super.code,
    super.cause,
    super.stackTrace,
  });
}

final class AuthUnknownFailure extends AuthFailure {
  const AuthUnknownFailure({
    required super.message,
    super.cause,
    super.stackTrace,
  });
}
```

## Typed Results with E

`E` is part of the contract: use the feature's sealed failure base (for example `AuthFailure`) consistently across the `Repository` interface, `RepositoryImpl`, and `UseCase`, such as `Future<Result<AuthSession, AuthFailure>>`. Do not widen feature results to `Result<T, AppFailure>`: `AppFailure` is not sealed, so a `switch` over its subtypes is not exhaustive. Keep every concrete variant in the same library as the sealed base so `switch (error)` covers all cases. Pattern-match on the typed `error`; do not erase it to `Object`/`dynamic` or rely on `runtimeType` string checks.

## Repository Conversion Pattern

Convert low-level exceptions at the data boundary and pass feature failures through unchanged:

```dart
// features/auth/data/repositories/auth_repository_impl.dart
@override
Future<Result<AuthSession, AuthFailure>> login(String email, String password) async {
  try {
    final dto = await _remote.login(email, password);
    return Result.success(_mapper.toEntity(dto));
  } on AuthFailure catch (error) {
    return Result.error(error);
  } on TimeoutException catch (e, st) {
    return Result.error(
      AuthTimeoutFailure(message: 'Login request timed out', cause: e, stackTrace: st),
    );
  } on NetworkException catch (e, st) {
    return Result.error(
      AuthNetworkFailure(message: e.message, code: e.statusCode, cause: e, stackTrace: st),
    );
  } on FormatException catch (e, st) {
    return Result.error(
      AuthDataParseFailure(message: 'Invalid auth response format', cause: e, stackTrace: st),
    );
  } on Exception catch (e, st) {
    return Result.error(
      AuthUnknownFailure(message: 'Unexpected auth error', cause: e, stackTrace: st),
    );
  }
}
```

## Domain-Thrown Failures at the UseCase Boundary

Domain entities and value objects signal invalid input by throwing a feature failure (for example `UserValidationFailure` from `User.register` / `Email.create`), while a `UseCase` must never let a feature failure escape as an exception (programming `Error`s still propagate). Catch the feature's sealed base and return it as `Err`:

```dart
// features/user/application/usecases/register_user_usecase.dart
Future<Result<User, UserFailure>> call(...) async {
  try {
    final user = User.register(...); // throws UserValidationFailure
    return await _repository.save(user);
  } on UserFailure catch (error) {
    return Result.error(error);
  }
}
```
