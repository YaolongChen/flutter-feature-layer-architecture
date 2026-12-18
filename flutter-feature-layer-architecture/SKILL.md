---
name: flutter-feature-layer-architecture
description: Design, scaffold, implement, and review Flutter features using a four-layer architecture (data, domain, application, ui) where the ui layer follows MVVM and usecases live in the application layer. Use whenever the user asks to design a Flutter project structure, create a new Flutter feature module, refactor Dart/Flutter code into feature-layer architecture, implement ViewModels/UseCases/Repositories, or review Flutter dependency boundaries.
---
# Flutter Feature Layer Architecture

Apply a strict four-layer feature-first Flutter architecture (`data`, `domain`, `application`, `ui`) with MVVM in the `ui` layer and `usecases` in the `application` layer. Keeping dependencies pointed inward toward `domain` isolates business rules from Flutter widgets, networking, and persistence details so each layer stays testable and easy to evolve.

## When to Use

- Designing or scaffolding a new Flutter app or feature module.
- Generating or refactoring code across `data`, `domain`, `application`, and `ui` layers.
- Writing MVVM `View`, `ViewModel`, and `UiState` classes alongside `UseCase` and `Repository` implementations.
- Reviewing Flutter pull requests or code snippets for layer violations and coupling issues.

## Sub-Skill Routing

Load the matching specialized skill when working on a specific layer detail:

- **Domain Entities and Value Objects:** When creating, refactoring, or reviewing files under `domain/entities/` or `domain/value_objects/`, load `flutter-domain-entity` for pure Dart immutability, private constructors, business-semantic factory/update methods (no public `copyWith`), a dedicated `reconstitute` factory for mapper-driven reconstruction, manual `==`/`hashCode`, and invariant rules.
- **Result and Error Handling:** When defining `core/result/`, `core/error/`, feature `domain/failures/`, exception conversion in `RepositoryImpl`, or `Result` handling in `UseCase`/`ViewModel`, load `flutter-result-error-handling`.
- **Data DTOs and Mappers:** When creating, refactoring, or reviewing files under `data/models/` or `data/mappers/`, load `flutter-data-dto-mapper` for DTO/Row naming, serialization isolation, and mapper placement.

## Layer Responsibilities and Dependency Rules

Enforce a single inward dependency direction toward `domain`:

| Layer | Contents | Allowed Dependencies | Forbidden Dependencies |
| :--- | :--- | :--- | :--- |
| `ui` | `View` (Widget), `ViewModel`, `UiState`, route arguments | `application`, `domain` (entities and failures only), `core` (Result/error types) | `data` |
| `application` | `UseCase` classes, cross-repository orchestration, input validation | `domain`, `core` (Result/error types) | `ui`, `data`, Flutter UI |
| `domain` | `Entity`, `ValueObject`, `Repository` abstract interfaces, domain `Failure` types | `core` (pure Dart result/error types only) | `ui`, `application`, `data`, Flutter |
| `data` | `RepositoryImpl`, remote/local `DataSource`, `DTO`, `Mapper` | `domain`, `core` (Result/error types) | `ui`, `application` |

Place dependency injection (Composition Root) in `lib/app/di.dart` (using Riverpod, `get_it`, or constructor wiring). Keep it as the only location that sees concrete `data`, `application`, and `ui` implementations simultaneously.

## Directory Layout (Feature-First)

Organize shared utilities under `core/` and isolate each business capability under `features/<feature>/`:

```text
lib/
├── app/
│   ├── app.dart
│   ├── router.dart
│   └── di.dart
├── core/
│   ├── error/
│   │   └── app_failure.dart
│   ├── network/
│   ├── result/
│   │   └── result.dart
│   └── theme/
└── features/
    └── <feature>/
        ├── domain/
        │   ├── entities/
        │   ├── value_objects/
        │   ├── repositories/
        │   └── failures/
        ├── application/
        │   └── usecases/
        ├── data/
        │   ├── datasources/
        │   ├── models/
        │   ├── mappers/
        │   └── repositories/
        └── ui/
            ├── state/
            ├── viewmodels/
            ├── views/
            └── widgets/
```

## Implementation Workflow

1. **Define `domain` contracts first.** Load `flutter-domain-entity` for pure Dart immutable `Entity` and `ValueObject` classes (private constructors, business-semantic creation/update methods, and a dedicated `reconstitute` factory for mappers), load `flutter-result-error-handling` for `Result<T>` and `AppFailure` types, and define `abstract interface class <Feature>Repository` methods returning `Future<Result<T>>`. Keep this layer pure Dart without JSON, database, or Flutter imports.
2. **Implement `application` use cases.** Create one focused `UseCase` class per meaningful business action under `application/usecases/`. Expose a `call(...)` method that validates input, orchestrates one or more repository interfaces, and returns `Result<T>`.
3. **Implement `data` access and mapping.** Load `flutter-data-dto-mapper` to build `DTO`/`Row` models and `Mapper` classes for converting between `DTO`/`Row` and `Entity`. Build remote/local `DataSource` classes returning DTOs/Rows, and implement `<Feature>RepositoryImpl` following `flutter-result-error-handling` to catch low-level/parse exceptions, convert them to typed `AppFailure` objects inside `Result.failure(...)`, and pass mapping/domain failures (e.g., `ValidationFailure`) through as `Result.failure(...)`.
4. **Build `ui` with MVVM.** Define an immutable `UiState` class (holding loading, data, and error fields), a `ViewModel` (`ChangeNotifier`, Riverpod `Notifier`, or equivalent) that depends only on `UseCase` classes and handles `Success`/`Err` exhaustively, and a thin `View` widget that renders `UiState` and forwards user events to the `ViewModel`.
5. **Wire dependencies in `app/di.dart`.** Bind `<Feature>RepositoryImpl` to `<Feature>Repository`, inject it into each `UseCase`, and inject the required `UseCase` instances into the `ViewModel`.

## Reference Pattern

```dart
// domain/repositories/user_repository.dart
abstract interface class UserRepository {
  Future<Result<User>> fetchUser(String userId);
}

// application/usecases/get_user_profile_usecase.dart
class GetUserProfileUseCase {
  GetUserProfileUseCase(this._repository);
  final UserRepository _repository;

  Future<Result<User>> call(String userId) async {
    if (userId.trim().isEmpty) {
      return const Result.failure(ValidationFailure(message: 'User ID cannot be empty'));
    }
    return _repository.fetchUser(userId);
  }
}

// data/repositories/user_repository_impl.dart
class UserRepositoryImpl implements UserRepository {
  UserRepositoryImpl(this._remote, this._local, this._mapper);
  final UserRemoteDataSource _remote;
  final UserLocalDataSource _local;
  final UserMapper _mapper;

  @override
  Future<Result<User>> fetchUser(String userId) async {
    try {
      final dto = await _remote.getUser(userId);
      await _local.cacheUser(dto);
      return Result.success(_mapper.toEntity(dto));
    } on TimeoutException catch (e, st) {
      return Result.failure(
        TimeoutFailure(message: 'Request timed out', cause: e, stackTrace: st),
      );
    } on NetworkException catch (e, st) {
      return Result.failure(
        NetworkFailure(message: e.message, cause: e, stackTrace: st),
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
}

// ui/viewmodels/user_profile_viewmodel.dart
class UserProfileViewModel extends ChangeNotifier {
  UserProfileViewModel(this._getUserProfile);
  final GetUserProfileUseCase _getUserProfile;

  UserProfileState _state = const UserProfileState.initial();
  UserProfileState get state => _state;

  Future<void> loadProfile(String userId) async {
    _state = _state.copyWith(isLoading: true, errorMessage: null);
    notifyListeners();

    final result = await _getUserProfile(userId);
    _state = switch (result) {
      Success(:final data) => _state.copyWith(isLoading: false, user: data),
      Err(:final failure) => _state.copyWith(
          isLoading: false,
          errorMessage: _mapFailureToMessage(failure),
        ),
    };
    notifyListeners();
  }
}
```

## Verification Checklist

When generating or reviewing code, verify each item:

- `domain/` contains zero imports from `flutter`, `data/`, `application/`, `ui/`, or serialization/DB packages (follow `flutter-domain-entity` for private constructors, business-semantic creation/update methods, a dedicated `reconstitute` factory, and no public `copyWith`).
- `application/` imports only `domain/` and `core/` (never `data/` or `ui/`).
- `ui/` never imports `data/`, `DataSource`, or `DTO` classes, and `ViewModel` calls `UseCase` classes instead of calling `Repository` directly.
- DTO/Row and Entity conversions live inside `data/mappers/` (follow `flutter-data-dto-mapper`).
- Low-level, parse, and mapping/validation exceptions are handled in `data/repositories/` and returned as typed `AppFailure` values via `Result<T>` (follow `flutter-result-error-handling`).
- `ViewModel` and `UseCase` classes can be unit-tested in pure Dart without pumping widgets.

## Gotchas

- **Pass-through UseCases:** Avoid turning `application/usecases/` into noisy one-line wrappers with zero logic unless the team enforces strict uniformity; keep thin facades lightweight when required for consistency.
- **Leaking DTOs upward:** Never expose `fromJson` models or database row classes to `domain`, `application`, or `ui`. Map them to immutable `Entity` objects before returning from `RepositoryImpl`.
- **Bypassing UseCases in ViewModels:** Even for simple refreshes, route calls from `ViewModel` through `application/usecases/` so validation, caching policies, and cross-repository coordination have one consistent home.
- **Unhandled exceptions crossing layers:** Do not let `DioException`, `FormatException`, `TypeError`, or SQLite exceptions bubble up to `ViewModel`; convert them into typed `AppFailure` values at the `data` boundary and handle them exhaustively with `switch` (`Success` / `Err`).
