# 11 — Dependency Injection

## Purpose of This Document

Complete specification for the dependency injection system: why it is used, how classes are registered, how dependencies are resolved, and what rules govern every registration decision.

---

## Why Dependency Injection

Without DI, every class constructs its own dependencies. This creates hidden coupling, makes testing impossible without real HTTP clients or databases, and makes swapping implementations difficult.

With `GetIt` as a service locator:
- Every class declares what it needs (via constructor parameters)
- The locator provides the correct implementation at runtime
- Tests can register mock implementations without changing production code
- The dependency graph is visible in one file (`injection_container.dart`)

---

## Service Locator Instance

Declared as a top-level variable in `lib/injection_container.dart`:

```dart
final serviceLocator = GetIt.instance;
```

This is the only `GetIt` instance in the project. Do not call `GetIt.asNewInstance()` or create additional instances.

---

## Initialization

The init function is `async` and must be awaited before `runApp()`:

```dart
// lib/injection_container.dart
Future<void> initServiceLocator() async {
  // all registrations
}

// lib/main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await initServiceLocator();
  runApp(const MyApp());
}
```

`WidgetsFlutterBinding.ensureInitialized()` is required before any async operations in `main()`.

---

## Registration Types

| Method | Lifecycle | Required For |
|---|---|---|
| `registerFactory` | New instance on every call | BLoC |
| `registerLazySingleton` | One instance, created on first access | Use cases, repositories, data sources, `http.Client` |
| `registerSingleton` | One instance, created immediately | *(not used in this project)* |

### Why BLoC Uses `registerFactory`

BLoCs carry UI state. Two screens showing the same feature must not share state. `registerFactory` guarantees a fresh BLoC instance for each `BlocProvider`.

### Why Services Use `registerLazySingleton`

Use cases, repositories, and data sources are stateless. Sharing one instance is safe and avoids repeated object creation.

---

## Registration Order

Registrations must follow bottom-up order within `initServiceLocator()`. Dependencies must be registered before the classes that depend on them.

```
1. External clients (http.Client, SharedPreferences, etc.)
2. Data Sources
3. Repositories
4. Use Cases
5. BLoCs
```

---

## Registration Patterns

### External Client (once per project)

```dart
serviceLocator.registerLazySingleton(() => Client());
```

Register `http.Client` exactly once. All DataSourceImpl instances share it via `serviceLocator()` resolution.

### DataSource (abstract type binding)

```dart
serviceLocator.registerLazySingleton<<Feature>DataSource>(
  () => <Feature>DataSourceImpl(client: serviceLocator()),
);
```

The type parameter `<Feature>DataSource` (abstract) must be specified. Classes depending on this use `serviceLocator<FeatureDataSource>()` — they must not know about `DataSourceImpl`.

### Repository (abstract type binding)

```dart
serviceLocator.registerLazySingleton<<Entity>Repository>(
  () => <Entity>RepositoryImpl(dataSource: serviceLocator()),
);
```

Same rule: bind to the abstract type, not the implementation.

### Use Case (concrete, no binding needed)

```dart
serviceLocator.registerLazySingleton(
  () => GetAll<Entities>(serviceLocator()),
);
serviceLocator.registerLazySingleton(
  () => Get<Entity>ById(serviceLocator()),
);
```

Use cases are concrete classes — no abstract binding required.

### BLoC (factory)

```dart
serviceLocator.registerFactory(
  () => <Feature>Bloc(
    getAll: serviceLocator(),
    getById: serviceLocator(),
  ),
);
```

---

## Type Inference in Factories

Inside a factory lambda, `serviceLocator()` infers the required type from the receiving parameter:

```dart
() => EntityRepositoryImpl(dataSource: serviceLocator())
// serviceLocator() infers FeatureDataSource from the parameter type of dataSource
```

This is equivalent to `serviceLocator.get<FeatureDataSource>()`. Both forms are valid.

---

## Resolving Dependencies in Widgets

Widgets access BLoCs through `BlocProvider`, not directly through the service locator:

```dart
// Correct — BlocProvider resolves from serviceLocator
BlocProvider(
  create: (_) => serviceLocator<<Feature>Bloc>(),
  child: FeaturePage(),
)

// Also correct — resolving explicitly
BlocProvider(
  create: (_) => serviceLocator.get<<Feature>Bloc>(),
  child: FeaturePage(),
)
```

Do not access `serviceLocator` inside widget `build()` methods. Resolve dependencies only inside `BlocProvider.create` or equivalent initialization contexts.

---

## Adding a New Feature's Dependencies

When implementing a new feature, append registrations to the existing `initServiceLocator()` function. Do not create a separate initialization function per feature.

Structure the additions in bottom-up order under clearly labeled comments:

```dart
// ── <Feature Name> ──────────────────────────────────────────
// DataSource
serviceLocator.registerLazySingleton<<Feature>DataSource>(
  () => <Feature>DataSourceImpl(client: serviceLocator()),
);
// Repository
serviceLocator.registerLazySingleton<<Entity>Repository>(
  () => <Entity>RepositoryImpl(dataSource: serviceLocator()),
);
// Use Cases
serviceLocator.registerLazySingleton(() => GetAll<Entities>(serviceLocator()));
serviceLocator.registerLazySingleton(() => Get<Entity>ById(serviceLocator()));
// BLoC
serviceLocator.registerFactory(
  () => <Feature>Bloc(getAll: serviceLocator(), getById: serviceLocator()),
);
```

---

## Rules Summary

| Rule | Consequence if violated |
|---|---|
| Register `http.Client` exactly once | Duplicate singleton — unpredictable behavior |
| Use `registerFactory` for BLoCs | State shared across screens |
| Bind abstract types for repos and datasources | Concrete type registered; use cases that depend on abstract type cannot resolve |
| Register in bottom-up order | Resolution fails — dependency not yet registered |
| Call `initServiceLocator()` before `runApp()` | First dependency resolution crashes the app |
| Never instantiate dependencies inside classes | Breaks testability and DI contract |

---

## Current Known Issue

`http.Client` is **missing** from `injection_container.dart`. The app will crash at runtime when any DataSourceImpl is first resolved.

Required fix (add as the first registration):
```dart
import 'package:http/http.dart';

// First line inside initServiceLocator():
serviceLocator.registerLazySingleton(() => Client());
```
