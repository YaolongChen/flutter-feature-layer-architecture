# Domain: Entities and Value Objects

Define pure Dart, immutable `Entity` and `ValueObject` classes inside `features/<feature>/domain/` with zero third-party or framework dependencies.

## Core Rules

1. **Zero external dependencies:** Do not import `flutter` (including `foundation.dart`, `Color`, `IconData`), `dio`, database packages (Drift, Isar, Hive), or JSON/serialization annotations. Do not implement `fromJson` or `toJson` on domain classes.
2. **Private constructors only:** Every domain entity and value object must declare a private generative constructor (e.g., `const Entity._(...)`). Do not expose public unnamed generative constructors to external callers.
3. **Business-semantic creation and updates (no public `copyWith`):** External code may only create or update domain entities through constructors, factories, static methods, or instance methods with explicit business semantics; reconstitution from stored data is handled separately:
   - Creation: expose named methods such as `register(...)` or `create(...)` that validate invariants, return the instance directly, and `throw` the feature's typed business failure (e.g., `UserValidationFailure`, a `final` variant of the feature's sealed `UserFailure`) rather than a generic exception when validation fails.
   - Reconstitution (non-business): provide a dedicated `reconstitute(...)` factory for rebuilding an existing entity from persisted or remote data, intended for data-layer mappers only. It only constructs the object.
   - State updates / transitions: expose intention-revealing methods such as `rename(...)`, `changeEmail(...)`, `grantVipUntil(...)`, or `revokeVip()` that enforce domain invariants, return a new instance directly, and `throw` a business failure when the transition is invalid.
   - Never expose a public generic `copyWith(...)`. Keep any internal `_copyWith` private and use nullable-returning closures (e.g., `DateTime? Function()? vipExpiresAt`) for clearable nullable fields so omitted arguments stay distinct from explicit `() => null`.
   - Error boundary: domain methods signal invariant violations by throwing the feature's typed failure; they do not return `Result`. Application-layer callers (`UseCase`) must catch `<Feature>Failure` (for example `on UserFailure catch (error)`) and return `Result.error(error)` so no domain-thrown failure escapes the use case.
4. **Immutability:** Declare all fields `final` and make the private constructor `const` whenever possible. Never expose setters or mutate fields in place. Wrap list/map fields with `List.unmodifiable(...)` or `Map.unmodifiable(...)` inside creation, reconstitution, and update methods.
5. **Override `==` and `hashCode` (and handle collections properly):**
   - **Equality semantics:** By default, this architecture uses **value-based equality across all fields** for both `Entity` and `ValueObject` so immutable state diffing (UI rebuilds, Riverpod/Bloc comparisons) detects field changes accurately. If a project explicitly adopts pure DDD identity-based equality (`id`-only for `Entity`, all fields for `ValueObject`), document that choice consistently and avoid relying on `entityA == entityB` to trigger UI updates.
   - **Collection equality trap:** In Dart, `List.unmodifiable([1, 2]) == List.unmodifiable([1, 2])` evaluates to **`false`** (identity equality), and `list.hashCode` is identity-based. For entities/value objects with `List` or `Map` fields, compare elements with a pure-Dart helper (or `package:collection`'s `ListEquality` / `MapEquality`) and hash with `Object.hashAll(...)` / `Object.hashAllUnordered(...)` — never import `foundation.dart`'s `listEquals`/`mapEquals` in `domain/`.
6. **Explicit business states and pure logic:** Represent finite states with `enum` or `sealed class` instead of magic strings or integers. Place pure computations depending only on internal fields inside the entity as getters or methods; pass external values like `DateTime now` as parameters instead of calling `DateTime.now()` so tests stay deterministic.

## Pure-Dart Collection Equality Example

```dart
bool _listEquals<T>(List<T> a, List<T> b) {
  if (identical(a, b)) return true;
  if (a.length != b.length) return false;
  for (var i = 0; i < a.length; i++) {
    if (a[i] != b[i]) return false;
  }
  return true;
}

// Inside == and hashCode:
// _listEquals(other.tags, tags)
// Object.hash(id, Object.hashAll(tags))
```

## Reference Pattern

```dart
// domain/value_objects/email.dart
final class Email {
  const Email._(this.value);
  final String value;

  static final _pattern = RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$');

  factory Email.create(String raw) {
    final normalized = raw.trim().toLowerCase();
    if (!_pattern.hasMatch(normalized)) {
      throw const UserValidationFailure(message: 'Invalid email format');
    }
    return Email._(normalized);
  }

  @override
  bool operator ==(Object other) =>
      identical(this, other) || (other is Email && other.value == value);

  @override
  int get hashCode => value.hashCode;
}
```

```dart
// domain/entities/user.dart
enum UserRole { member, admin }

final class User {
  const User._({
    required this.id,
    required this.name,
    required this.email,
    required this.role,
    this.vipExpiresAt,
  });

  final String id;
  final String name;
  final Email email;
  final UserRole role;
  final DateTime? vipExpiresAt;

  factory User.register({
    required String id,
    required String name,
    required Email email,
  }) {
    final trimmedName = name.trim();
    if (trimmedName.isEmpty) {
      throw const UserValidationFailure(message: 'Name cannot be empty');
    }
    return User._(
      id: id,
      name: trimmedName,
      email: email,
      role: UserRole.member,
    );
  }

  factory User.reconstitute({
    required String id,
    required String name,
    required Email email,
    required UserRole role,
    DateTime? vipExpiresAt,
  }) {
    return User._(
      id: id,
      name: name,
      email: email,
      role: role,
      vipExpiresAt: vipExpiresAt,
    );
  }

  bool isVipActive(DateTime now) =>
      vipExpiresAt != null && vipExpiresAt!.isAfter(now);

  User rename(String newName) {
    final trimmed = newName.trim();
    if (trimmed.isEmpty) {
      throw const UserValidationFailure(message: 'Name cannot be empty');
    }
    return _copyWith(name: trimmed);
  }

  User changeEmail(Email newEmail) => _copyWith(email: newEmail);

  User promoteToAdmin() {
    if (role == UserRole.admin) return this;
    return _copyWith(role: UserRole.admin);
  }

  User grantVipUntil(DateTime expiresAt) =>
      _copyWith(vipExpiresAt: () => expiresAt);

  User revokeVip() => _copyWith(vipExpiresAt: () => null);

  User _copyWith({
    String? name,
    Email? email,
    UserRole? role,
    DateTime? Function()? vipExpiresAt,
  }) {
    return User._(
      id: id,
      name: name ?? this.name,
      email: email ?? this.email,
      role: role ?? this.role,
      vipExpiresAt: vipExpiresAt != null ? vipExpiresAt() : this.vipExpiresAt,
    );
  }

  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      (other is User &&
          other.id == id &&
          other.name == name &&
          other.email == email &&
          other.role == role &&
          other.vipExpiresAt == vipExpiresAt);

  @override
  int get hashCode => Object.hash(id, name, email, role, vipExpiresAt);
}
```
