# 12 — Testing

## Purpose of This Document

Testing strategy, file structure, and implementation patterns. Defines what must be tested, at which layer, using which tools.

---

## Why Testing at These Layers

**Use cases** are tested because they are the entry point for business logic. A use case test verifies that the correct repository method is called and that the result flows back correctly.

**BLoC** is tested because it is the source of UI state. A BLoC test verifies that the correct state sequence is emitted in response to each event.

The data layer (repositories, data sources) is not unit-tested directly in this project. DataSourceImpl requires HTTP mocking; RepositoryImpl behavior is covered implicitly by use case and BLoC tests.

---

## Testing Libraries

| Library | Purpose |
|---|---|
| `flutter_test` (SDK) | Test runner and assertions |
| `mocktail ^1.0.4` | Mock generation without code generation |

---

## Test File Structure

Mirror `lib/` exactly under `test/`. Append `_test` to filenames.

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

## Mocking with Mocktail

Create mock classes by extending `Mock` and implementing the target interface. One mock per injected dependency.

```dart
class Mock<Entity>Repository extends Mock implements <Entity>Repository {}
class MockGetAll<Entities> extends Mock implements GetAll<Entities> {}
class MockGet<Entity>ById extends Mock implements Get<Entity>ById {}
```

**Registering fallback values**

When using `any()` matchers with custom `Equatable` types, register a fallback value in `setUpAll`:

```dart
setUpAll(() {
  registerFallbackValue(NoParams());
  registerFallbackValue(const Params(id: ''));
});
```

---

## Use Case Test Pattern

**Purpose**: Verify that the use case calls the correct repository method and returns the result unchanged.

**Setup**:
```dart
late GetAll<Entities> useCase;
late Mock<Entity>Repository mockRepository;

setUp(() {
  mockRepository = Mock<Entity>Repository();
  useCase = GetAll<Entities>(mockRepository);
});
```

**Success test**:
```dart
test('calls getAll on repository and returns result', () async {
  final expected = [Entity(id: '1', ...)];

  when(() => mockRepository.getAll())
      .thenAnswer((_) async => Right(expected));

  final result = await useCase(NoParams());

  expect(result, Right(expected));
  verify(() => mockRepository.getAll()).called(1);
  verifyNoMoreInteractions(mockRepository);
});
```

**Failure test**:
```dart
test('returns Left(ServerFailure) when repository fails', () async {
  when(() => mockRepository.getAll())
      .thenAnswer((_) async => Left(ServerFailure()));

  final result = await useCase(NoParams());

  expect(result, Left(ServerFailure()));
});
```

---

## BLoC Test Pattern

**Purpose**: Verify the exact sequence of states emitted for each event, under both success and failure conditions.

**Setup**:
```dart
late <Feature>Bloc bloc;
late MockGetAll<Entities> mockGetAll;
late MockGet<Entity>ById mockGetById;

setUp(() {
  mockGetAll = MockGetAll<Entities>();
  mockGetById = MockGet<Entity>ById();
  bloc = <Feature>Bloc(getAll: mockGetAll, getById: mockGetById);
});

tearDown(() => bloc.close());
```

**Success test (list)**:
```dart
blocTest<<Feature>Bloc, <Feature>State>(
  'emits [Loading, Success] when GetAll event succeeds',
  build: () {
    when(() => mockGetAll(NoParams()))
        .thenAnswer((_) async => Right(tItems));
    return bloc;
  },
  act: (b) => b.add(GetAll<Entities>Event()),
  expect: () => [
    <Feature>LoadingState(),
    <Feature>SuccessState(items: tItems),
  ],
);
```

**Failure test**:
```dart
blocTest<<Feature>Bloc, <Feature>State>(
  'emits [Loading, Error] when GetAll event fails',
  build: () {
    when(() => mockGetAll(NoParams()))
        .thenAnswer((_) async => Left(ServerFailure()));
    return bloc;
  },
  act: (b) => b.add(GetAll<Entities>Event()),
  expect: () => [
    <Feature>LoadingState(),
    const <Feature>ErrorState(message: 'Server Failure'),
  ],
);
```

**GetById success test**:
```dart
blocTest<<Feature>Bloc, <Feature>State>(
  'emits [Loading, GetByIdSuccess] when GetById event succeeds',
  build: () {
    when(() => mockGetById(const Params(id: '1')))
        .thenAnswer((_) async => Right(tItem));
    return bloc;
  },
  act: (b) => b.add(Get<Entity>ByIdEvent(id: '1')),
  expect: () => [
    <Feature>LoadingState(),
    <Feature>GetByIdStateSuccess(item: tItem),
  ],
);
```

---

## Test Naming Convention

Use descriptive names that state the condition and expected outcome:

```
'emits [Loading, SuccessState] when <Event> is added and <condition>'
'emits [Loading, ErrorState] when <Event> is added and <condition>'
'calls <method> on repository and returns result'
'returns Left(Failure) when repository returns failure'
```

---

## Coverage Requirements

| Component | Required Coverage |
|---|---|
| Use case — success path | Mandatory |
| Use case — failure path | Mandatory |
| BLoC — Loading state emitted first | Mandatory |
| BLoC — SuccessState on success | Mandatory |
| BLoC — ErrorState on failure | Mandatory |
| BLoC — all event handlers | Mandatory |

---

## Running Tests

```bash
# Run all tests
flutter test

# Run tests with coverage
flutter test --coverage

# Run a single test file
flutter test test/features/<feature>/domain/use_cases/get_all_<entities>_test.dart
```
