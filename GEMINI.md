# Flutter Project Guidelines & Architecture (GetX Edition)

## 🧠 Core Engineering Principles
All code written for the Flutter project must adhere to the following foundational rules:
- **DRY (Don't Repeat Yourself)**: Eliminate duplicated logic by extracting shared utilities and modules.
- **Separation of Concerns**: Each module should handle one distinct responsibility.
- **Single Responsibility Principle (SRP)**: Every class, module, function, or file should have exactly one reason to change.
- **Clear Abstractions & Contracts**: Expose intent through small, stable interfaces and hide implementation details.
- **Low Coupling, High Cohesion**: Keep modules self-contained and minimize cross-dependencies.
- **Scalability & Statelessness**: Design components to scale horizontally and prefer stateless services when possible.
- **Observability & Testability**: Build in logging, metrics, tracing, and ensure components can be unit/integration tested.
- **KISS (Keep It Simple, Stupid)**: Keep solutions as simple as possible.
- **YAGNI (You Aren't Gonna Need It)**: Avoid speculative complexity or over-engineering.

---

## 📱 Client (Flutter)

### 1. Packages & Dependencies
We use a modern and robust set of packages:
- **State Management, Dependency Injection & Routing**: `get` (GetX)
- **Networking**: `dio`
- **Functional Programming**: `fpdart`
- **Code Generation**: `freezed`, `json_serializable`, `build_runner`
- **Storage**: `shared_preferences`, `flutter_secure_storage`
- **UI & Styling**: `google_fonts`, `pinput`, `extended_image`, `animations`, `shimmer`
- **Utilities**: `connectivity_plus`, `device_info_plus`, `geolocator`, `package_info_plus`, `intl`, `equatable`, `uuid`

### 2. Dependency Injection Standards (GetX Bindings)
To maintain decoupling and testability:
- **No Direct Creation**: Do NOT instantiate repositories, use cases, controllers, or services inline. Always register them using GetX dependency injection (`Bindings` and `Get.lazyPut`/`Get.put`) and retrieve them via the dependency manager (e.g. `Get.find<MyUseCase>()` or constructor parameters).
- **Registration Scopes**:
  - Implement a global bindings class (e.g., `InitialBinding`) registered at app startup to register stateless, long-running services: network clients, global database, storage services.
  - Use feature-specific bindings implementing `Bindings` (e.g., `AuthBinding`) for feature-specific repositories, use cases, and controllers. This guarantees they are loaded only when the route is visited and disposed of when leaving the route.
  - Use `Get.lazyPut` to instantiate dependencies lazily on demand.
- **Modern Constructor Injection**: Use Dart 2.17+ constructor support for direct private field initialization. Pass dependencies directly through parameter lists when binding them in your Dependency Injection classes:
  ```dart
  class TransactionRepositoryImpl implements ITransactionRepository {
    final ITransactionDataSource _dataSource;

    // Use modern syntax to bind private fields directly
    TransactionRepositoryImpl(this._dataSource);
  }
  ```
  And in the Binding:
  ```dart
  Get.lazyPut<ITransactionRepository>(() => TransactionRepositoryImpl(Get.find<ITransactionDataSource>()));
  ```

### 3. Folder Structure
The project follows a Clean Architecture structure adapted for GetX:
- `lib/app`: App-wide configurations, initializers, route configs, and global bindings.
  - `lib/app/di`: Global bindings classes (e.g., `initial_binding.dart`).
  - `lib/app/routes`: GetX pages list and route definitions (`app_pages.dart`, `app_routes.dart`).
- `lib/core`: Shared logic, constants, network layer, global services, theme tokens, and common widgets.
  - `lib/core/common`: Shared entities, models, and global UI components.
  - `lib/core/constants`: `AppStrings`, `AppIcons`, `AppUIConstants`.
  - `lib/core/network`: API endpoints, Dio client, and global interceptors.
- `lib/features`: Feature-based modules (e.g., auth, dashboard, transactions).
  - `data/`: Data Sources, Models, Repositories implementations.
  - `domain/`: Entities, Use Cases, Repository interfaces.
  - `presentation/`: Controllers, Screens, and Widgets.
    - `controllers/`: GetxController classes (State Management and Presentation Logic).
    - `screens/`: Screen files containing layouts.
    - `widgets/`: Feature-specific sub-widgets.

**Rule: Categorization & Subfolders**: Use subfolders within models, entities, widgets, or other folders to categorize files by sub-feature or domain logic when the structure grows (e.g., separating request and response models).

### 4. Routing Standards (GetX Routing)
- **Static Name-Based Routing**: Routing configuration must use static classes with static constants representing routes. Use nested route syntax to represent structural paths (e.g. `AppRoutes.auth.login` format).
- **Bindings Association**: Always bind page controllers and feature dependencies to their corresponding `GetPage` definitions in `app_pages.dart` using the `binding` parameter.
- **Favoured Navigation in Presentation Block**: Navigate using GetX's routing API, e.g. `Get.toNamed(AppRoutes.auth.login)`, `Get.offNamed(...)`, or `Get.offAllNamed(...)`. Avoid hardcoded UI jumps inside widgets; trigger navigation or state transitions from controllers, or parameterize screen navigation.

### 5. State Management & Logic vs UI Separation
- **Logics**: All state management, routing navigation triggers, and API calls must reside inside a class extending `GetxController` in the presentation layer.
- **Screens as Passive Views**: Screen files must be "slaves" to the state and build layouts reactively using GetX reactive observers (e.g. `Obx` or `GetX` builder). They must extend `StatelessWidget`.
- **No Private Build Helper Methods**: Strict Rule: Do NOT define private build helper methods inside screen or widget classes (e.g., `Widget _buildHeader()` or `Widget _buildListItem()`). These bypass Flutter's build optimization lifecycle and cause unnecessary rebuilds. 
- **No Private Sub-Widgets in Same File**: Expose sub-widgets in separate, standalone files under `features/<feature_name>/presentation/widgets/`. Do not bundle private `StatelessWidget` classes inside the screen file. (An exception is permissible *only* for private sub-widgets supporting a `StatefulWidget` class when they are tightly coupled to that specific state object's lifecycle).
- **Reactive State Design**: Represent state changes cleanly using reactive types (e.g., `RxStatus` or custom state model wrapping standard fields with `.obs`). Avoid mixing untracked raw variables with UI updates.

### 6. Base UseCases, Failure Mapping, & Architecture flow
- **BaseUseCase Contract**: Every business use case must implement `BaseUseCase<SuccessType, Params>` and override `Future<Either<Failure, SuccessType>> call(Params params)`.
- **Use Unit for Empty Returns**: For operations returning no payload on success (like deletion, sign out, updates), you **MUST** return `Either<Failure, Unit>` from the UseCase and Repository layers, using `unit` from `fpdart`. Do NOT return `void` or `null`.
- **Strict Architectural Dependency Flow**: Controllers and UseCases are prohibited from contacting Services or DataSources directly. Service layers rely on the data layer. The strict dependency path must always be:
  $$\text{UseCase} \longrightarrow \text{Repository Contract} \longrightarrow \text{Repository Implementation} \longrightarrow \text{DataSource / Service}$$
- **Exception Boundary**: Repositories must act as the exception boundary. They must catch all datasource exceptions, map them to appropriate `Failure` subclasses (e.g., `ServerFailure`, `NetworkFailure`), and return them as `Left` values.

### 7. Strict Theming & Color Token Rules
- **No Hardcoded Hex Colors**: NEVER use hardcoded hexadecimal colors (e.g. `Color(0xFF...)` or `Colors.red`) directly in pages or widget files. 
- **Themed Color Access**: Access colors strictly through the `context.colorScheme` theme properties or color extensions defined in `color_scheme_extension.dart`.
- **Dynamic Theming**: Always build themes using `ColorScheme.fromSeed(...)` and `.copyWith(...)` overrides to allow clean Light/Dark mode transitions.

### 8. Typography & Font Rules
- **Typography Scale**: Use standard typography scales from `context.textTheme` (e.g. `titleMedium`, `bodySmall`, `labelLarge`).
- **No Arbitrary Sizing**: Do NOT hardcode arbitrary font sizes or weights inline in the UI. Always inherit the text style from the theme and mutate it using `.copyWith(...)` for custom weights or overlays if needed.

### 9. UI Tokens & Spacing Rules
- **Spacing Constants**: Maintain consistent padding, margins, and borders. Use standard layout tokens or defined theme constants instead of hardcoded magic numbers.
- **No Hardcoded Paddings**: NEVER hardcode arbitrary `EdgeInsets.all(...)` or `SizedBox(height: ...)` with magic numbers. Use standard layout tokens.

### 10. Code Generation & Model-Entity Mapping
- **Build Runner**: Always running in watch mode. Models should use `@freezed` and `@JsonSerializable` for code generation.
- **Implicit Mapping via Inheritance**: Models must implement their corresponding Domain Entity class. This allows implicit casting of models to entities at compile-time without manual mapper functions.
- **Entities**: Domain entities should be simple Dart classes with final fields extending `Equatable`. They must not use `@freezed`.

### 11. Import Rules
- **Package Imports**: ALWAYS use package-based imports (e.g., `import 'package:my_app/core/...'`) instead of relative imports (e.g., `import '../../core/...'`). This ensures consistency and prevents issues with nested folder structures.
