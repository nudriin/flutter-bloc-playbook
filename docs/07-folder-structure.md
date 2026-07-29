# 07 — Folder Structure

## Purpose of This Document

Exact folder structure that all features must follow. Every file must be placed in the location defined here. Deviation is a violation of architectural rules.

---

## Why This Structure Exists

The folder structure enforces the Clean Architecture layer separation physically on the filesystem. An agent can determine which layer a file belongs to by its path alone. This prevents accidental cross-layer imports and makes features discoverable without reading code.

---

## Root Structure

```
lib/
├── core/                          # Cross-feature shared abstractions
├── features/                      # One subfolder per feature
├── injection_container.dart       # All GetIt registrations
└── main.dart                      # App entry point

test/                              # Mirrors lib/ structure
docs/                              # This documentation set
```

---

## `lib/core/` — Shared Abstractions

```
lib/core/
├── constants/
│   └── api_constants.dart         # Base URL + all endpoint strings
├── failures/
│   ├── failure.dart               # abstract Failure extends Equatable
│   ├── server_failure.dart        # ServerFailure extends Failure
│   └── failures.dart              # barrel export
└── use_cases/
    └── use_case.dart              # abstract UseCase<Type, Params> + NoParams
```

**Rules for `core/`**:
- A class belongs in `core/` only if it is used by two or more features
- Never place feature-specific logic in `core/`
- When adding a new `Failure` subclass, place it in `core/failures/`
- When adding a new shared constant group, create a new file in `core/constants/`

---

## `lib/features/<feature>/` — Feature Structure

Every feature follows this exact layout:

```
lib/features/<feature>/
│
├── data/
│   ├── data_sources/
│   │   └── remote_data_source/
│   │       ├── <feature>_data_source.dart           # abstract interface
│   │       └── <feature>_data_source_impl.dart      # HTTP implementation
│   ├── models/
│   │   └── <entity>_model.dart                      # extends entity + fromJson/toJson
│   ├── repositories/
│   │   └── <entity>_repository_impl.dart            # implements domain interface
│   └── response/
│       └── <entity>_response.dart                   # wraps list API response
│
├── domain/
│   ├── entities/
│   │   └── <entity>.dart                            # pure domain entity
│   ├── repositories/
│   │   └── <entity>_repository.dart                 # abstract interface
│   └── use_cases/
│       ├── get_all_<entities>.dart                  # UseCase<List<Entity>, NoParams>
│       └── get_<entity>_by_id.dart                  # UseCase<Entity, Params> + Params
│
└── presentation/
    └── bloc/
        ├── <feature>_bloc.dart                      # Bloc<Event, State>
        ├── event/
        │   └── <feature>/
        │       ├── <feature>_event.dart              # abstract base event
        │       ├── get_all_<entities>_event.dart
        │       └── get_<entity>_by_id_event.dart
        └── state/
            └── <feature>/
                ├── <feature>_state.dart             # abstract base state
                ├── initial_<feature>_state.dart
                ├── <feature>_loading_state.dart
                ├── <feature>_success_state.dart
                ├── <feature>_get_by_id_state_success.dart
                └── <feature>_error_state.dart
```

---

## File Placement Reference

| File Type | Required Location |
|---|---|
| Domain entity | `features/<f>/domain/entities/<entity>.dart` |
| Data model | `features/<f>/data/models/<entity>_model.dart` |
| DataSource interface | `features/<f>/data/data_sources/remote_data_source/<f>_data_source.dart` |
| DataSource implementation | `features/<f>/data/data_sources/remote_data_source/<f>_data_source_impl.dart` |
| Repository interface | `features/<f>/domain/repositories/<entity>_repository.dart` |
| Repository implementation | `features/<f>/data/repositories/<entity>_repository_impl.dart` |
| Use case (no params) | `features/<f>/domain/use_cases/get_all_<entities>.dart` |
| Use case (with params) | `features/<f>/domain/use_cases/get_<entity>_by_id.dart` |
| BLoC | `features/<f>/presentation/bloc/<f>_bloc.dart` |
| Base event | `features/<f>/presentation/bloc/event/<f>/<f>_event.dart` |
| Concrete event | `features/<f>/presentation/bloc/event/<f>/<operation>_event.dart` |
| Base state | `features/<f>/presentation/bloc/state/<f>/<f>_state.dart` |
| Concrete state | `features/<f>/presentation/bloc/state/<f>/<state_name>_state.dart` |
| API constants | `core/constants/api_constants.dart` |
| Failure class | `core/failures/<failure_name>.dart` |
| UseCase base abstraction | `core/use_cases/use_case.dart` |
| DI wiring | `lib/injection_container.dart` |
| App entry point | `lib/main.dart` |

---

## `test/` — Test File Structure

Mirror the `lib/` path exactly, appending `_test` to the filename:

```
test/
└── features/
    └── <feature>/
        ├── domain/
        │   └── use_cases/
        │       ├── get_all_<entities>_test.dart
        │       └── get_<entity>_by_id_test.dart
        └── presentation/
            └── bloc/
                └── <feature>_bloc_test.dart
```

---

## Forbidden Placement Patterns

| Violation | Correct Action |
|---|---|
| Entity in `data/models/` | Move to `domain/entities/` |
| Repository implementation in `domain/repositories/` | Move to `data/repositories/` |
| HTTP call in a use case | Move HTTP logic to `data/data_sources/` |
| Shared logic in a feature folder | Move to `core/` |
| BLoC in `domain/` | Move to `presentation/bloc/` |
| Feature A importing from Feature B | Extract shared code to `core/` |
| Multiple features in the same folder | Separate into distinct feature folders |
