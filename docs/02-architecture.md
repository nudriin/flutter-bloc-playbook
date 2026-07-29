# 02 — Architecture

## Purpose of This Document

Define the software architecture: what each layer is responsible for, why those responsibilities exist, how layers interact, and how data moves through the system.

---

## Architectural Pattern

**Clean Architecture** with **BLoC** for presentation state management.

### The Core Rule

Dependencies point inward. Outer layers depend on inner layers. Inner layers never depend on outer layers.

```
┌──────────────────────────────────────────┐
│             PRESENTATION                 │
│       (BLoC, Events, States, UI)         │
│                                          │
│  ┌────────────────────────────────────┐  │
│  │              DOMAIN                │  │
│  │  (Entities, UseCases, Interfaces)  │  │
│  │                                    │  │
│  │  ┌──────────────────────────────┐  │  │
│  │  │             DATA             │  │  │
│  │  │  (Models, DataSources, Impl) │  │  │
│  │  └──────────────────────────────┘  │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

Allowed dependency directions:
- `Presentation` → `Domain` ✅
- `Data` → `Domain` ✅
- `Domain` → nothing ✅
- `Presentation` → `Data` ❌
- `Domain` → `Data` ❌
- `Domain` → `Presentation` ❌

---

## Layer Responsibilities

### Domain Layer

**Why it exists**: The domain layer is the application's business core. It defines what the application does, independent of how it does it. No Flutter widget, no HTTP call, no JSON parser should ever appear here.

**Responsibilities**:
- Define domain entities (pure data objects representing business concepts)
- Declare repository contracts (abstract interfaces only — no implementation)
- Define use cases (one class per operation, orchestrates repository calls)

**Allowed dependencies**: `dartz`, `equatable` only. No Flutter, no `http`, no data layer imports.

---

### Data Layer

**Why it exists**: The data layer is the technical implementation of domain contracts. It knows how to fetch data from a remote API, how to parse JSON, and how to convert raw API responses into domain entities.

**Responsibilities**:
- Implement repository interfaces declared in domain
- Define data source interfaces and their HTTP implementations
- Define models that extend domain entities and add serialization
- Wrap list API responses in dedicated response classes

**Allowed dependencies**: `domain` layer, `http`, `dart:convert`, `core/`.

---

### Presentation Layer

**Why it exists**: The presentation layer translates user intent into domain operations and domain results into UI state. It must never contain business logic.

**Responsibilities**:
- Define events (user actions or system triggers)
- Define states (possible UI conditions)
- Process events and emit states via BLoC
- Provide UI widgets and pages (not yet implemented)

**Allowed dependencies**: `domain/entities/`, `domain/use_cases/`, `flutter_bloc`, `equatable`.

---

### Core Layer

**Why it exists**: Cross-feature abstractions that are shared by all features. Prevents duplication of foundational contracts.

**Contents**:
- `UseCase<Type, Params>` abstract class + `NoParams`
- `Failure` abstract class (extends `Equatable`)
- Concrete failure types (`ServerFailure`, etc.)
- `ApiConstants` — base URL and endpoint strings

**Rule**: Only place something in `core/` if it is used by two or more features.

---

## Feature Organization

All features live under `lib/features/`. Each feature is a self-contained vertical slice:

```
lib/features/<feature>/
├── data/        ← implements domain contracts
├── domain/      ← business rules and interfaces
└── presentation/ ← BLoC, events, states, widgets
```

Features must not import from each other. Cross-feature shared code belongs in `core/`.

---

## Data Flow

### Outbound (User Action → API Call)

```
Widget
  └─ dispatches Event via context.read<Bloc>().add(event)
       └─ BLoC handler
            ├─ emit(LoadingState)
            └─ calls UseCase(params)
                  └─ calls Repository.method(args)   [abstract]
                        └─ RepositoryImpl.method(args)
                              └─ calls DataSource.method(args)  [abstract]
                                    └─ DataSourceImpl.method(args)
                                          └─ http.Client.get(uri)
                                                └─ Remote API
```

### Inbound (API Response → UI State)

```
Remote API
  └─ HTTP response body (JSON)
       └─ DataSourceImpl parses JSON → Model
            └─ RepositoryImpl receives Model
                 └─ Model extends Entity → passed as Either<Failure, Entity>
                      └─ UseCase returns Either unchanged
                           └─ BLoC folds Either
                                ├─ Left(Failure)  → emit(ErrorState)
                                └─ Right(Entity)  → emit(SuccessState)
                                                        └─ Widget rebuilds
```

---

## Model–Entity Relationship

**Why**: Domain entities must not contain serialization logic (no `fromJson`/`toJson`). But data must be converted from JSON into domain objects. The solution is inheritance: a `Model` class extends the `Entity`, making it substitutable at domain boundaries while adding serialization in the data layer.

```
Entity          ← pure domain object, no JSON logic
   ▲
   │ extends
Model           ← adds fromJson(), toJson()
```

A `Model` instance can be passed wherever an `Entity` is expected, without conversion.

---

## Error Handling Flow

```
DataSourceImpl
  └─ throws ServerFailure()   (on non-200 status)
       └─ RepositoryImpl catches ServerFailure
            └─ returns Left(ServerFailure())
                 └─ UseCase returns Either unchanged
                      └─ BLoC folds:
                           └─ Left → _mapFailureToMessage() → emit(ErrorState)
```

Failures never propagate as raw exceptions above the repository layer.

---

## State Flow

```
InitialState   (BLoC just created)
     │
     │ any Event dispatched
     ▼
LoadingState
     │
 ┌───┴───┐
 │       │
success  failure
 │       │
 ▼       ▼
SuccessState   ErrorState
```

Every event resets to `LoadingState` before the async operation begins.

---

## Dependency Injection

`GetIt` serves as a service locator. All classes are registered in `lib/injection_container.dart`. No class constructs its own dependencies; all dependencies are resolved through the locator.

Registration order (bottom-up): external clients → data sources → repositories → use cases → BLoCs.

See `11-dependency-injection.md` for the complete specification.

---

## API Contract

The remote API follows these patterns:

| Operation | Method | Response Shape |
|---|---|---|
| Get all resources | GET `/api/<resource>` | `{ "data": [ ...objects ] }` |
| Get single resource | GET `/api/<resource>/{id}` | flat object (no `data` wrapper) |

All API base URLs and endpoint paths are defined in `core/constants/api_constants.dart`. Never hardcode URLs elsewhere.
