---
name: flutter-feature-layer-architecture
description: Design, scaffold, implement, refactor, and review Flutter features end to end using a strict four-layer architecture (data, domain, application, ui) with MVVM in ui and use cases in application. Use whenever designing a Flutter project structure or feature module, defining layer and component responsibilities and dependency boundaries, implementing the feature workflow, or reviewing layer boundaries; route to the bundled references for Result and AppFailure contracts, domain entities and value objects, DTO/Row mappers, the full reference pattern, and review checklists.
---
# Flutter Feature Layer Architecture

Apply a strict four-layer feature-first Flutter architecture (`data`, `domain`, `application`, `ui`) with MVVM in the `ui` layer and `usecases` in the `application` layer. Keeping dependencies pointed inward toward `domain` isolates business rules from Flutter widgets, networking, and persistence details so each layer stays testable and easy to evolve.

This file keeps only structure, responsibilities and boundaries, and workflow. Load the relevant file under `references/` when detailed contracts, code patterns, or review criteria are needed; see **Reference Routing** at the end.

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
│   ├── pagination/        # optional shared PaginatedResult<T> / PageQuery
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

Mirror the same layout under `test/features/<feature>/` (`domain/`, `application/`, `data/mappers/`, `data/repositories/`, `ui/viewmodels/`) so each layer can be unit-tested independently in pure Dart without pumping widgets.

## Layer Responsibilities and Boundaries

Enforce a single inward dependency direction toward `domain`:

| Layer | Contents | Allowed Dependencies | Forbidden Dependencies |
| :--- | :--- | :--- | :--- |
| `ui` | `View` (Widget), `ViewModel`, `UiState`, route arguments | `application`, `domain` (entities, failures, and repository interfaces for pure pass-through reads), `core` (Result/error/pagination types) | `data` |
| `application` | `UseCase` classes, cross-repository orchestration, input validation | `domain`, `core` (Result/error/pagination types) | `ui`, `data`, Flutter UI |
| `domain` | `Entity`, `ValueObject`, `Repository` abstract interfaces, `Failure` types | `core` (pure Dart result/error/pagination types only) | `ui`, `application`, `data`, Flutter |
| `data` | `RepositoryImpl`, remote/local `DataSource`, `DTO`, `Mapper` | `domain`, `core` (Result/error/pagination types) | `ui`, `application` |

Place dependency injection (Composition Root) in `lib/app/di.dart` (using Riverpod, `get_it`, or constructor wiring). Keep it as the only location that sees concrete `data`, `application`, and `ui` implementations simultaneously. In larger projects, split per-feature DI modules/providers and aggregate them inside `lib/app/di.dart`.

Place shared pagination/query value models (such as `PaginatedResult<T>` or `PageQuery`) in `core/pagination/` as pure Dart types when reused across features, or in `features/<feature>/domain/` when feature-specific.

## Component Responsibilities and Boundaries

| Component | Location | Responsibility | Boundary |
| :--- | :--- | :--- | :--- |
| `Result<T, E>`, `Success`, `Err` | `core/result/result.dart` | Typed success/failure return value; `Success` and `Err` are `final` with value equality and `toString()` | Pure Dart; create only via `Result.success(...)` / `Result.error(...)`; `E extends AppFailure` is the feature's sealed failure base |
| `AppFailure` | `core/error/app_failure.dart` | Abstract diagnostic root with `message`, `code`, `cause`, `stackTrace`, and `toString()`; implements `Exception` | Only this abstract root exists in `core`; concrete failures belong to features |
| `<Feature>Failure` | `features/<feature>/domain/failures/` | Feature-owned sealed failure base (e.g. `AuthFailure`) and its `final` variants | Every concrete variant lives in the same library as the sealed base; use it as `E` for that feature's Repository, RepositoryImpl, and UseCase results |
| `Entity`, `ValueObject` | `domain/entities/`, `domain/value_objects/` | Immutable pure-Dart domain model and invariant enforcement; creation and updates signal failure by throwing feature failures | No Flutter, JSON, database, or data imports; `reconstitute` is only for mappers |
| `Repository` | `domain/repositories/` | Abstract domain contract for data access; methods return `Future<Result<T, E>>` with the feature's sealed failure type | Interface only; no implementation details |
| `DataSource` | `data/datasources/` | Remote/local I/O; returns raw DTO/Row or `void`; lets technical exceptions propagate to `RepositoryImpl` | Never returns domain entities or `Result`; no UI/application dependencies |
| `DTO`, `Row` | `data/models/` | Transport/storage schema models with serialization (`fromJson`, `toJson`, DB annotations) confined here | No business logic; never exposed outside `data` |
| `Mapper` | `data/mappers/` | `toEntity` / `toDto` conversion only | No business logic; normalizes mapping `Exception`s (including feature failures) into the feature's data-parse failure and never catches `Error` |
| `RepositoryImpl` | `data/repositories/` | Implements `Repository`; coordinates `DataSource` and `Mapper`; returns feature failures through `Result` | Returns `Result<T, E>`; validates/maps DTOs before caching; catches specific `AppFailure` subtypes before `Exception`; never catches `Error` |
| `UseCase` | `application/usecases/` | One focused business action: input validation, business rules, or cross-repository orchestration; returns `Result<T, E>` | Depends only on `domain` and `core`; catches domain-thrown feature failures and returns `Result.error(...)`; never lets feature failures escape as exceptions; programming `Error`s propagate |
| `ViewModel`, `UiState` | `ui/viewmodels/`, `ui/state/` | Holds immutable UI state and coordinates UI interaction through UseCases (or directly through `Repository` for pure pass-through reads when appropriate) | Never imports `data`; use closure-based `copyWith` or `sealed class` states; guard async `notifyListeners()` against disposal |
| `View` | `ui/views/` | Renders `UiState` and forwards user events to the `ViewModel` | Thin widget layer; no business logic or `data` imports |
| Composition Root | `lib/app/di.dart` | Wires `RepositoryImpl` to `Repository`, injects dependencies into `UseCase` and `ViewModel` | The only location that sees concrete `data`, `application`, and `ui` implementations together |

## Implementation Workflow

1. **Define `domain` contracts first.** Create pure Dart immutable `Entity` and `ValueObject` classes, define the feature's own sealed failure base (for example `sealed class UserFailure extends AppFailure`) with its concrete variants under `domain/failures/`, and define `abstract interface class <Feature>Repository` methods returning `Future<Result<T, E>>` with that sealed failure type as `E`. Keep this layer pure Dart without JSON, database, or Flutter imports. See `references/domain-entity.md` and `references/result-error-handling.md`.
2. **Implement `application` use cases.** Create one focused `UseCase` class per meaningful business action (validation, orchestration, or cross-repository workflows) under `application/usecases/`. Expose a `call(...)` method that returns `Result<T, E>`. Catch feature failures thrown by domain factories or value objects with `on <Feature>Failure catch (error)` and return `Result.error(error)`; programming `Error`s propagate. See `references/result-error-handling.md`.
3. **Implement `data` access and mapping.** Build `DTO`/`Row` models and `Mapper` classes per `references/data-dto-mapper.md`, then implement `<Feature>RepositoryImpl` per `references/result-error-handling.md`. Map DTOs to entities before writing them to local cache so malformed payloads are not persisted.
4. **Build `ui` with MVVM.** Define an immutable `UiState` (using `sealed class` or closure-based nullable fields in `copyWith`), a `ViewModel` that depends on `UseCase` classes (avoiding noisy one-line pass-through wrappers unless the team enforces strict uniformity), and a thin `View` that renders `UiState` and forwards events to the `ViewModel`. See `references/reference-pattern.md`.
5. **Wire dependencies in `app/di.dart`.** Bind `<Feature>RepositoryImpl` to `<Feature>Repository`, inject it into each `UseCase`, and inject dependencies into the `ViewModel`.
6. **Add unit tests and review.** Mirror `lib/` under `test/` (Domain invariants, Mapper exception conversion, RepositoryImpl error mapping, UseCase orchestration, ViewModel state transitions) and verify against `references/review-checklist.md`.

## Reference Routing

Read only the references needed for the current task:

| When you need... | Read |
| :--- | :--- |
| `Result` / `AppFailure` contracts, feature failure hierarchies, typed `E`, exception-to-failure conversion rules, or the UseCase error boundary | [references/result-error-handling.md](references/result-error-handling.md) |
| `Entity` / `ValueObject` rules, private constructors, business-semantic factories and updates, `reconstitute`, immutability, equality (including collection fields), or domain examples | [references/domain-entity.md](references/domain-entity.md) |
| DTO/Row rules, serialization isolation, `Mapper` placement and failure contract, or DTO/mapper examples | [references/data-dto-mapper.md](references/data-dto-mapper.md) |
| A complete end-to-end Dart example spanning Repository, UseCase, RepositoryImpl, UiState, and ViewModel | [references/reference-pattern.md](references/reference-pattern.md) |
| Verification checklists and Gotchas before generating or reviewing code | [references/review-checklist.md](references/review-checklist.md) |
