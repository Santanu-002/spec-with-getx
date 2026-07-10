---
name: flutter-testing
description: Run unit tests, static code analysis, code formatting, and code generation for Flutter and Dart projects.
---

# Flutter Testing, Formatting, and Code Generation Skill

Use this skill when you need to run tests, format code, analyze codebase health, or execute code generation in a Flutter/Dart project.

## Core Procedures

### 1. Code Formatting
Always ensure all edited files are formatted according to the standard Dart style guidelines:
- Run the formatting command on the workspace:
  ```bash
  dart format .
  ```
- If you only want to check formatting without overwriting files:
  ```bash
  dart format --output=none --set-exit-if-changed .
  ```

### 2. Static Analysis & Lint Checks
Ensure there are no compilation errors, unused imports, or code health warnings:
- Run static analyzer:
  ```bash
  flutter analyze
  ```
- Ensure all issues reported by the analyzer are resolved.

### 3. Running Automated Tests
Validate that changes do not break existing functionality or introduce regressions:
- Run all unit and widget tests:
  ```bash
  flutter test
  ```
- To run a specific test file:
  ```bash
  flutter test path/to/test_file.dart
  ```

### 4. Code Generation
When data models or other generated assets (e.g., Freezed, JSON Serializers) need to be updated:
- Run build_runner code generation (using the modern `dart run` command):
  ```bash
  dart run build_runner build --delete-conflicting-outputs
  ```
- To run build_runner in watch mode during development:
  ```bash
  dart run build_runner watch --delete-conflicting-outputs
  ```

### 5. Mocking & Test Writing Standards
When writing unit/widget tests that require mocking dependencies (e.g., Repositories, DataSources, or Services):
- Use the **`mocktail`** package for null-safe, clean mock creation without code generation.
- **Example Mocking Pattern**:
  ```dart
  import 'package:mocktail/mocktail.dart';
  import 'package:flutter_test/flutter_test.dart';

  // Create your mock class by extending Mock and implementing the target class
  class MockAuthRepository extends Mock implements IAuthRepository {}

  void main() {
    late MockAuthRepository mockAuthRepository;
    late LoginUseCase loginUseCase;

    setUp(() {
      mockAuthRepository = MockAuthRepository();
      loginUseCase = LoginUseCase(mockAuthRepository);
    });

    test('should return success payload', () async {
      // Stub the method call using mocktail's 'when' syntax
      when(() => mockAuthRepository.login(any()))
          .thenAnswer((_) async => const Right(mockUser));

      final result = await loginUseCase(mockParams);

      expect(result, const Right(mockUser));
      verify(() => mockAuthRepository.login(mockParams)).called(1);
    });
  }
  ```

### 6. Bloc & Cubit Testing (`bloc_test`)
For testing BLoC and Cubit states and flows:
- Use the **`bloc_test`** package.
- **Example Bloc Test Pattern**:
  ```dart
  import 'package:bloc_test/bloc_test.dart';
  import 'package:mocktail/mocktail.dart';
  import 'package:flutter_test/flutter_test.dart';

  class MockLoginUseCase extends Mock implements LoginUseCase {}

  void main() {
    late MockLoginUseCase mockLoginUseCase;
    late AuthBloc authBloc;

    setUp(() {
      mockLoginUseCase = MockLoginUseCase();
      authBloc = AuthBloc(mockLoginUseCase);
    });

    tearDown(() {
      authBloc.close();
    });

    blocTest<AuthBloc, AuthState>(
      'emits [AuthLoading, AuthSuccess] when LoginRequested is added successfully',
      build: () {
        when(() => mockLoginUseCase(any()))
            .thenAnswer((_) async => const Right(mockUser));
        return authBloc;
      },
      act: (bloc) => bloc.add(const LoginRequested(email: 'test@example.com', password: 'password')),
      expect: () => [
        const AuthState.loading(),
        const AuthState.success(mockUser),
      ],
      verify: (_) {
        verify(() => mockLoginUseCase(any())).called(1);
      },
    );
  }
  ```

### 7. Widget Testing (UI Testing)
For testing individual widgets in isolation (verifying structure, layouts, and interaction flows):
- Use `testWidgets` with `WidgetTester`.
- **Example Widget Test Pattern**:
  ```dart
  import 'package:flutter/material.dart';
  import 'package:flutter_test/flutter_test.dart';

  void main() {
    testWidgets('should render title and trigger callback on tap', (WidgetTester tester) async {
      bool buttonTapped = false;

      // 1. Pump the widget under test
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: CustomButton(
              title: 'Click Me',
              onTap: () => buttonTapped = true,
            ),
          ),
        ),
      );

      // 2. Find widgets in the tree
      final titleFinder = find.text('Click Me');
      final buttonFinder = find.byType(CustomButton);

      expect(titleFinder, findsOneWidget);
      expect(buttonFinder, findsOneWidget);

      // 3. Trigger user interactions
      await tester.tap(buttonFinder);
      await tester.pump(); // Rebuild widget tree after interaction

      expect(buttonTapped, isTrue);
    });
  }
  ```

### 8. Integration Testing (E2E Testing)
For testing complete flows on real devices or emulators/simulators:
- Use the **`integration_test`** package.
- Place tests in an `integration_test/` directory at the root of your project.
- Run integration tests using standard `flutter test integration_test/app_test.dart`.
- **Example Integration Test**:
  ```dart
  import 'package:integration_test/integration_test.dart';
  import 'package:flutter_test/flutter_test.dart';
  import 'package:my_app/main.dart' as app;

  void main() {
    IntegrationTestWidgetsFlutterBinding.ensureInitialized();

    testWidgets('full login and navigation flow', (WidgetTester tester) async {
      app.main();
      await tester.pumpAndSettle();

      await tester.enterText(find.byType(TextField).at(0), 'test@example.com');
      await tester.enterText(find.byType(TextField).at(1), 'password123');
      await tester.tap(find.text('Login'));

      await tester.pumpAndSettle();

      expect(find.text('Welcome to Dashboard'), findsOneWidget);
    });
  }
  ```
