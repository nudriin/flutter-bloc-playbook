# AI Development Playbook — peta-digital-kalteng-mobile

This documentation is the engineering standard for AI-assisted development on this project.
Every AI agent must consult relevant documents before writing or modifying code.

---

## What This Playbook Is

A reusable engineering standard that teaches **how every feature must be implemented**, not how one specific feature was implemented. Patterns use generic placeholders (`<Feature>`, `<Entity>`, `<Repository>`) so they apply to any domain object.

---

## Quick Start for AI Agents

1. **Always read `05-ai-agent-rules.md` first** — decision trees for every common scenario
2. **Identify the layer** you are working in — read `02-architecture.md` for layer rules
3. **Apply naming and coding rules** from `03-development-rules.md`
4. **Run the applicable checklist** from `06-checklists.md` before declaring done

---

## Document Index

| Document | Purpose | Read When |
|---|---|---|
| [01-project-overview.md](01-project-overview.md) | Project purpose, tech stack, scope | First contact with the project |
| [02-architecture.md](02-architecture.md) | Layer responsibilities, data flow, state flow | Touching any layer boundary |
| [03-development-rules.md](03-development-rules.md) | Naming rules, coding standards per layer | Creating or modifying any file |
| [04-feature-template.md](04-feature-template.md) | Step-by-step new feature workflow | Implementing any new feature |
| [05-ai-agent-rules.md](05-ai-agent-rules.md) | Decision trees for all scenarios | Before starting any task |
| [06-checklists.md](06-checklists.md) | Pre-completion checklists | Before marking any task done |
| [07-folder-structure.md](07-folder-structure.md) | Exact file placement specification | Creating new files or folders |
| [08-state-management.md](08-state-management.md) | BLoC events, states, widget integration | Any BLoC or UI work |
| [09-networking.md](09-networking.md) | HTTP, URL patterns, JSON conventions | Any data source work |
| [11-dependency-injection.md](11-dependency-injection.md) | GetIt registration patterns and rules | Adding any new class |
| [12-testing.md](12-testing.md) | Use case and BLoC test patterns | Writing tests |

---

## Architecture at a Glance

```
Widget
  └─ dispatches Event
       └─ BLoC
            └─ calls UseCase(Params)
                 └─ Repository [interface — domain]
                      └─ RepositoryImpl [data]
                           └─ DataSource [interface — data]
                                └─ DataSourceImpl
                                     └─ http.Client → REST API

Dependency direction:  Presentation → Domain ← Data
DI wiring:             lib/injection_container.dart
```

---

## Known Issues (Fix on First Touch)

| # | Issue | Location |
|---|---|---|
| 1 | `http.Client` not registered in GetIt | `injection_container.dart` |
| 2 | `initServiceLocator()` not called in `main.dart` | `main.dart` |
| 3 | ID parameter ignored in `getComplaintById` | `complaint_data_source_impl.dart` |
| 4 | `Exception()` thrown instead of `ServerFailure()` | `complaint_data_source_impl.dart` |
| 5 | Response wrapper class declared but unused | `complaint_data_source_impl.dart` |

Details and fixes: `05-ai-agent-rules.md` → Known Project Issues

---

## Pattern Placeholders

Throughout this playbook, these placeholders represent real names you fill in:

| Placeholder | Meaning | Example |
|---|---|---|
| `<Feature>` | PascalCase feature name | `Report`, `Road` |
| `<feature>` | snake_case feature name | `report`, `road` |
| `<Entity>` | PascalCase domain object | `Report`, `Location` |
| `<entity>` | snake_case domain object | `report`, `location` |
| `<Entities>` | Plural PascalCase | `Reports`, `Locations` |
| `<entities>` | Plural snake_case | `reports`, `locations` |
