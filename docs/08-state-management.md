# 08 — State Management

## Purpose of This Document

Complete specification of the BLoC pattern as implemented in this project: why it is used, how events and states are structured, how the BLoC processes events, and how widgets interact with it.

---

## Why BLoC

BLoC enforces a strict unidirectional data flow:
- Widgets dispatch **Events** (user intent)
- BLoC processes events, calls use cases, and emits **States** (UI conditions)
- Widgets react to states by rebuilding or triggering side effects

This separation means business logic never lives in widgets, and UI code never calls network functions.

---

## BLoC Structure per Feature

Each feature has exactly one BLoC. It owns all events and states for that feature.

```
<feature>_bloc.dart
event/<feature>/
  <feature>_event.dart           ← base event class
  <operation>_event.dart         ← one file per concrete event
state/<feature>/
  <feature>_state.dart           ← base state class
  initial_<feature>_state.dart
  <feature>_loading_state.dart
  <feature>_success_state.dart
  <feature>_get_by_id_state_success.dart
  <feature>_error_state.dart
```

---

## Events

### Why Events Are Classes

Using distinct classes (not enums or strings) allows each event to carry typed parameters. The BLoC registers a separate handler per event type.

### Base Event

Every feature defines one base event class. It is extended by all concrete events.

```dart
class <Feature>Event extends Equatable {
  const <Feature>Event();

  @override
  List<Object?> get props => [];
}
```

### Concrete Events

| Event Purpose | Parameters | Props Override |
|---|---|---|
| Trigger a list fetch | none | not required |
| Trigger a single-item fetch | `String _id` (private + getter) | required |

**Parameterless event**: empty body extending base event.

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

**Rules**:
- All event parameters must be private with public getters
- Override `props` when the event carries parameters
- Parameters determine whether the BLoC considers two events equal — include all fields in `props`

---

## States

### Why Distinct State Classes

Distinct classes make every possible UI condition explicit. `BlocBuilder` can check `state is LoadingState` instead of comparing flags. Adding a new state does not affect existing state handling.

### Standard State Set

Every feature implements exactly these states:

| State | Data | Purpose |
|---|---|---|
| `<Feature>State` (base) | none | Abstract base — used only in type signatures |
| `Initial<Feature>State` | none | BLoC created, no event dispatched |
| `<Feature>LoadingState` | none | Async operation in progress |
| `<Feature>SuccessState` | `List<Entity>` | GetAll operation succeeded |
| `<Feature>GetByIdStateSuccess` | `Entity` | GetById operation succeeded |
| `<Feature>ErrorState` | `String _message` | Any operation failed |

### State Patterns

**Empty state** (no data):
```dart
class <Feature>LoadingState extends <Feature>State {}
```

**Data-carrying state** (public field):
```dart
class <Feature>SuccessState extends <Feature>State {
  final List<Entity> items;

  const <Feature>SuccessState({required this.items});

  @override
  List<Object> get props => [items];
}
```

**Error state** (private field + getter):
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

## BLoC Internals

### Constructor

- Accepts use cases via named required parameters
- Stores use cases in private final fields
- Sets initial state to `Initial<Feature>State()`
- Registers all event handlers using `on<EventType>(handler)`

### Handler Pattern

Every event handler follows this exact sequence:

```
1. emit(LoadingState)
2. await useCase(params)
3. delegate to _emitResult(either, emit)
```

```dart
Future<void> _get<Entity>ByIdHandler(
  Get<Entity>ByIdEvent event,
  Emitter<<Feature>State> emit,
) async {
  emit(<Feature>LoadingState());
  final either = await _get<Entity>ById(Params(id: event.id));
  _emitGet<Entity>ByIdResult(either, emit);
}
```

### Emit Helper Pattern

Fold logic lives in private helpers, not in the handler itself:

```dart
void _emitGet<Entity>ByIdResult(
  Either<Failure, Entity> either,
  Emitter<<Feature>State> emit,
) async {
  await either.fold(
    (failure) async => emit(<Feature>ErrorState(message: _mapFailureToMessage(failure))),
    (entity) async => emit(<Feature>GetByIdStateSuccess(item: entity)),
  );
}
```

### Failure Mapping

```dart
String _mapFailureToMessage(Failure failure) {
  switch (failure.runtimeType) {
    case ServerFailure _: return 'Server Failure';
    default: return 'Unexpected error';
  }
}
```

When new `Failure` subclasses are added to `core/failures/`, add a corresponding `case` here.

---

## State Transition Diagram

```
Initial<Feature>State
        │
        │  any Event dispatched
        ▼
<Feature>LoadingState
        │
   ┌────┴────┐
   │         │
success    failure
   │         │
   ▼         ▼
SuccessState              ErrorState
GetByIdStateSuccess
```

Every event, regardless of previous state, transitions to `LoadingState` first.

---

## Widget Integration

### Providing the BLoC

Resolve BLoC from the service locator — never instantiate manually:

```dart
BlocProvider(
  create: (_) => serviceLocator<<Feature>Bloc>(),
  child: <Feature>Page(),
)
```

### Reacting to State (BlocBuilder)

Use `BlocBuilder` when the widget must rebuild in response to state:

```dart
BlocBuilder<<Feature>Bloc, <Feature>State>(
  builder: (context, state) {
    if (state is <Feature>LoadingState) return const CircularProgressIndicator();
    if (state is <Feature>SuccessState) return ItemList(items: state.items);
    if (state is <Feature>ErrorState) return ErrorText(message: state.message);
    return const SizedBox.shrink(); // Initial state
  },
)
```

### Reacting to State (BlocListener)

Use `BlocListener` for side effects (navigation, snackbars) that must not cause a rebuild:

```dart
BlocListener<<Feature>Bloc, <Feature>State>(
  listener: (context, state) {
    if (state is <Feature>ErrorState) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message)),
      );
    }
  },
  child: ...,
)
```

### Dispatching Events

```dart
context.read<<Feature>Bloc>().add(GetAll<Entities>Event());
context.read<<Feature>Bloc>().add(Get<Entity>ByIdEvent(id: 'some-id'));
```

---

## Naming Reference

| Element | Pattern |
|---|---|
| Base event | `<Feature>Event` |
| Concrete event | `<Operation><Entity>Event` |
| Base state | `<Feature>State` |
| Initial state | `Initial<Feature>State` |
| Loading state | `<Feature>LoadingState` |
| Success state (list) | `<Feature>SuccessState` |
| Success state (single) | `<Feature>GetByIdStateSuccess` |
| Error state | `<Feature>ErrorState` |
| BLoC class | `<Feature>Bloc` |
| Private handler | `_<operation>Handler` |
| Private emit helper | `_emit<Operation>Result` |
| Failure mapper | `_mapFailureToMessage` |
