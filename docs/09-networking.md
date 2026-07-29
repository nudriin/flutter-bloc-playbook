# 09 — Networking

## Purpose of This Document

Specification for all HTTP communication: how the client is set up, how URLs are constructed, how responses are parsed, how errors are propagated, and what JSON conventions the backend follows.

---

## Why HTTP Is Isolated in the Data Layer

HTTP is an infrastructure concern. The domain layer must not be aware that data comes from a network. Isolating HTTP in `data/data_sources/` means the networking implementation can change (e.g., switching packages, adding caching) without touching business logic.

---

## HTTP Client

**Package**: `http ^1.6.0`
**Class**: `http.Client`

The client is injected into every `DataSourceImpl` via constructor. It is registered **once** in `injection_container.dart` as a `lazySingleton`:

```dart
serviceLocator.registerLazySingleton(() => Client());
```

All `DataSourceImpl` classes share this single `Client` instance. Do not create a new `Client` inside any class.

---

## URL Construction

**Rule**: All URL strings live exclusively in `ApiConstants`. DataSourceImpl classes construct URLs by concatenating constants.

```
ApiConstants.baseUrl + ApiConstants.<endpoint>        → list endpoint
ApiConstants.baseUrl + ApiConstants.<endpoint> + /$id → single resource endpoint
```

**Never** write a URL string literal inside a method body.

---

## ApiConstants Structure

```dart
class ApiConstants {
  const ApiConstants._();                          // prevents instantiation
  static const String baseUrl = '<base_url>';      // e.g., https://api.example.com
  static const String <resource> = '/api/<path>';  // e.g., '/api/complaints'
}
```

Add one constant per resource. Group related constants with comments.

---

## Request Pattern

All current requests are HTTP GET with `Content-Type: application/json`.

```dart
final response = await _client.get(
  Uri.parse(url),
  headers: {'Content-Type': 'application/json'},
);
```

Future operations (POST, PUT, DELETE) must follow the same injection and URL-construction pattern.

---

## Response Structure Conventions

The backend follows these response shapes:

### List Endpoint

`GET /api/<resource>` returns:
```json
{
  "data": [ ...objects ]
}
```

Parse by accessing `json['data']` as a `List`, then mapping each element through the model's `fromJson`.

### Single Resource Endpoint

`GET /api/<resource>/{id}` returns a flat object — no `data` wrapper:
```json
{
  "id": 1,
  "field": "value",
  ...
}
```

Parse by passing the full decoded body directly to the model's `fromJson`.

### Response Wrapper Class

A `<Entity>Response` class encapsulates the list-endpoint parsing:
```dart
class EntityResponse {
  final List<EntityModel> data;
  factory EntityResponse.fromJson(Map<String, dynamic> json) { ... }
}
```

Use this class in DataSourceImpl for list responses instead of parsing `json['data']` inline.

---

## JSON Field Mapping Conventions

| JSON convention | Dart convention | Parsing example |
|---|---|---|
| `snake_case` keys | `camelCase` field names | `json['assigned_opd']` → `assignedOpd` |
| Numeric ID | `String` | `json['id']?.toString() ?? ''` |
| Nullable string | `String?` | `json['field']` (no coercion needed) |
| Nullable number | `double?` | `(json['field'] as num?)?.toDouble()` |
| Date string | `DateTime?` | `DateTime.parse(json['field'])` |
| List of strings | `List<String>?` | `(json['field'] as List?)?.cast<String>()` |

Always provide a non-null default when the JSON key is required:
```dart
field: json['field'] ?? ''   // required field: default to empty string
```

---

## Error Propagation

### DataSourceImpl Responsibility

When the HTTP response is not `200`:

```dart
if (response.statusCode == 200) {
  // parse and return
} else {
  throw ServerFailure();    // ✅ caught by RepositoryImpl
}
```

**Never** throw `Exception()` from a DataSourceImpl. The `RepositoryImpl` catches `ServerFailure` specifically. A generic `Exception` will propagate uncaught.

### RepositoryImpl Responsibility

```dart
try {
  final result = await _dataSource.getAll();
  return Right(result);
} on ServerFailure {
  return Left(ServerFailure());   // converted to Either
}
```

### Full Error Chain

```
DataSourceImpl  →  throws ServerFailure()
RepositoryImpl  →  catches, returns Left(ServerFailure())
UseCase         →  returns Either unchanged
BLoC            →  folds Left → emits ErrorState with message
Widget          →  rebuilds showing error message
```

---

## Known Issues in Current Implementation

| # | Issue | Location | Fix |
|---|---|---|---|
| 1 | ID parameter not used in getById | `complaint_data_source_impl.dart` | Replace hardcoded `/20` with `/$id` (the method parameter) |
| 2 | `Exception()` thrown instead of `ServerFailure()` | `complaint_data_source_impl.dart` | Replace all `throw Exception(...)` with `throw ServerFailure()` |
| 3 | Response wrapper class not used | `complaint_data_source_impl.dart` | Use `ComplaintResponse.fromJson(json).data` or remove the wrapper class |
| 4 | `http.Client` not registered in DI | `injection_container.dart` | Add `serviceLocator.registerLazySingleton(() => Client())` |

Fix all issues in this file when any related file is modified.

---

## Future: Local Data Source

When caching via `shared_preferences` is implemented:

1. Create `data/data_sources/local_data_source/` alongside `remote_data_source/`
2. Define `<Feature>LocalDataSource` abstract interface
3. Implement `<Feature>LocalDataSourceImpl` using `shared_preferences`
4. Modify `RepositoryImpl` to consult cache before network
5. Add `CacheFailure extends Failure` to `core/failures/`
6. Register the local datasource in `injection_container.dart`

Do not implement caching by modifying the remote DataSourceImpl.
