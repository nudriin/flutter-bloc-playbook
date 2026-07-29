# 01 — Project Overview

## Purpose of This Document

Establish the foundational context for every AI agent working on this project. An agent reading only this document must understand what the project is, what technologies it uses, and what architectural philosophy governs it.

---

## Project Identity

| Key | Value |
|---|---|
| Package name | `mobile_peta_digital` |
| Platform | Flutter (primary targets: Android, iOS) |
| Domain | Government public service — digital map platform |
| Flutter SDK | ^3.10.4 |
| Dart SDK | ^3.10.4 |

---

## Business Domain

A citizen-facing mobile application that presents geographic and service data from a government REST API. Citizens can view, submit, and track public reports tied to geographic coordinates. The backend is a remote REST API; the mobile app is a pure consumer.

---

## Architectural Philosophy

**Why Clean Architecture?**
The project separates business logic from infrastructure. This means the domain (what the application does) is never coupled to Flutter, HTTP, or any external framework. Future AI agents can change the networking layer, swap local storage, or update the UI without touching business rules.

**Why BLoC?**
State management must be deterministic and testable. BLoC enforces a unidirectional data flow: Events in, States out. Widgets never mutate state directly.

**Why Dependency Injection (GetIt)?**
Every dependency is declared explicitly and resolved through a single registry. This makes dependencies visible, swappable, and testable without any class constructing its own dependencies.

**Why Dartz (`Either`)?**
Failures are values, not exceptions. Every operation that can fail returns `Either<Failure, SuccessType>`. This forces every caller to handle both outcomes explicitly.

---

## Technology Stack

| Concern | Technology | Version |
|---|---|---|
| UI framework | Flutter | ^3.10.4 |
| State management | flutter_bloc | ^9.1.1 |
| Dependency injection | get_it | ^9.2.0 |
| Functional error handling | dartz | ^0.10.1 |
| Value equality | equatable | ^2.0.8 |
| HTTP client | http | ^1.6.0 |
| Local storage | shared_preferences | ^2.5.4 |
| Mocking (tests) | mocktail | ^1.0.4 |

---

## System Overview

```
User
  │
  ▼
Flutter Widget
  │  dispatches Event
  ▼
BLoC
  │  calls UseCase
  ▼
UseCase
  │  calls Repository interface (domain)
  ▼
Repository Implementation (data)
  │  calls DataSource interface (data)
  ▼
DataSource Implementation
  │  HTTP request
  ▼
Remote REST API
```

Data flows back as `Either<Failure, DomainEntity>` at every layer boundary.

---

## Feature Organization

The project is organized by **feature**. Each feature is a self-contained vertical slice of the application, spanning all three layers (domain, data, presentation). Features do not import from each other.

Shared infrastructure lives in `core/`.

See `07-folder-structure.md` for the exact directory layout.

---

## Current Scope

| Area | Status |
|---|---|
| Remote data fetching | Implemented |
| Functional error handling | Implemented (partially broken — see `09-networking.md`) |
| BLoC state management | Implemented |
| Dependency injection wiring | Implemented (incomplete — see `11-dependency-injection.md`) |
| UI pages and widgets | Not yet implemented |
| Routing and navigation | Not yet implemented |
| Local caching | Dependency present (`shared_preferences`), not implemented |
| Authentication | Not implemented |

---

## Related Documents

| Topic | Document |
|---|---|
| Architecture layers and data flow | `02-architecture.md` |
| Coding standards and naming rules | `03-development-rules.md` |
| How to implement a new feature | `04-feature-template.md` |
| AI agent decision rules | `05-ai-agent-rules.md` |
| Pre-completion checklists | `06-checklists.md` |
| Folder structure specification | `07-folder-structure.md` |
| BLoC pattern details | `08-state-management.md` |
| Networking and API conventions | `09-networking.md` |
| Dependency injection specification | `11-dependency-injection.md` |
| Testing strategy and patterns | `12-testing.md` |
