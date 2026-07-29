# 04 — Feature Template

## Purpose of This Document

The canonical workflow for implementing any new feature. Every step is required. Follow steps in order. Do not skip steps.

---

## Overview

A feature is a vertical slice of the application spanning all three architectural layers. Every feature follows the same structure.

```
Step 0   → Create folder structure
Step 1   → Entity (domain)
Step 2   → Model (data)
Step 3   → Response wrapper (data)
Step 4   → DataSource interface (data)
Step 5   → DataSource implementation (data)
Step 6   → Repository interface (domain)
Step 7   → Repository implementation (data)
Step 8   → Use cases (domain)
Step 9   → Events (presentation)
Step 10  → States (presentation)
Step 11  → BLoC (presentation)
Step 12  → Register in dependency injection
Step 13  → Add API constants (if new endpoint)
Step 14  → Initialize DI in main.dart
Step 15  → Write tests
```

In the patterns below, `<Feature>` is the feature name in PascalCase (e.g., `Report`), `<feature>` is snake_case (e.g., `report`), and `<Entity>` is the domain object name (e.g., `Report`, `Location`).

---

## Step 0 — Create Folder Structure

Create the complete folder tree before writing any code.

```
lib/features/<feature>/
├── data/
│   ├── data_sources/
│   │   └── remote_data_source/
│   │       ├── <feature>_data_source.dart
│   │       └── <feature>_data_source_impl.dart
│   ├── models/
│   │   └── <entity>_model.dart
│   ├── repositories/
│   │   └── <entity>_repository_impl.dart
│   └── response/
│       └── <entity>_response.dart
├── domain/
│   ├── entities/
│   │   └── <entity>.dart
│   ├── repositories/
│   │   └── <entity>_repository.dart
│   └── use_cases/
│       ├── get_all_<entities>.dart
│       └── get_<entity>_by_id.dart
└── presentation/
    └── bloc/
        ├── <feature>_bloc.dart
        ├── event/
        │   └── <feature>/
        │       ├── <feature>_event.dart
        │       ├── get_all_<entities>_event.dart
        │       └── get_<entity>_by_id_event.dart
        └── state/
            └── <feature>/
                ├── <feature>_state.dart
                ├── initial_<feature>_state.dart
                ├── <feature>_loading_state.dart
                ├── <feature>_success_state.dart
                ├── <feature>_get_by_id_state_success.dart
                └── <feature>_error_state.dart
```

---

## Step 1 — Entity (Domain)

**Why**: The entity is the canonical business object. All layers depend on it. It must be pure: no JSON, no HTTP, no Flutter.

**Location**: `domain/entities/<entity>.dart`

**Responsibilities**:
- Represent a domain concept with immutable fields
- Enable value equality via `Equatable`

**Implementation pattern**:

```dart
class <Entity> extends Equatable {
  final String _id;
  final String _requiredField;
  final String? _optionalField;

  const <Entity>({
    required String id,
    required String requiredField,
    String? optionalField,
  })  : _id = id,
        _requiredField = requiredField,
        _optionalField = optionalField;

  String get id => _id;
  String get requiredField => _requiredField;
  String? get optionalField => _optionalField;

  @override
  List<Object?> get props => [_id, _requiredField, _optionalField];
}
```

**Common mistakes**:
- Declaring fields as public — all fields must be private
- Adding `fromJson` — that belongs in the model
- Importing any data or presentation package

---

## Step 2 — Model (Data)

**Why**: The model adds JSON serialization to the entity. By extending the entity, a model instance is substitutable wherever the entity type is expected — no explicit conversion needed at the repository layer.

**Location**: `data/models/<entity>_model.dart`

**Responsibilities**:
- Extend the domain entity
- Implement `fromJson` for parsing API responses
- Implement `toJson` for serialization

**Implementation pattern**:

```dart
class <Entity>Model extends <Entity> {
  const <Entity>Model({
    required super.id,
    required super.requiredField,
    super.optionalField,
  });

  factory <Entity>Model.fromJson(Map<String, dynamic> json) {
    return <Entity>Model(
      id: json['id']?.toString() ?? '',
      requiredField: json['required_field'] ?? '',
      optionalField: json['optional_field'],
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'required_field': requiredField,
    'optional_field': optionalField,
  };
}
```

**Rules**:
- Use inherited getters in `toJson()`, not private field names
- Cast numeric IDs with `.toString()`
- Cast nullable numbers with `(json['field'] as num).toDouble()`

---

## Step 3 — Response Wrapper (Data)

**Why**: The list endpoint returns `{ "data": [...] }`. A dedicated class encapsulates that parsing responsibility, keeping the DataSourceImpl clean.

**Location**: `data/response/<entity>_response.dart`

**Implementation pattern**:

```dart
class <Entity>Response {
  final List<<Entity>Model> data;

  <Entity>Response({required this.data});

  factory <Entity>Response.fromJson(Map<String, dynamic> json) {
    return <Entity>Response(
      data: (json['data'] as List)
          .map((e) => <Entity>Model.fromJson(e))
          .toList(),
    );
  }
}
```

---

## Step 4 — DataSource Interface (Data)

**Why**: The abstract interface decouples the repository from the HTTP implementation. This makes HTTP behavior swappable and mockable in tests.

**Location**: `data/data_sources/remote_data_source/<feature>_data_source.dart`

**Implementation pattern**:

```dart
abstract class <Feature>DataSource {
  Future<List<<Entity>Model>> getAll();
  Future<<Entity>Model> getById(String id);
}
```

---

## Step 5 — DataSource Implementation (Data)

**Why**: Performs actual HTTP requests. Isolated here so no other layer is aware of HTTP.

**Location**: `data/data_sources/remote_data_source/<feature>_data_source_impl.dart`

**Responsibilities**:
- Accept `http.Client` via named constructor parameter
- Delegate public methods to private URL-specific helpers
- Parse JSON into models
- Throw `ServerFailure()` on non-200 responses

**Implementation pattern**:

```dart
class <Feature>DataSourceImpl implements <Feature>DataSource {
  final Client _client;

  <Feature>DataSourceImpl({required Client client}) : _client = client;

  @override
  Future<List<<Entity>Model>> getAll() =>
      _getAllFromUrl('${ApiConstants.baseUrl}${ApiConstants.<feature>}');

  @override
  Future<<Entity>Model> getById(String id) =>
      _getByIdFromUrl('${ApiConstants.baseUrl}${ApiConstants.<feature>}/$id');

  Future<List<<Entity>Model>> _getAllFromUrl(String url) async {
    final response = await _client.get(
      Uri.parse(url),
      headers: {'Content-Type': 'application/json'},
    );
    if (response.statusCode == 200) {
      final json = jsonDecode(response.body) as Map<String, dynamic>;
      return (json['data'] as List).map((e) => <Entity>Model.fromJson(e)).toList();
    } else {
      throw ServerFailure();
    }
  }

  Future<<Entity>Model> _getByIdFromUrl(String url) async {
    final response = await _client.get(
      Uri.parse(url),
      headers: {'Content-Type': 'application/json'},
    );
    if (response.statusCode == 200) {
      return <Entity>Model.fromJson(jsonDecode(response.body));
    } else {
      throw ServerFailure();
    }
  }
}
```

**Critical rule**: Always throw `ServerFailure()`, never `Exception()`. The repository catches `ServerFailure` specifically.

---

## Step 6 — Repository Interface (Domain)

**Why**: The domain declares what operations it needs. Use cases depend on this abstraction, never on the data implementation.

**Location**: `domain/repositories/<entity>_repository.dart`

**Implementation pattern**:

```dart
abstract class <Entity>Repository {
  Future<Either<Failure, List<<Entity>>>> getAll();
  Future<Either<Failure, <Entity>>> getById(String id);
}
```

---

## Step 7 — Repository Implementation (Data)

**Why**: Bridges the domain contract with the DataSource. Converts datasource results to `Either` and shields higher layers from raw exceptions.

**Location**: `data/repositories/<entity>_repository_impl.dart`

**Implementation pattern**:

```dart
class <Entity>RepositoryImpl implements <Entity>Repository {
  final <Feature>DataSource _dataSource;

  <Entity>RepositoryImpl({required <Feature>DataSource dataSource})
      : _dataSource = dataSource;

  @override
  Future<Either<Failure, List<<Entity>>>> getAll() async {
    try {
      final items = await _dataSource.getAll();
      return Right(items);
    } on ServerFailure {
      return Left(ServerFailure());
    }
  }

  @override
  Future<Either<Failure, <Entity>>> getById(String id) async {
    try {
      final item = await _dataSource.getById(id);
      return Right(item);
    } on ServerFailure {
      return Left(ServerFailure());
    }
  }
}
```

---

## Step 8 — Use Cases (Domain)

**Why**: Each use case encapsulates one operation. BLoC handlers delegate to use cases, keeping the BLoC thin.

**Location**: `domain/use_cases/`

### Parameterless Use Case

```dart
class GetAll<Entity> implements UseCase<List<<Entity>>, NoParams> {
  final <Entity>Repository _repository;
  GetAll<Entity>(this._repository);

  @override
  Future<Either<Failure, List<<Entity>>>> call(NoParams params) async {
    return await _repository.getAll();
  }
}
```

### Parameterized Use Case (with local Params class)

```dart
class Get<Entity>ById implements UseCase<<Entity>, Params> {
  final <Entity>Repository _repository;
  Get<Entity>ById(this._repository);

  @override
  Future<Either<Failure, <Entity>>> call(Params params) async {
    return await _repository.getById(params.id);
  }
}

class Params extends Equatable {
  final String _id;
  const Params({required String id}) : _id = id;
  String get id => _id;

  @override
  List<Object?> get props => [_id];
}
```

---

## Step 9 — Events (Presentation)

**Why**: Events are the vocabulary of user (or system) intent. Defining them as distinct classes makes every triggerable action explicit and type-safe.

**Location**: `presentation/bloc/event/<feature>/`

Create one file per event:

| File | Class | Parameters |
|---|---|---|
| `<feature>_event.dart` | `<Feature>Event extends Equatable` | none |
| `get_all_<entities>_event.dart` | `GetAll<Entities>Event extends <Feature>Event` | none |
| `get_<entity>_by_id_event.dart` | `Get<Entity>ByIdEvent extends <Feature>Event` | `String _id` (private + getter) |

**Parameterized event pattern**:

```dart
class Get<Entity>ByIdEvent extends <Feature>Event {
  final String _id;
  const Get<Entity>ByIdEvent({required String id}) : _id = id;
  String get id => _id;

  @override
  List<Object> get props => [_id];
}
```

---

## Step 10 — States (Presentation)

**Why**: States model every possible condition the UI can be in. Having distinct classes for each condition makes `BlocBuilder` conditions unambiguous.

**Location**: `presentation/bloc/state/<feature>/`

Create exactly these 6 state files per feature:

| Class | Data | Purpose |
|---|---|---|
| `<Feature>State` (base) | none | Abstract base — do not use directly |
| `Initial<Feature>State` | none | BLoC created, no action taken |
| `<Feature>LoadingState` | none | Async operation in progress |
| `<Feature>SuccessState` | `List<Entity>` | GetAll succeeded |
| `<Feature>GetByIdStateSuccess` | `Entity` | GetById succeeded |
| `<Feature>ErrorState` | `String _message` (private) | Any operation failed |

**Data-carrying state pattern**:

```dart
class <Feature>SuccessState extends <Feature>State {
  final List<<Entity>> items;
  const <Feature>SuccessState({required this.items});

  @override
  List<Object> get props => [items];
}
```

**Error state pattern** (private field):

```dart
class <Feature>ErrorState extends <Feature>State {
  final String _message;
  const <Feature>ErrorState({required String message}) : _message = message;
  String get message => _message;

  @override
  List<Object> get props => [_message];
}
```

---

## Step 11 — BLoC (Presentation)

**Why**: The BLoC is the single state authority for the feature. It receives events, calls use cases, and emits states that the UI reacts to.

**Location**: `presentation/bloc/<feature>_bloc.dart`

**Implementation pattern**:

```dart
const serverFailureMessage = 'Server Failure';

class <Feature>Bloc extends Bloc<<Feature>Event, <Feature>State> {
  final GetAll<Entities> _getAll;
  final Get<Entity>ById _getById;

  <Feature>Bloc({
    required GetAll<Entities> getAll,
    required Get<Entity>ById getById,
  })  : _getAll = getAll,
        _getById = getById,
        super(Initial<Feature>State()) {
    on<GetAll<Entities>Event>(_getAllHandler);
    on<Get<Entity>ByIdEvent>(_getByIdHandler);
  }

  Future<void> _getAllHandler(
    GetAll<Entities>Event event,
    Emitter<<Feature>State> emit,
  ) async {
    emit(<Feature>LoadingState());
    final either = await _getAll(NoParams());
    _emitGetAllResult(either, emit);
  }

  Future<void> _getByIdHandler(
    Get<Entity>ByIdEvent event,
    Emitter<<Feature>State> emit,
  ) async {
    emit(<Feature>LoadingState());
    final either = await _getById(Params(id: event.id));
    _emitGetByIdResult(either, emit);
  }

  String _mapFailureToMessage(Failure failure) {
    switch (failure.runtimeType) {
      case ServerFailure _: return serverFailureMessage;
      default: return 'Unexpected error';
    }
  }

  void _emitGetAllResult(
    Either<Failure, List<<Entity>>> either,
    Emitter<<Feature>State> emit,
  ) async {
    await either.fold(
      (f) async => emit(<Feature>ErrorState(message: _mapFailureToMessage(f))),
      (items) async => emit(<Feature>SuccessState(items: items)),
    );
  }

  void _emitGetByIdResult(
    Either<Failure, <Entity>> either,
    Emitter<<Feature>State> emit,
  ) async {
    await either.fold(
      (f) async => emit(<Feature>ErrorState(message: _mapFailureToMessage(f))),
      (item) async => emit(<Feature>GetByIdStateSuccess(item: item)),
    );
  }
}
```

---

## Step 12 — Register Dependencies

**Why**: All classes must be registered in the service locator before they can be resolved. Missing registration causes runtime crashes.

**Location**: `lib/injection_container.dart`

Add registrations in bottom-up order within `initServiceLocator()`:

```dart
// 1. External client (register http.Client ONCE across all features — skip if already registered)
serviceLocator.registerLazySingleton(() => Client());

// 2. DataSource
serviceLocator.registerLazySingleton<<Feature>DataSource>(
  () => <Feature>DataSourceImpl(client: serviceLocator()),
);

// 3. Repository
serviceLocator.registerLazySingleton<<Entity>Repository>(
  () => <Entity>RepositoryImpl(dataSource: serviceLocator()),
);

// 4. Use cases
serviceLocator.registerLazySingleton(() => GetAll<Entities>(serviceLocator()));
serviceLocator.registerLazySingleton(() => Get<Entity>ById(serviceLocator()));

// 5. BLoC
serviceLocator.registerFactory(
  () => <Feature>Bloc(
    getAll: serviceLocator(),
    getById: serviceLocator(),
  ),
);
```

---

## Step 13 — Add API Constants

**Why**: URL strings must never be hardcoded outside `ApiConstants`. Centralizing them prevents duplication and makes base URL changes trivial.

**Location**: `lib/core/constants/api_constants.dart`

Add the new endpoint constant:

```dart
static const String <feature> = '/api/<resource>';
```

---

## Step 14 — Initialize DI in main.dart

**Why**: The service locator must be populated before any widget tries to resolve a dependency.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initServiceLocator();
  runApp(const MyApp());
}
```

---

## Step 15 — Write Tests

**Why**: Tests verify that use cases correctly delegate to repositories, and that BLoCs emit the correct state sequences.

Minimum requirement per feature:
- Use case test: success path and failure path for each use case
- BLoC test: state sequence for each event handler (loading → success, loading → error)

See `12-testing.md` for the full pattern.

---

## Completion

Before marking the feature complete, run the **New Feature Checklist** from `06-checklists.md`.
