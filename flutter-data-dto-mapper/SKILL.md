---
name: flutter-data-dto-mapper
description: Design, implement, refactor, and review data-layer DTO/Row models and Mapper classes for Flutter feature-layer architecture. Use whenever creating or editing files under data/models/ or data/mappers/, defining fromJson/toJson models, or mapping between DTOs and domain entities.
---
# Flutter Data DTO and Mapper

Keep transport and storage schemas isolated inside `features/<feature>/data/models/` and keep conversion logic inside `features/<feature>/data/mappers/`. This skill defines DTO/Row isolation and mapper placement without prescribing a specific contract for `toEntity`.

## When to Use

- Creating or editing DTO/Row models under `data/models/`.
- Creating or editing mappers under `data/mappers/`.
- Separating API JSON or local database schemas from `domain` entities.
- Reviewing `data/models/` and `data/mappers/` code for leaked business logic or serialization concerns.

## Core Rules

1. **DTO naming and scope (`data/models/`):** Use `snake_case` filenames (`user_dto.dart`, `order_row.dart`) and suffix classes with `Dto` (remote transport) or `Row` (local database). Mirror external protocol field types and JSON keys directly.
2. **Serialization isolation:** Place `fromJson`, `toJson`, and any JSON or database annotations strictly inside `data/models/`. Never add business methods (such as `isVipActive` or `canCancel`) to DTOs, and never expose DTOs outside `data/`.
3. **Mapper placement (`data/mappers/`):** Place mappers in `data/mappers/<name>_mapper.dart` as small Dart classes (or top-level functions) that can be injected and unit-tested directly.

## Boundary Comparison

| Type | Directory | Serialization | Business Logic |
| :--- | :--- | :--- | :--- |
| `DTO` / `Row` | `data/models/` | Allowed (`fromJson`, `toJson`, DB annotations) | Forbidden |
| `Mapper` | `data/mappers/` | None (converts between `DTO`/`Row` and `Entity`) | Forbidden |

## Reference Pattern

```dart
// data/models/user_dto.dart
final class UserDto {
  const UserDto({
    required this.id,
    required this.name,
    required this.email,
    required this.role,
    required this.roles,
    this.vipExpiresAt,
  });

  final String id;
  final String name;
  final String email;
  final String role;
  final List<String> roles;
  final String? vipExpiresAt;

  factory UserDto.fromJson(Map<String, dynamic> json) {
    final rawRoles = json['roles'] as List<dynamic>;
    return UserDto(
      id: json['id'] as String,
      name: json['name'] as String,
      email: json['email'] as String,
      role: json['role'] as String,
      roles: rawRoles.cast<String>(),
      vipExpiresAt: json['vip_expires_at'] as String?,
    );
  }

  Map<String, dynamic> toJson() => {
        'id': id,
        'name': name,
        'email': email,
        'role': role,
        'roles': roles,
        'vip_expires_at': vipExpiresAt,
      };
}
```

```dart
// data/mappers/user_mapper.dart
final class UserMapper {
  const UserMapper();

  User toEntity(UserDto dto) {
    final vipExpiresAt = dto.vipExpiresAt;

    return User.reconstitute(
      id: dto.id,
      name: dto.name,
      email: Email.create(dto.email),
      role: _mapRole(dto.role),
      roles: List.unmodifiable(dto.roles),
      vipExpiresAt: vipExpiresAt != null
          ? DateTime.parse(vipExpiresAt).toUtc()
          : null,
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
      roles: List.of(entity.roles),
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

## Verification Checklist

- `data/models/` classes end with `Dto` or `Row` and contain no business logic.
- `data/mappers/` holds conversion logic between `DTO`/`Row` and `Entity`.
- `DataSource` classes return raw DTOs/Rows, never domain entities.

## Gotchas

- **Returning `Entity` from `DataSource`:** Always keep `DataSource` tied to DTO/Row models so protocol changes stay isolated.
- **Adding `toDto` onto `Entity`:** That creates an inward-to-outward dependency from `domain` to `data`, breaking feature-layer architecture boundaries.
- **Passing mutable lists into entities:** Wrap mapped lists with `List.unmodifiable(...)` so callers cannot mutate entity state in place.
