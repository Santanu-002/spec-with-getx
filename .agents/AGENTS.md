# Workspace-Scoped Project Rules

All agent invocations and operations must strictly follow these rules:

## 1. Clean Architecture Flow
- Ensure strict division of concerns: Presentation (Stateless screens, Blocs/Cubits), Domain (UseCases, Repositories Contracts, Entities), and Data (Repository Implementations, DataSources, Services).
- No direct connections from Presentation/Domain to Services or DataSources. The flow must be: UseCase -> Repository Interface -> Repository Implementation -> DataSource/Service.

## 2. No Hardcoded Colors or Text Sizes
- Never use hex values `Color(0xFF...)` or `Colors.<color>` directly. Use `context.colorScheme.<token>` or custom scheme extensions.
- Never write arbitrary font sizes inline. Access `context.textTheme` scales.

## 3. UI Component Separation
- Do not write private build functions (e.g. `Widget _buildItem()`) or private StatelessWidget classes in the same screen file. Extract them to separate files under `presentation/widgets/`.

## 4. Functional Exception Handling
- Return `Either<Failure, SuccessType>` from repositories and usecases. Repositories catch low-level errors and map them to `Failure` subclasses.
- Use `Unit` from `fpdart` package (with `unit` value) instead of returning `void` or `null` for successful empty operations.

## 5. Model implements Entity
- Data models (using Freezed/JSON annotation) must implement their corresponding Domain Entity class directly to allow implicit casting.

## 6. Code Generation & Build Runner
- Always use the modern `dart run build_runner build` (or `watch`) command for running build_runner. Do not use deprecated `flutter pub run` or `flutter run` syntax for code generation.

## 7. Verification, Formatting, & Testing
- When done writing code, always format the code using `dart format .` if needed, and verify compilation and quality using `flutter analyze`.
- Ensure all tests pass by running `flutter test`.
