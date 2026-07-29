# 03 — Development Rules

## Purpose of This Document

Mandatory engineering standards. Every rule in this document is a requirement. Rules marked **Always** must never be violated. Rules marked **Never** apply without exception.

---

## Naming Conventions

### Files and Folders

| Type | Convention | Example |
|---|---|---|
| All Dart files | `snake_case` | `entity_repository_impl.dart` |
| All folders | `snake_case` | `use_cases/`, `remote_data_source/` |
| Feature folders | `snake_case`, noun | `peta_digital/`, `road/` |

### Classes

| Type | Convention | Example |
|---|---|---|
| Entity | `PascalCase`, no suffix | `Report`, `Location` |
| Model | Entity name + `Model` | `ReportModel` |
| Repository interface | Entity + `Repository` | `ReportRepository` |
| Repository implementation | Entity + `RepositoryImpl` | `ReportRepositoryImpl` |
| DataSource interface | Entity + `DataSource` | `ReportDataSource` |
| DataSource implementation | Entity + `DataSourceImpl` | `ReportDataSourceImpl` |
| Use case | Verb + noun (no suffix) | `GetAllReports`, `GetReportById` |
| BLoC | Feature + `Bloc` | `ReportBloc` |
| Base event | Feature + `Event` | `ReportEvent` |
| Concrete event | Operation name + `Event` | `GetAllReportsEvent` |
| Base state | Feature + `State` | `ReportState` |
| Initial state | `Initial` + Feature + `State` | `InitialReportState` |
| Loading state | Feature + `LoadingState` | `ReportLoadingState` |
| Success state (list) | Feature + `SuccessState` | `ReportSuccessState` |
| Success state (single) | Feature + `GetByIdStateSuccess` | `ReportGetByIdStateSuccess` |
| Error state | Feature + `ErrorState` | `ReportErrorState` |
| Use case params | `Params` (defined in same file) | `Params` |
| Response wrapper | Entity + `Response` | `ReportResponse` |
| API constants | Category + `Constants` | `ApiConstants` |

---

## Entity Rules

**Purpose**: Entities are the pure domain objects. They represent business concepts and enforce immutability. They have no awareness of JSON, HTTP, or Flutter.

**Always:**
- Extend `Equatable`
- Declare all fields as private (leading underscore prefix)
- Expose fields only through public getters
- Override `props` with all fields to enable value equality
- Mark constructors `const`
- Place in `domain/entities/`

**Never:**
- Add `fromJson` or `toJson` to an entity
- Import any package from the data or presentation layers
- Import `flutter` packages
- Add business logic methods — entities are data only

**Pattern:**

```dart
class Entity extends Equatable {
  final String _id;
  final String _name;

  const Entity({required String id, required String name})
      : _id = id, _name = name;

  String get id => _id;
  String get name => _name;

  @override
  List<Object?> get props => [_id, _name];
}
```

---

## Model Rules

**Purpose**: Models extend entities to add serialization. The inheritance relationship means a Model can substitute for its Entity anywhere in the codebase — no conversion needed.

**Always:**
- Extend the corresponding domain entity
- Use `super.fieldName` in the constructor to delegate to entity
- Implement `factory fromJson(Map<String, dynamic> json)`
- Implement `Map<String, dynamic> toJson()`
- Use inherited getters (not field names) inside `toJson()`
- Place in `data/models/`

**Never:**
- Redefine fields already declared in the parent entity
- Import Flutter packages
- Import `http` or networking packages

**Pattern:**

```dart
class EntityModel extends Entity {
  const EntityModel({required super.id, required super.name});

  factory EntityModel.fromJson(Map<String, dynamic> json) {
    return EntityModel(
      id: json['id']?.toString() ?? '',
      name: json['name'] ?? '',
    );
  }

  Map<String, dynamic> toJson() => {'id': id, 'name': name};
}
```

---

## Repository Rules

### Interface (Domain)

**Purpose**: Declares what data operations the domain requires, without specifying how they are performed. Use cases depend only on this interface.

**Always:**
- Declare as `abstract class` in `domain/repositories/`
- Return `Future<Either<Failure, T>>` for every method
- Use domain entity types in all return signatures

**Never:**
- Include any implementation detail
- Import data layer classes

**Pattern:**

```dart
abstract class EntityRepository {
  Future<Either<Failure, List<Entity>>> getAll();
  Future<Either<Failure, Entity>> getById(String id);
}
```

### Implementation (Data)

**Purpose**: Implements the domain contract. Delegates to a DataSource and converts results to `Either`.

**Always:**
- Place in `data/repositories/`
- Accept the DataSource interface via named constructor parameter
- Store the DataSource in a private field
- Wrap all DataSource calls in `try/catch`
- Return `Right(result)` on success
- Return `Left(ServerFailure())` when catching `ServerFailure`

**Never:**
- Call `http.Client` directly
- Return raw model types — the entity-model inheritance handles type compatibility

---

## DataSource Rules

### Interface (Data)

**Purpose**: Declares what remote operations are available, independently of the HTTP implementation. This boundary enables mocking in tests.

**Always:**
- Declare as `abstract class` in `data/data_sources/remote_data_source/`
- Return model types (`Future<List<EntityModel>>`, `Future<EntityModel>`)

### Implementation (Data)

**Purpose**: Performs actual HTTP requests, parses JSON, and returns models.

**Always:**
- Accept `http.Client` via named constructor parameter, store in private field
- Use `ApiConstants` for all URL construction — never hardcode URLs
- Delegate public methods to private helper methods (`_getFromUrl`, etc.)
- Set `'Content-Type': 'application/json'` on every request
- Throw `ServerFailure()` when `statusCode != 200`

**Never:**
- Hardcode any URL, ID, or path segment in a method body
- Use `print()` for logging
- Throw `Exception()` — throw `ServerFailure()` so `RepositoryImpl` can catch it

---

## Use Case Rules

**Purpose**: Use cases are the application's operations. Each represents one user-facing action. They orchestrate repository calls and return results to the BLoC.

**Always:**
- Implement `UseCase<ReturnType, ParamsType>` from `core/use_cases/`
- Accept the repository interface via constructor (not the implementation)
- Store repository in a private field
- Use `NoParams` when no input is required
- Define a `Params` class in the same file when input is required

**Never:**
- Add more than one public method (`call` is the only public interface)
- Import the data layer
- Contain business logic beyond orchestrating repository calls

**Pattern — parameterless:**

```dart
class GetAllEntities implements UseCase<List<Entity>, NoParams> {
  final EntityRepository _repository;
  GetAllEntities(this._repository);

  @override
  Future<Either<Failure, List<Entity>>> call(NoParams params) async {
    return await _repository.getAll();
  }
}
```

**Pattern — with params:**

```dart
class GetEntityById implements UseCase<Entity, Params> {
  final EntityRepository _repository;
  GetEntityById(this._repository);

  @override
  Future<Either<Failure, Entity>> call(Params params) async {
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

## BLoC Rules

**Purpose**: BLoC translates events into states. It is the sole source of UI state within a feature.

**Always:**
- Extend `Bloc<FeatureEvent, FeatureState>`
- Set the initial state in the `super()` call as `InitialFeatureState()`
- Register all event handlers in the constructor using `on<EventType>(handler)`
- Emit `LoadingState` as the first action in every handler
- Use `Either.fold()` — never `isLeft()`/`isRight()`
- Delegate fold logic to private `_emit<X>Result(either, emit)` helpers
- Map all failure types to messages in `_mapFailureToMessage(Failure)`

**Never:**
- Call `emit()` outside an active stream context
- Import the data layer
- Navigate or perform side effects directly — use `BlocListener` in the UI
- Use `setState()` or any non-BLoC state management

**Handler pattern:**

```dart
Future<void> _getEntityByIdHandler(
  GetEntityByIdEvent event,
  Emitter<FeatureState> emit,
) async {
  emit(FeatureLoadingState());
  final either = await _getEntityById(Params(id: event.id));
  _emitGetEntityByIdResult(either, emit);
}
```

---

## Error Handling Rules

**Always:**
- Use `Either<Failure, T>` at all layer boundaries (repository, use case)
- Throw `ServerFailure()` in DataSourceImpl when the HTTP response is not 200
- Catch `ServerFailure` in RepositoryImpl and return `Left(ServerFailure())`
- Handle every `Failure` subtype in the BLoC's `_mapFailureToMessage()`

**Never:**
- Throw `Exception()` from a DataSourceImpl — it bypasses `RepositoryImpl`'s catch
- Let exceptions propagate above the repository layer
- Return `null` to signal failure

### Failure Hierarchy

```
Failure (abstract, core)
  └── ServerFailure      ← network or HTTP errors
  └── CacheFailure       ← local storage errors (when implemented)
```

Add a new `Failure` subclass to `core/failures/` for each new category of failure. Update `_mapFailureToMessage()` in every BLoC to handle it.

---

## Dependency Injection Rules

**Always:**
- Register all dependencies in `lib/injection_container.dart`
- Use `registerFactory` for BLoCs
- Use `registerLazySingleton` for use cases, repositories, data sources, and external clients
- Bind abstract types for repositories and data sources
- Call `await initServiceLocator()` in `main()` before `runApp()`

**Never:**
- Instantiate dependencies directly inside widgets or BLoC classes
- Register the same type more than once

See `11-dependency-injection.md` for the complete specification.

---

## API Rules

**Always:**
- Define all base URLs and endpoint paths in `ApiConstants` (`core/constants/api_constants.dart`)
- Construct URLs by concatenating `ApiConstants.baseUrl + ApiConstants.endpoint`
- Use `'Content-Type': 'application/json'` on all requests
- Check `statusCode == 200` explicitly

**Never:**
- Hardcode any URL string outside of `ApiConstants`
- Ignore non-200 status codes

---

## Code Quality Rules

**Always:**
- Use `const` constructors wherever possible
- Prefer named parameters for constructor clarity
- Format code to Dart standards (`dart format`)

**Never:**
- Use `print()` in committed code
- Leave hardcoded values (IDs, strings, numbers) inside method bodies
- Suppress lint rules without a comment explaining the reason
