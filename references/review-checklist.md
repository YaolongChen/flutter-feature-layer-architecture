# Review Reference: Verification Checklist and Gotchas

Detailed contracts live in `result-error-handling.md`, `domain-entity.md`, and `data-dto-mapper.md`. Use this checklist when generating or reviewing code.

## Verification Checklist

### Architecture and Layers

- [ ] `domain/` has zero imports from `flutter`, `data/`, `application/`, `ui/`, or serialization/DB packages.
- [ ] `application/` imports only `domain/` and `core/` (never `data/` or `ui/`).
- [ ] `ui/` never imports `data/`, `DataSource`, or `DTO` classes.
- [ ] DTO/Row and Entity conversions live inside `data/mappers/`.
- [ ] `lib/app/di.dart` is the Composition Root (or aggregates feature-level DI modules).
- [ ] `test/` mirrors `lib/features/<feature>/` so `domain/`, `application/`, `data/`, and `ui/viewmodels/` are unit-tested without pumping widgets.

### Result and Error Handling

- [ ] `core/result/` and `core/error/` are pure Dart; `AppFailure` is the only class in `core/error/` and implements `toString()`.
- [ ] `Success` and `Err` are `final class` with `==`, `hashCode`, and `toString()`, constructed only via `Result.success(...)` / `Result.error(...)`.
- [ ] Each feature defines its own `sealed` failure base under `features/<feature>/domain/failures/` with all concrete `final` variants in the same library; feature signatures use `Result<T, FeatureFailure>`, never `Result<T, AppFailure>`.
- [ ] `RepositoryImpl` catches specific `AppFailure` subtypes before `on Exception`, preserves `cause` and `stackTrace`, and never catches `Error` (see `result-error-handling.md`).
- [ ] `UseCase` catches domain-thrown `<Feature>Failure` with `on <Feature>Failure catch (error)` and returns `Result.error(error)`.

### Domain: Entities and Value Objects

- [ ] Zero external/Flutter imports and no `fromJson` / `toJson`.
- [ ] Private generative constructors (`const Entity._(...)`) only.
- [ ] No public generic `copyWith`; creation and updates use business-semantic methods that throw typed feature failures on invariant violation.
- [ ] Existing records are rebuilt via `reconstitute(...)` only (construction only).
- [ ] Fields are `final`; collection fields are wrapped with `List.unmodifiable` / `Map.unmodifiable`.
- [ ] `==` and `hashCode` are overridden consistently, with element-wise comparison and `Object.hashAll(...)` for collection fields.
- [ ] No `DateTime.now()`, I/O, or UI-only state inside entities or value objects.

### Data: DTOs and Mappers

- [ ] `data/models/` classes end with `Dto` or `Row` and contain no business logic.
- [ ] `DataSource` returns raw DTOs/Rows or `void`, never domain entities.
- [ ] `Mapper.toEntity` rethrows existing `*DataParseFailure` unchanged, normalizes other mapping `Exception`s (including feature failures) to `*DataParseFailure` with `cause` and `stackTrace`, and never catches `Error`.
- [ ] `RepositoryImpl` maps and validates DTOs before caching them locally.

### UI: ViewModel and UiState

- [ ] `UiState` uses a `sealed class` or closure-based `copyWith` (`T? Function()?`) so nullable fields like `errorMessage` can be cleared cleanly.
- [ ] `ViewModel` maps failures to user-facing localized copy via an exhaustive `switch`.
- [ ] `ChangeNotifier`-based `ViewModel`s guard async `notifyListeners()` calls against disposal.

## Gotchas

### Architecture and Layers

- **Pass-through UseCases:** Avoid turning `application/usecases/` into noisy one-line wrappers with zero logic unless the team enforces strict uniformity; keep thin facades lightweight when required for consistency.
- **Leaking DTOs upward:** Never expose `fromJson` models or database row classes outside `data/`.
- **Catching programming `Error`s:** Never catch `TypeError`, `ArgumentError`, `AssertionError`, `StateError`, or use a bare `catch` in `Mapper` or `RepositoryImpl`; let `Error`s reach global crash handlers.

### Result and Error Handling

- **Swallowing errors into `null` or empty lists:** Always return `Result.error(...)` on failure so callers can distinguish empty data from errors.
- **Putting concrete failures in `core` or widening `E` to `AppFailure`:** Keep concrete failures inside each feature's sealed union so `switch` stays exhaustive.
- **Hardcoding UI copy in `domain`:** Keep `AppFailure.message` for diagnostics; localize copy in `ui`.
- **Losing `stackTrace`:** Always bind `(e, st)` in catch clauses and pass `cause: e, stackTrace: st`.

### Domain and Data

- **Confusing creation with reconstitution:** Call `reconstitute(...)` when rebuilding persisted records so creation defaults do not overwrite stored state.
- **Naive `List` equality:** `List.unmodifiable([1]) == List.unmodifiable([1])` is `false` in Dart; use pure-Dart element comparison and `Object.hashAll`.
- **Caching before mapping:** Writing a raw DTO to local cache before `_mapper.toEntity(dto)` succeeds persists corrupted data.
- **Silent fallback for missing required fields:** Throw a validation failure in domain instead of defaulting missing required values to `''`.
- **Over-wrapping primitives as Value Objects:** Only introduce a `ValueObject` when it enforces invariants or prevents parameter mix-ups (e.g., `UserId` vs `OrderId`).
- **Adding `toDto` onto `Entity`:** That creates a `domain -> data` dependency violation.
