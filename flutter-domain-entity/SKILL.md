---
name: flutter-domain-entity
description: Design, write, refactor, and review pure Dart domain entities and value objects for Flutter feature-layer architecture with zero external dependencies (no Equatable, freezed, Flutter, JSON, or database annotations). Enforce private constructors, business-semantic factory/update methods, and a separate reconstitute factory for rebuilding persisted records, with no public copyWith. Use whenever creating or editing files under domain/entities/ or domain/value_objects/, defining equality (== and hashCode), immutable collections, or business invariants.
---
# Flutter Domain Entity

Define pure Dart, immutable `Entity` and `ValueObject` classes inside `features/<feature>/domain/` with zero third-party or framework dependencies.

## When to Use

- Creating or updating classes under `domain/entities/` or `domain/value_objects/`.
- Defining private constructors and business-semantic creation or update methods (`register`, `rename`, `grantVipUntil`, etc.).
- Providing a dedicated `reconstitute` factory so data-layer mappers can rebuild existing entities without applying creation defaults.
- Reviewing domain model code for leaked JSON, database, Flutter dependencies, or public generic constructors/`copyWith`.

## Core Rules

1. **Zero external dependencies:** Do not import `flutter` (including `foundation.dart`, `Color`, `IconData`), `dio`, database packages (Drift, Isar, Hive), or JSON/serialization annotations. Do not implement `fromJson` or `toJson` on domain classes.
2. **Private constructors only:** Every domain entity and value object must declare a private generative constructor (e.g., `const Entity._(...)`). Do not expose public unnamed generative constructors to external callers.
3. **Business-semantic creation and updates (no public `copyWith`):** External code may only create or update domain entities through constructors, factories, static methods, or instance methods with explicit business semantics; reconstitution from stored data is handled separately:
   - Creation: expose named methods such as `register(...)` or `create(...)` that validate invariants, return the instance directly, and `throw` a business failure (e.g., `ValidationFailure` or a feature `AppFailure` subclass) rather than a generic exception when validation fails.
   - Reconstitution (non-business): provide a dedicated `reconstitute(...)` factory for rebuilding an existing entity from persisted or remote data. It rebuilds stored state without applying creation-only defaults and is intended for data-layer mappers only.
   - State updates / transitions: expose intention-revealing methods such as `rename(...)`, `changeEmail(...)`, `grantVipUntil(...)`, or `revokeVip()` that enforce domain invariants, return a new instance directly, and `throw` a business failure when the transition is invalid.
   - Never expose a public generic `copyWith(...)`. Keep any internal `_copyWith` private and use nullable-returning closures (e.g., `DateTime? Function()? vipExpiresAt`) for clearable nullable fields so omitted arguments stay distinct from explicit `() => null`.
4. **Immutability:** Declare all fields `final` and make the private constructor `const` whenever possible. Never expose setters or mutate fields in place. Wrap list/map fields with `List.unmodifiable(...)` or `Map.unmodifiable(...)` inside creation, reconstitution, and update methods.
5. **Override `==` and `hashCode`:** Every domain entity and value object must override `==` and `hashCode`.
6. **Explicit business states and pure logic:** Represent finite states with `enum` or `sealed class` instead of magic strings or integers. Place pure computations depending only on internal fields inside the entity as getters or methods; pass external values like `DateTime now` as parameters instead of calling `DateTime.now()` so tests stay deterministic.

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
      throw const ValidationFailure(message: 'Invalid email format');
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
    required this.roles,
    this.vipExpiresAt,
  });

  final String id;
  final String name;
  final Email email;
  final UserRole role;
  final List<String> roles;
  final DateTime? vipExpiresAt;

  factory User.register({
    required String id,
    required String name,
    required Email email,
  }) {
    final trimmedName = name.trim();
    if (trimmedName.isEmpty) {
      throw const ValidationFailure(message: 'Name cannot be empty');
    }
    return User._(
      id: id,
      name: trimmedName,
      email: email,
      role: UserRole.member,
      roles: const ['member'],
    );
  }

  factory User.reconstitute({
    required String id,
    required String name,
    required Email email,
    required UserRole role,
    required List<String> roles,
    DateTime? vipExpiresAt,
  }) {
    if (id.trim().isEmpty || name.trim().isEmpty) {
      throw const ValidationFailure(
        message: 'User id and name cannot be empty',
      );
    }
    return User._(
      id: id,
      name: name,
      email: email,
      role: role,
      roles: List.unmodifiable(roles),
      vipExpiresAt: vipExpiresAt,
    );
  }

  bool isVipActive(DateTime now) =>
      vipExpiresAt != null && vipExpiresAt!.isAfter(now);

  User rename(String newName) {
    final trimmed = newName.trim();
    if (trimmed.isEmpty) {
      throw const ValidationFailure(message: 'Name cannot be empty');
    }
    return _copyWith(name: trimmed);
  }

  User changeEmail(Email newEmail) => _copyWith(email: newEmail);

  User promoteToAdmin() {
    if (role == UserRole.admin) return this;
    final nextRoles = roles.contains('admin') ? roles : [...roles, 'admin'];
    return _copyWith(
      role: UserRole.admin,
      roles: List.unmodifiable(nextRoles),
    );
  }

  User grantVipUntil(DateTime expiresAt) =>
      _copyWith(vipExpiresAt: () => expiresAt);

  User revokeVip() => _copyWith(vipExpiresAt: () => null);

  User _copyWith({
    String? name,
    Email? email,
    UserRole? role,
    List<String>? roles,
    DateTime? Function()? vipExpiresAt,
  }) {
    return User._(
      id: id,
      name: name ?? this.name,
      email: email ?? this.email,
      role: role ?? this.role,
      roles: roles ?? this.roles,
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
          _listEquals(other.roles, roles) &&
          other.vipExpiresAt == vipExpiresAt);

  @override
  int get hashCode =>
      Object.hash(id, name, email, role, Object.hashAll(roles), vipExpiresAt);
}

bool _listEquals<T>(List<T> a, List<T> b) {
  if (a.length != b.length) return false;
  for (var i = 0; i < a.length; i++) {
    if (a[i] != b[i]) return false;
  }
  return true;
}
```

## Verification Checklist

- Zero imports from `flutter`, `data/`, `application/`, `ui/`, or serialization/DB packages.
- No `fromJson` / `toJson` methods on any `Entity` or `ValueObject`.
- Every `Entity` and `ValueObject` uses a private generative constructor (`._(...)`), with no public unnamed constructor.
- No public generic `copyWith` is exposed; all business creation and state transitions go through business-semantic methods or constructors that enforce invariants, return instances directly, and throw a business failure (e.g., `ValidationFailure` or a feature `AppFailure`) rather than generic exceptions.
- Any private `_copyWith` uses nullable-returning closures (like `T? Function()?`) for clearable nullable fields.
- Existing entities are rebuilt only through the dedicated `reconstitute(...)` factory, not through business creation methods such as `register(...)`.
- All fields are `final`, private constructors are `const` where possible, and collections are wrapped with `List.unmodifiable` / `Map.unmodifiable`.
- `==` and `hashCode` are overridden on every `Entity` and `ValueObject`.
- No `DateTime.now()` or I/O calls inside entities or value objects.
- No UI-only state fields (`isSelected`, `isExpanded`, formatted date strings, colors) inside entities.

## Gotchas

- **Confusing creation with reconstitution:** Do not reuse domain creation factories (like `register` or `submit`) when rebuilding existing records; call the dedicated `reconstitute` factory so creation-only defaults do not overwrite persisted state.
- **Silent fallback for missing required fields:** Do not default missing required IDs or emails to empty strings inside entity creation, reconstitution, or update methods; fail validation instead by throwing a business failure.
- **Over-wrapping primitives as Value Objects:** Only promote a field to a `ValueObject` when it enforces invariants (format, range, currency rules) or prevents parameter mix-ups (such as `UserId` vs `OrderId`).
