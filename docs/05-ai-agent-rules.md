# 05 — AI Agent Rules

## Purpose of This Document

Direct, deterministic instructions for AI agents. No interpretation required. Every rule is prescriptive.

---

## Primary Directive

Before modifying any file:
1. Identify which architectural layer the file belongs to
2. Apply the layer-specific rules from `03-development-rules.md`
3. Preserve all existing abstractions — never remove an interface or abstract class
4. Apply only the minimum change required by the task

---

## Decision Tree: Starting Any Task

```
Receive task
     │
     ▼
Is this a new feature?
  YES → Follow 04-feature-template.md, every step in order
  NO  ↓

Is this modifying an existing class?
  YES → Identify layer → Apply 03-development-rules.md → Preserve abstractions
  NO  ↓

Is this a bug fix?
  YES → Fix only the identified bug → Do not refactor → Run bug fix checklist (06-checklists.md)
  NO  ↓

Is this a UI task?
  YES → Work only in presentation/bloc/ or presentation/pages/ or presentation/widgets/
        → Do not touch domain or data layers
  NO  ↓

Re-read 05-ai-agent-rules.md and reclassify the task
```

---

## Decision Tree: Need a New API Endpoint?

```
New endpoint needed?
     │
     ▼
Is the base URL already in ApiConstants?
  YES → Add only the endpoint path constant
  NO  → Add base URL and endpoint path to ApiConstants

→ Use ${ApiConstants.baseUrl}${ApiConstants.<endpoint>} in DataSourceImpl
→ Never hardcode any URL string inside a method body
```

---

## Decision Tree: Need a New Domain Object?

```
New domain concept needed?
     │
     ▼
Does an entity exist for this concept?
  YES → Does a model extending it exist?
          YES → Proceed to DataSource/Repository
          NO  → Create EntityModel extending Entity in data/models/
  NO  → Create Entity in domain/entities/ first
         Then create EntityModel in data/models/ extending that entity
         Never create a model without a corresponding entity
```

---

## Decision Tree: Need a New Repository Operation?

```
Need a new data operation (e.g., create, update, delete)?
     │
     ▼
Is the method declared in the repository interface (domain)?
  YES → Implement it in RepositoryImpl → Add to DataSource interface → Implement in DataSourceImpl
  NO  → Add method to repository interface (domain) FIRST
         Then implement in RepositoryImpl
         Then add to DataSource interface
         Then implement in DataSourceImpl

Order is mandatory: interface before implementation, domain before data
```

---

## Decision Tree: Need a New BLoC State?

```
New UI condition to represent?
     │
     ▼
Does an existing state class cover this condition?
  YES → Reuse the existing state
  NO  → Create a new state file in presentation/bloc/state/<feature>/
         Extend the base <Feature>State
         Override props if the state carries data
         Update BlocBuilder in widgets to handle the new state
         Add to _mapFailureToMessage() if it is an error variant
```

---

## Decision Tree: Need to Register a New Class?

```
New class created that will be injected somewhere?
     │
     ▼
What type is it?
  BLoC        → registerFactory
  Use case    → registerLazySingleton
  Repository  → registerLazySingleton<AbstractType>(() => ConcreteImpl(...))
  DataSource  → registerLazySingleton<AbstractType>(() => ConcreteImpl(...))
  http.Client → registerLazySingleton (ONCE — check if already registered first)

→ Register in injection_container.dart
→ Follow bottom-up order: external clients → datasources → repos → usecases → blocs
```

---

## Layer-Specific Rules

### When Editing Domain Layer Files

- Must not import any `data/` package
- Must not import `flutter` packages
- Must not add serialization logic to entities
- Must not add HTTP logic to use cases
- Repository interface must declare methods with `Either<Failure, T>` return types

### When Editing Data Layer Files

- Must not import `presentation/` packages
- DataSourceImpl must use `ApiConstants` for all URLs
- DataSourceImpl must throw `ServerFailure()` (not `Exception()`) on error
- RepositoryImpl must catch `ServerFailure` and return `Left(ServerFailure())`
- All dependencies must be injected via constructor

### When Editing Presentation Layer Files

- Must not import `data/` packages
- Must not call `http.Client` or any network package
- BLoC handlers must emit `LoadingState` before any async operation
- BLoC handlers must use `Either.fold()` for result branching
- Must not navigate or show dialogs from inside a BLoC handler

### When Editing injection_container.dart

- Must register in bottom-up order
- Must bind abstract types for repositories and datasources
- Must use `registerFactory` for BLoCs
- Must not register `http.Client` more than once
- Must import every class being registered

---

## Code Modification Principles

**Preserve architecture.**
Every class must remain in its designated layer. Do not move files across layer boundaries.

**Preserve abstractions.**
Never remove or bypass an abstract class or interface. If a concrete class calls another concrete class directly, introduce the interface.

**Reuse before creating.**
Before creating a new class, check whether an existing class covers the responsibility. `serviceLocator<T>()` resolves existing dependencies.

**Minimum viable change.**
Fix only what the task requires. Do not rename, restructure, or reformat surrounding code.

**No code churn.**
Do not reformat files that are not being modified. Do not sort imports or change whitespace in unrelated files.

---

## When Adding New Functionality

1. Follow `04-feature-template.md` in its exact step order
2. Use the existing `http.Client` registration — do not create a second one
3. Use `ApiConstants` — do not add URL strings anywhere else
4. Add a new `Failure` subclass only when the failure category is genuinely new
5. Register every new class in `injection_container.dart`
6. Write tests (use case + BLoC) before marking the feature complete

---

## When Uncertain

1. Open the closest existing file of the same type in the same feature folder
2. Follow the same pattern exactly
3. Prefer consistency with existing code over introducing a cleaner or newer pattern
4. Do not introduce new architectural patterns, packages, or abstractions without explicit instruction
5. If a task is ambiguous, apply the most conservative interpretation

---

## Known Project Issues

These bugs exist in the current codebase. When modifying any related file, fix the applicable issue as part of the task.

| # | Issue | File | Required Fix |
|---|---|---|---|
| 1 | `http.Client` not registered | `injection_container.dart` | Add `serviceLocator.registerLazySingleton(() => Client())` |
| 2 | `initServiceLocator()` not called | `main.dart` | Add `await initServiceLocator()` before `runApp()` |
| 3 | ID parameter ignored in getById | `complaint_data_source_impl.dart` | Replace hardcoded `/20` with `/$id` |
| 4 | Wrong exception type thrown | `complaint_data_source_impl.dart` | Replace `throw Exception(...)` with `throw ServerFailure()` |
| 5 | Response wrapper class unused | `complaint_data_source_impl.dart` | Use the response wrapper or remove it |

Apply the fix to the touched file. Do not fix unrelated issues in files not being modified.

---

## Prohibited Actions

These actions are unconditionally forbidden:

- Calling `setState()` from inside a BLoC
- Accessing `BuildContext` from inside a BLoC, use case, or repository
- Importing a `data/` package from a `domain/` file
- Importing a `presentation/` package from a `data/` or `domain/` file
- Using `GetIt.instance` directly inside a widget — use `BlocProvider`
- Placing shared logic inside a feature folder — shared logic belongs in `core/`
- Importing one feature's classes from another feature
- Registering the same type twice in `injection_container.dart`
- Throwing `Exception()` from a DataSourceImpl
- Hardcoding any URL, ID, or magic string outside `ApiConstants`
