---
name: flutter-result-error-handling
description: Design, implement, refactor, and review pure Dart Result<T> contracts, AppFailure hierarchies, and exception-to-failure handling flows for Flutter feature-layer architecture. Use whenever creating core/result/ or core/error/, defining feature domain failures, wrapping DataSource exceptions in RepositoryImpl, returning Result<T> from UseCases, or mapping failures to UI state inside ViewModels.
---
# Flutter Result and Error Handling

Keep runtime exceptions contained inside the `data` layer and propagate expected operational or business errors upward as typed `Result<T>` values containing `AppFailure` instances. Using pure Dart `sealed class Result<T>` with zero third-party dependencies guarantees exhaustive handling in `ViewModel` via Dart 3 `switch`.

## When to Use

- Defining or updating `core/result/result.dart` or `core/error/app_failure.dart`.
- Creating feature-specific failures under `features/<feature>/domain/failures/`.
- Converting `DataSource` exceptions into `Result.failure(...)` inside `RepositoryImpl`.
- Handling `Result<T>` in `application/usecases/` or mapping failures to user-facing messages in `ui/viewmodels/`.
- Reviewing code for swallowed exceptions, missing `stackTrace` retention, or `Exception` leaks across layers.

## Layer Responsibilities

| Layer | May Throw | Must Catch / Handle | Returns |
| :--- | :--- | :--- | :--- |
| `DataSource` | Technical exceptions (network, timeout, format, DB) | Let exceptions propagate to `RepositoryImpl` | Raw `DTO` / `void` |
| `RepositoryImpl` | Never throw business exceptions | `try/catch` known exceptions and fallback unknown exceptions | `Future<Result<Entity>>` |
| `UseCase` | Never throw | Validate inputs and short-circuit on `Err` during orchestration | `Future<Result<T>>` |
| `ViewModel` | Never throw | Exhaustively `switch` `Success` and `Err`, map failure to UI text/i18n | Updated `UiState` |
| `View` | None | Render `UiState` error state or trigger toast/snackbar | Widgets |

## Core Contracts (Pure Dart)

Name the failure branch `Err<T>` (not `Failure`) to avoid colliding with `AppFailure` subclasses. Use `abstract base class AppFailure` so individual feature modules can declare their own typed domain failures in separate files.

```dart
// core/result/result.dart
import '../error/app_failure.dart';

sealed class Result<T> {
  const Result();

  const factory Result.success(T data) = Success<T>;
  const factory Result.failure(AppFailure failure) = Err<T>;

  bool get isSuccess => this is Success<T>;
  bool get isFailure => this is Err<T>;
}

final class Success<T> extends Result<T> {
  const Success(this.data);
  final T data;
}

final class Err<T> extends Result<T> {
  const Err(this.failure);
  final AppFailure failure;
}
```

```dart
// core/error/app_failure.dart
abstract base class AppFailure {
  const AppFailure({
    required this.message,
    this.code,
    this.cause,
    this.stackTrace,
  });

  final String message; // Diagnostic/logging message only; map to i18n in UI.
  final String? code;
  final Object? cause;
  final StackTrace? stackTrace;
}

final class NetworkFailure extends AppFailure {
  const NetworkFailure({required super.message, super.code, super.cause, super.stackTrace});
}

final class TimeoutFailure extends AppFailure {
  const TimeoutFailure({required super.message, super.code, super.cause, super.stackTrace});
}

final class UnauthorizedFailure extends AppFailure {
  const UnauthorizedFailure({required super.message, super.code, super.cause, super.stackTrace});
}

final class CacheFailure extends AppFailure {
  const CacheFailure({required super.message, super.code, super.cause, super.stackTrace});
}

final class DataParseFailure extends AppFailure {
  const DataParseFailure({required super.message, super.code, super.cause, super.stackTrace});
}

final class ValidationFailure extends AppFailure {
  const ValidationFailure({required super.message, super.code});
}

final class UnknownFailure extends AppFailure {
  const UnknownFailure({required super.message, super.cause, super.stackTrace});
}
```

## Conversion and Consumption Pattern

```dart
// data/repositories/user_repository_impl.dart
@override
Future<Result<User>> fetchUser(String userId) async {
  try {
    final dto = await _remote.getUser(userId);
    return Result.success(_mapper.toEntity(dto));
  } on AppFailure catch (failure) {
    return Result.failure(failure);
  } on TimeoutException catch (e, st) {
    return Result.failure(
      TimeoutFailure(message: 'Request timed out', cause: e, stackTrace: st),
    );
  } on NetworkException catch (e, st) {
    return Result.failure(
      NetworkFailure(message: e.message, code: e.statusCode, cause: e, stackTrace: st),
    );
  } on FormatException catch (e, st) {
    return Result.failure(
      DataParseFailure(message: 'Invalid response format', cause: e, stackTrace: st),
    );
  } on TypeError catch (e, st) {
    return Result.failure(
      DataParseFailure(message: 'Unexpected field type', cause: e, stackTrace: st),
    );
  } catch (e, st) {
    return Result.failure(
      UnknownFailure(message: 'Unexpected error', cause: e, stackTrace: st),
    );
  }
}

// ui/viewmodels/user_profile_viewmodel.dart
final result = await _getUserProfile(userId);
_state = switch (result) {
  Success(:final data) => _state.copyWith(isLoading: false, user: data),
  Err(:final failure) => _state.copyWith(
      isLoading: false,
      errorMessage: _mapFailureToMessage(failure),
    ),
};
```

## Verification Checklist

- `core/result/` and `core/error/` are pure Dart with zero third-party or Flutter imports.
- Every `RepositoryImpl` method catches known exceptions around `DataSource` and `Mapper` calls, preserves `cause` and `stackTrace` on technical failures, returns `Result<T>`, and passes `AppFailure` from mapping through as `Result.failure(...)`.
- Missing or malformed DTO fields surface as `FormatException` / `TypeError` and are mapped in `RepositoryImpl` to `Err(DataParseFailure)` instead of silent empty-string defaults; domain validation failures from mapping (e.g., `ValidationFailure`) are returned as `Result.failure(...)`, not rethrown.
- `ViewModel` consumes `Result<T>` via exhaustive `switch` (`Success` / `Err`) and maps failures to user-facing/i18n text in the `ui` layer.
- Feature-specific business failures live in `features/<feature>/domain/failures/` and extend `AppFailure`.

## Gotchas

- **Swallowing errors into `null` or empty lists:** Returning `null` on failure hides whether the backend returned no data or failed to respond. Always return `Err(...)`.
- **Hardcoding UI copy in `domain`:** Keep `AppFailure.message` for logs and diagnostics; resolve user-facing localized copy inside the `ui` layer from the failure subtype or `code`.
- **Hiding programming `Error`s:** Do not catch `AssertionError` or fatal developer bugs solely to mask them as `UnknownFailure`; let them surface to global crash handlers (`FlutterError.onError` / `PlatformDispatcher.instance.onError`) in production monitoring.
- **Losing `stackTrace`:** Always use `catch (e, st)` and pass `cause: e, stackTrace: st` when constructing failures in `RepositoryImpl`.
