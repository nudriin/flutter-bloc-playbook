# 06 — Checklists

## Purpose of This Document

Actionable checklists for AI agents. Complete every applicable item before declaring a task done.

---

## New Feature Checklist

Reference: `04-feature-template.md`

### Folder Structure
- [ ] Feature folder created: `lib/features/<feature>/`
- [ ] All subfolders exist: `data/`, `domain/`, `presentation/`
- [ ] `data/` subfolders: `data_sources/remote_data_source/`, `models/`, `repositories/`, `response/`
- [ ] `domain/` subfolders: `entities/`, `repositories/`, `use_cases/`
- [ ] `presentation/` subfolders: `bloc/`, `bloc/event/<feature>/`, `bloc/state/<feature>/`

### Domain Layer
- [ ] Entity created in `domain/entities/`
  - [ ] Extends `Equatable`
  - [ ] All fields are private with public getters
  - [ ] `props` overridden with all fields
  - [ ] Constructor is `const`
  - [ ] No `fromJson`/`toJson` present
- [ ] Repository interface created in `domain/repositories/`
  - [ ] Returns `Either<Failure, T>` for all methods
  - [ ] Uses entity types, not model types
- [ ] Use cases created in `domain/use_cases/`
  - [ ] Each implements `UseCase<ReturnType, ParamsType>`
  - [ ] `Params` class defined in same file if input required

### Data Layer
- [ ] Model created in `data/models/`
  - [ ] Extends entity
  - [ ] Uses `super.field` in constructor
  - [ ] `fromJson` factory implemented
  - [ ] `toJson` method implemented
- [ ] Response wrapper created in `data/response/`
  - [ ] Parses `json['data']` as a list
- [ ] DataSource interface created in `data/data_sources/remote_data_source/`
  - [ ] Returns model types
- [ ] DataSource implementation created
  - [ ] Uses `ApiConstants` for all URL construction
  - [ ] Throws `ServerFailure()` on non-200 status
  - [ ] HTTP logic in private helper methods
  - [ ] No `print()` calls
- [ ] Repository implementation created in `data/repositories/`
  - [ ] Catches `ServerFailure`, returns `Left(ServerFailure())`
  - [ ] Returns `Right(result)` on success

### Presentation Layer
- [ ] Base event and all concrete events created
  - [ ] Each event extends the feature's base event
  - [ ] Parameters are private with public getters
- [ ] Base state and all 5 concrete states created
  - [ ] Initial, Loading, Success, GetByIdSuccess, Error
  - [ ] Data-carrying states override `props`
  - [ ] Error state has private `_message` with getter
- [ ] BLoC created
  - [ ] Extends `Bloc<Event, State>`
  - [ ] Initial state is `Initial<Feature>State()`
  - [ ] All handlers registered in constructor
  - [ ] Every handler emits `LoadingState` first
  - [ ] `Either.fold()` used in all emit helpers
  - [ ] `_mapFailureToMessage()` handles all `Failure` types

### Infrastructure
- [ ] New endpoint constant added to `ApiConstants` if needed
- [ ] All registrations added to `injection_container.dart`
  - [ ] `http.Client` registered (if not already present — once only)
  - [ ] DataSource registered as `registerLazySingleton<AbstractType>`
  - [ ] Repository registered as `registerLazySingleton<AbstractType>`
  - [ ] Use cases registered as `registerLazySingleton`
  - [ ] BLoC registered as `registerFactory`
- [ ] `initServiceLocator()` called in `main.dart` with `await`
- [ ] `WidgetsFlutterBinding.ensureInitialized()` called before DI init

### Testing
- [ ] Use case tests written (success + failure paths)
- [ ] BLoC tests written (all event handlers, loading → success, loading → error)

---

## Bug Fix Checklist

- [ ] Root cause identified in exactly one layer
- [ ] Fix applied only to the identified location
- [ ] No unrelated code modified (no reformatting, renaming, or restructuring)
- [ ] Layer boundary rules verified — fix does not introduce cross-layer imports
- [ ] If the bug is in DataSourceImpl: ensure `ServerFailure()` is thrown, not `Exception()`
- [ ] If the bug is in RepositoryImpl: ensure `ServerFailure` is caught and `Left` is returned
- [ ] If the bug involves a parameter not being passed: trace the full chain (Event → BLoC → UseCase → Repository → DataSource)
- [ ] Known issues in `05-ai-agent-rules.md` checked — fix any in the touched file

---

## Refactoring Checklist

- [ ] Layer boundaries unchanged after refactoring
- [ ] All abstract interfaces preserved
- [ ] All concrete classes still implement their interfaces
- [ ] No business logic moved to a different layer
- [ ] `injection_container.dart` updated if class names changed
- [ ] All import paths updated after file rename or move
- [ ] No behavioral change introduced

---

## API Integration Checklist

- [ ] New endpoint path added to `ApiConstants`
- [ ] DataSource interface declares the new method
- [ ] DataSource implementation uses `ApiConstants` for URL
- [ ] DataSource implementation throws `ServerFailure()` on error
- [ ] Repository interface declares the new method with `Either<Failure, T>`
- [ ] Repository implementation catches `ServerFailure`, returns `Left`
- [ ] New use case created (if new distinct operation)
- [ ] New BLoC event and handler added
- [ ] New BLoC state added for success path
- [ ] All new classes registered in `injection_container.dart`
- [ ] JSON field names verified against actual API response

---

## BLoC Modification Checklist

- [ ] New event class created in `event/<feature>/`
- [ ] New event extends the base feature event
- [ ] Handler registered in BLoC constructor: `on<NewEvent>(handler)`
- [ ] Handler emits `LoadingState` first
- [ ] Handler uses `Either.fold()` for result processing
- [ ] New state class created if needed (in `state/<feature>/`)
- [ ] New state extends base feature state
- [ ] New state overrides `props` if it carries data
- [ ] `_mapFailureToMessage()` handles all relevant `Failure` types
- [ ] BlocBuilder in widget updated to handle any new state

---

## Dependency Injection Checklist

- [ ] Every new injectable class is registered in `injection_container.dart`
- [ ] BLoC uses `registerFactory`
- [ ] Use cases, repositories, datasources use `registerLazySingleton`
- [ ] Abstract types are bound for repositories and datasources
- [ ] `http.Client` registered exactly once (not per feature)
- [ ] Registration order: external → datasource → repository → usecase → bloc
- [ ] `initServiceLocator()` is `async` and awaited in `main()`

---

## Pre-Commit Checklist

Before finalizing any change set:

- [ ] No `print()` statements anywhere in committed files
- [ ] No hardcoded URLs, IDs, or magic strings outside `ApiConstants`
- [ ] No unused imports in modified files
- [ ] Every abstract interface method is implemented in its concrete class
- [ ] All new files are in the correct folder per `07-folder-structure.md`
- [ ] All new class names follow the conventions in `03-development-rules.md`
- [ ] `injection_container.dart` contains all required registrations
- [ ] No known issues in `05-ai-agent-rules.md` were worsened
