# Data: DTOs and Mappers

Keep transport and storage schemas isolated inside `features/<feature>/data/models/` and keep conversion logic inside `features/<feature>/data/mappers/`. This section defines DTO/Row isolation, mapper placement, and a uniform failure contract: every `Exception` raised while `toEntity` maps a DTO/Row to an Entity (including feature failures such as `UserValidationFailure`) must be thrown as the feature's data-parse failure variant — a concrete subtype of that feature's sealed failure base (for example `UserDataParseFailure`, a `final class` extending the sealed `UserFailure`). Never catch `Error` subtypes such as `TypeError`, `ArgumentError`, `AssertionError`, or `StateError`; let them propagate.

## Core Rules

1. **DTO naming and scope (`data/models/`):** Use `snake_case` filenames (`user_dto.dart`, `order_row.dart`) and suffix classes with `Dto` (remote transport) or `Row` (local database). Mirror external protocol field types and JSON keys directly.
2. **Serialization isolation:** Place `fromJson`, `toJson`, and any JSON or database annotations strictly inside `data/models/`. Never add business methods (such as `isVipActive` or `canCancel`) to DTOs, and never expose DTOs outside `data/`.
3. **Mapper placement (`data/mappers/`):** Place mappers in `data/mappers/<name>_mapper.dart` as small Dart classes (or top-level functions) that can be injected and unit-tested directly.
4. **Uniform `toEntity` failure contract:** Wrap the entire `toEntity` body in `try` with explicit `on ... catch` handlers. Because `AppFailure` implements `Exception`, catch specific feature failures such as `UserFailure` before the general `on Exception` fallback. Mapping `Exception`s—`FormatException`, an exception from a nested mapper, or a feature failure such as `UserValidationFailure` thrown by a value-object factory—must leave `toEntity` as the feature's data-parse failure (for example `UserDataParseFailure`, a `final` variant of the feature's sealed `UserFailure` declared under `features/<feature>/domain/failures/`) that preserves the original error as `cause` and the original stack trace as `stackTrace`. Rethrow an existing `UserDataParseFailure` unchanged instead of wrapping it again. Never catch `Error` (`TypeError`, `ArgumentError`, `AssertionError`, `StateError`, etc.) or use an unqualified catch-all: let them propagate to global crash handlers.

## Boundary Comparison

| Type | Directory | Serialization | Business Logic | Error Contract |
| :--- | :--- | :--- | :--- | :--- |
| `DTO` / `Row` | `data/models/` | Allowed (`fromJson`, `toJson`, DB annotations) | Forbidden | Not governed here |
| `Mapper` | `data/mappers/` | None (converts between `DTO`/`Row` and `Entity`) | Forbidden | `toEntity` throws the feature's data-parse failure (e.g. `UserDataParseFailure`) on any mapping `Exception` (including feature failures); `Error` subtypes propagate |

## Reference Pattern

```dart
// data/models/user_dto.dart
final class UserDto {
  const UserDto({
    required this.id,
    required this.name,
    required this.email,
    required this.role,
    this.vipExpiresAt,
  });

  final String id;
  final String name;
  final String email;
  final String role;
  final String? vipExpiresAt;

  factory UserDto.fromJson(Map<String, dynamic> json) {
    return UserDto(
      id: json['id'] as String,
      name: json['name'] as String,
      email: json['email'] as String,
      role: json['role'] as String,
      vipExpiresAt: json['vip_expires_at'] as String?,
    );
  }

  Map<String, dynamic> toJson() => {
        'id': id,
        'name': name,
        'email': email,
        'role': role,
        'vip_expires_at': vipExpiresAt,
      };
}
```

```dart
// data/mappers/user_mapper.dart
final class UserMapper {
  const UserMapper();

  User toEntity(UserDto dto) {
    try {
      final vipExpiresAt = dto.vipExpiresAt;

      return User.reconstitute(
        id: dto.id,
        name: dto.name,
        email: Email.create(dto.email),
        role: _mapRole(dto.role),
        vipExpiresAt: vipExpiresAt != null
            ? DateTime.parse(vipExpiresAt).toUtc()
            : null,
      );
    } on UserDataParseFailure {
      rethrow;
    } on UserFailure catch (e, st) {
      throw _parseFailure(e, st);
    } on Exception catch (e, st) {
      throw _parseFailure(e, st);
    }
  }

  UserDataParseFailure _parseFailure(Object error, StackTrace stackTrace) {
    return UserDataParseFailure(
      message: 'Failed to parse UserDto into User',
      cause: error,
      stackTrace: stackTrace,
    );
  }

  UserDto toDto(User entity) {
    return UserDto(
      id: entity.id,
      name: entity.name,
      email: entity.email.value,
      role: switch (entity.role) {
        UserRole.admin => 'admin',
        UserRole.member => 'member',
      },
      vipExpiresAt: entity.vipExpiresAt?.toUtc().toIso8601String(),
    );
  }

  UserRole _mapRole(String raw) => switch (raw) {
        'admin' => UserRole.admin,
        'member' => UserRole.member,
        _ => throw FormatException('Unknown user role: $raw'),
      };
}
```
