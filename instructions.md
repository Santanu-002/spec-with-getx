# Flutter Project Setup Instructions (GetX Edition)

This document outlines the step-by-step setup guide for the new Flutter project, mirroring the clean architecture, network setup, and core guidelines of this project, but utilizing **GetX** for State Management, Routing, and Dependency Injection.

---

## 1. Setup & Dependencies
Add the following key packages to your `pubspec.yaml` under `dependencies` and `dev_dependencies`:

### Example File: pubspec.yaml
```yaml
dependencies:
  flutter:
    sdk: flutter
  # State Management, DI & Routing
  get: ^4.6.6
  # Networking & Functional Programming
  dio: ^5.4.0
  fpdart: ^0.3.0
  # UI, Theming & Utilities
  google_fonts: ^6.1.0
  equatable: ^2.0.5
  uuid: ^4.3.3
  intl: ^0.19.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  # Code Generation
  build_runner: ^2.4.8
  freezed: ^2.4.7
  json_serializable: ^6.7.1
```

---

## 2. Folder Structure
Organize your codebase according to Clean Architecture:

### Example Layout:
```text
lib/
├── app/
│   ├── config/          # Global configs, app initializers
│   ├── di/              # Global Bindings (initial_binding.dart)
│   └── routes/          # GetX routing configuration (app_pages.dart, app_routes.dart)
├── core/
│   ├── common/          # Shared entities, models, common widgets
│   ├── constants/       # AppStrings, AppIcons, AppUIConstants
│   ├── network/         # Dio client, interceptors, endpoints
│   ├── theme/           # AppTheme, text styles, color scheme extensions
│   └── utils/           # Shared utility helper methods
└── features/            # Feature modules (e.g., auth, dashboard, transactions)
    └── <feature_name>/
        ├── data/
        │   ├── datasources/
        │   ├── models/
        │   └── repositories/
        ├── domain/
        │   ├── entities/
        │   ├── repositories/
        │   └── usecases/
        └── presentation/
            ├── controllers/ # GetxControllers
            ├── screens/
            └── widgets/
```

---

## 3. Dependency Injection (GetX Bindings)
Configure dependencies (Services, DataSources, Repositories, UseCases, Controllers) in Bindings classes.
Use an `InitialBinding` for global services (e.g., Dio, Storage) and feature-specific `Bindings` classes for feature layers, attached to routes.

### Example File: lib/app/di/initial_binding.dart
```dart
import 'package:get/get.dart';
import 'package:dio/dio.dart';

class InitialBinding implements Bindings {
  @override
  void dependencies() {
    // ── Network client ──────────────────────────────────────────────────────────
    Get.lazyPut<Dio>(() => Dio(BaseOptions(
      connectTimeout: const Duration(seconds: 5),
      baseUrl: 'https://api.example.com',
    )), fenix: true);
  }
}
```

### Example File: lib/features/auth/presentation/bindings/auth_binding.dart
```dart
import 'package:get/get.dart';
import 'package:dio/dio.dart';
import 'package:my_app/features/auth/data/datasources/auth_datasource.dart';
import 'package:my_app/features/auth/data/repositories/auth_repository_impl.dart';
import 'package:my_app/features/auth/domain/repositories/auth_repository.dart';
import 'package:my_app/features/auth/domain/usecases/login_usecase.dart';
import 'package:my_app/features/auth/presentation/controllers/auth_controller.dart';

class AuthBinding implements Bindings {
  @override
  void dependencies() {
    // Data Source
    Get.lazyPut<IAuthDataSource>(() => AuthDataSourceImpl(Get.find<Dio>()));

    // Repository implementation mapped to Repository interface contract
    Get.lazyPut<IAuthRepository>(() => AuthRepositoryImpl(Get.find<IAuthDataSource>()));

    // Use Case
    Get.lazyPut<LoginUseCase>(() => LoginUseCase(Get.find<IAuthRepository>()));

    // Controller
    Get.lazyPut(() => AuthController(Get.find<LoginUseCase>()), fenix: true);
  }
}
```

---

## 4. Routing (GetX Routing)
Define route name strings in `app_routes.dart` and map pages and their bindings in `app_pages.dart`.

### Example File: lib/app/routes/app_routes.dart
```dart
abstract class AppRoutes {
  const AppRoutes._();

  static const splash = '/';
  static const dashboard = '/dashboard';
  static const login = '/auth/login';
}
```

### Example File: lib/app/routes/app_pages.dart
```dart
import 'package:get/get.dart';
import 'package:my_app/app/routes/app_routes.dart';
import 'package:my_app/features/auth/presentation/bindings/auth_binding.dart';
import 'package:my_app/features/auth/presentation/screens/login_screen.dart';
import 'package:my_app/features/dashboard/presentation/screens/dashboard_screen.dart';
import 'package:my_app/features/splash/presentation/screens/splash_screen.dart';

class AppPages {
  const AppPages._();

  static const initial = AppRoutes.splash;

  static final List<GetPage> routes = [
    GetPage(
      name: AppRoutes.splash,
      page: () => const SplashScreen(),
    ),
    GetPage(
      name: AppRoutes.login,
      page: () => const LoginScreen(),
      binding: AuthBinding(),
    ),
    GetPage(
      name: AppRoutes.dashboard,
      page: () => const DashboardScreen(),
    ),
  ];
}
```

In your `main.dart`, pass routes configuration to `GetMaterialApp`:
```dart
GetMaterialApp(
  initialRoute: AppPages.initial,
  getPages: AppPages.routes,
  initialBinding: InitialBinding(),
  theme: AppTheme.lightTheme,
  darkTheme: AppTheme.darkTheme,
);
```

---

## 5. State Management (GetX)
State management in GetX is fully reactive. Declared variables are converted to observables using `.obs`. The UI updates automatically when they change using `Obx(() => Widget)`.

- Controllers extend `GetxController`.
- Usecases are called and outcomes are mapped to reactive status (`RxStatus`) or reactive fields.
- Dispose and initialization lifecycles are handled via `onInit()` and `onClose()`.

---

## 6. Theming Standards
Create modern theming using `ColorScheme.fromSeed` and `.copyWith()` for full customizability:

### Example Configuration:
```dart
final Color seedPrimary = const Color(0xFF0F172A);

final ThemeData appTheme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: seedPrimary,
    brightness: Brightness.light,
  ).copyWith(
    primary: seedPrimary,
    onPrimary: Colors.white,
    secondary: const Color(0xFF0284C7),
  ),
);
```

---

## 7. Dart 2.17+ Constructor Support
Dart supports initializing private fields directly within the constructor parameter list. Ensure you use this clean pattern:

### Example Implementation:
```dart
class LoginUseCase {
  final IAuthRepository _authRepository;

  // Modern syntax directly maps parameter to private fields
  LoginUseCase(this._authRepository);

  Future<void> execute() async {
    await _authRepository.login();
  }
}
```

---

## 8. API Request & Response Setup
This project uses a standardized `ApiResponse<T>` wrapper and a `BaseRemoteDataSource` mixin that handles mapping raw Dio calls, logging errors, and converting `DioException` states into friendly messages using `performApiRequest`.

### Example File: lib/core/common/models/api_response/api_response.dart
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'api_response.freezed.dart';
part 'api_response.g.dart';

@Freezed(genericArgumentFactories: true)
sealed class ApiResponse<T> with _$ApiResponse<T> {
  const factory ApiResponse({
    required bool success,
    required String message,
    T? data,
    @JsonKey(includeFromJson: false, includeToJson: false) int? statusCode,
  }) = _ApiResponse<T>;

  factory ApiResponse.error({
    required bool success,
    required String message,
    int? statusCode,
  }) => ApiResponse(success: success, message: message, statusCode: statusCode);

  factory ApiResponse.fromJson(
    Map<String, dynamic> json,
    T Function(Object? json) fromJsonT,
  ) => _$ApiResponseFromJson(json, fromJsonT);
}
```

### Example File: lib/core/common/mixins/base_remote_data_source_mixin.dart
```dart
import 'package:dio/dio.dart';
import 'package:flutter/foundation.dart';
import 'package:my_app/core/common/models/api_response/api_response.dart';

mixin BaseRemoteDataSource {
  /// A wrapper for Dio requests that handles mapping [DioException] to [ApiResponse.error]
  Future<ApiResponse<T>> performApiRequest<T>(
    Future<Response> call,
    T Function(Object? json) fromJsonT,
  ) async {
    try {
      final response = await call;
      return ApiResponse<T>.fromJson(
        response.data as Map<String, dynamic>,
        fromJsonT,
      );
    } on DioException catch (e) {
      debugPrint('================================================');
      debugPrint('[DioException] API Request Failed:');
      debugPrint('Path: ${e.requestOptions.path}');
      debugPrint('Method: ${e.requestOptions.method}');
      debugPrint('Status Code: ${e.response?.statusCode}');
      debugPrint('DioException Type: ${e.type}');
      debugPrint('Message: ${e.message}');
      if (e.response?.data != null) {
        debugPrint('Response Data: ${e.response?.data}');
      }
      debugPrint('================================================');

      final statusCode = e.response?.statusCode;
      String friendlyMessage = 'Something went wrong. Please try again later.';

      if (e.type == DioExceptionType.connectionTimeout ||
          e.type == DioExceptionType.sendTimeout ||
          e.type == DioExceptionType.receiveTimeout) {
        friendlyMessage = 'Connection timed out. Please check your connection.';
      } else if (e.type == DioExceptionType.connectionError) {
        friendlyMessage = 'No internet connection. Please check your network.';
      } else if (statusCode != null) {
        if (statusCode == 404) {
          friendlyMessage = 'The requested resource was not found.';
        } else if (statusCode == 429) {
          friendlyMessage = 'Too many requests. Please try again later.';
        } else if (statusCode >= 500) {
          friendlyMessage = 'Internal server error. Please try again later.';
        } else if (statusCode == 401) {
          friendlyMessage = 'Session expired. Please log in again.';
        } else if (statusCode == 403) {
          friendlyMessage = 'Access denied.';
        } else if (e.response?.data is Map) {
          final data = e.response?.data as Map;
          friendlyMessage = data['message'] ?? friendlyMessage;
        }
      }

      return ApiResponse.error(
        success: false,
        message: friendlyMessage,
        statusCode: statusCode,
      );
    } catch (e, stack) {
      debugPrint('================================================');
      debugPrint('[GeneralException] API Request Failed: $e');
      debugPrint('Stack: \n$stack');
      debugPrint('================================================');

      return ApiResponse.error(
        success: false,
        message: 'Something went wrong. Please try again later.',
      );
    }
  }
}
```

### Example File: lib/features/auth/data/datasources/auth_datasource.dart
```dart
import 'package:dio/dio.dart';
import 'package:my_app/core/common/mixins/base_remote_data_source_mixin.dart';
import 'package:my_app/core/common/models/api_response/api_response.dart';

abstract class IAuthDataSource {
  Future<ApiResponse<LoginResponse>> login(LoginRequest request);
}

class AuthDataSourceImpl with BaseRemoteDataSource implements IAuthDataSource {
  final Dio _dio;

  AuthDataSourceImpl(this._dio);

  @override
  Future<ApiResponse<LoginResponse>> login(LoginRequest request) async {
    return performApiRequest(
      _dio.post('/auth/login', data: request.toJson()),
      (json) => LoginResponse.fromJson(json as Map<String, dynamic>),
    );
  }
}
```

---

## 9. AppTheme Class Setup
Define your global styling tokens, light/dark themes, and component styling inside `lib/core/theme/app_theme.dart`.

### Example File: lib/core/theme/app_theme.dart
```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class AppTheme {
  const AppTheme._();

  static const Color primarySeedColor = Color(0xFF0F172A); // Deep slate

  static ThemeData get lightTheme {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: primarySeedColor,
      brightness: Brightness.light,
    ).copyWith(
      primary: primarySeedColor,
      onPrimary: Colors.white,
      secondary: const Color(0xFF0284C7), // Light blue
      background: const Color(0xFFF8FAFC),
    );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      scaffoldBackgroundColor: colorScheme.background,
      textTheme: GoogleFonts.interTextTheme(ThemeData.light().textTheme),
      appBarTheme: AppBarTheme(
        backgroundColor: Colors.transparent,
        elevation: 0,
        iconTheme: IconThemeData(color: colorScheme.onBackground),
        titleTextStyle: GoogleFonts.inter(
          color: colorScheme.onBackground,
          fontSize: 18,
          fontWeight: FontWeight.bold,
        ),
      ),
      buttonTheme: const ButtonThemeData(
        buttonColor: primarySeedColor,
        textTheme: ButtonTextTheme.primary,
      ),
    );
  }

  static ThemeData get darkTheme {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: primarySeedColor,
      brightness: Brightness.dark,
    ).copyWith(
      primary: primarySeedColor,
      onPrimary: Colors.white,
      secondary: const Color(0xFF38BDF8),
      background: const Color(0xFF0F172A),
    );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      scaffoldBackgroundColor: colorScheme.background,
      textTheme: GoogleFonts.interTextTheme(ThemeData.dark().textTheme),
      appBarTheme: AppBarTheme(
        backgroundColor: Colors.transparent,
        elevation: 0,
        iconTheme: IconThemeData(color: colorScheme.onBackground),
        titleTextStyle: GoogleFonts.inter(
          color: colorScheme.onBackground,
          fontSize: 18,
          fontWeight: FontWeight.bold,
        ),
      ),
    );
  }
}
```

---

## 10. BaseUseCase Class Setup
UseCases act as the orchestrators of business logic and must implement the generic `BaseUseCase` contract. It uses the `Either` type to return failures or successful result data.

### Example File: lib/core/common/usecase/usecase.dart
```dart
import 'package:fpdart/fpdart.dart';
import 'package:my_app/core/error/failures.dart';

abstract interface class BaseUseCase<SuccessType, Params> {
  Future<Either<Failure, SuccessType>> call(Params params);
}

class NoParams {
  const NoParams();
}
```

---

## 11. Exception & Failure Handling Setup
All business logic failures are represented as subclasses of a sealed `Failure` class. Repositories handle catch blocks, translate native or api exceptions into `Failure` instances, and return them as `Left` values of an `Either` monad.

### Example File: lib/core/error/failures.dart
```dart
import 'package:flutter/foundation.dart';

sealed class Failure {
  final String message;

  Failure(this.message) {
    debugPrint('\n❌ [FAILURE] $runtimeType: $message\n');
  }
}

class ServerFailure extends Failure {
  ServerFailure(super.message);
}

class NetworkFailure extends Failure {
  NetworkFailure(super.message);
}

class ValidationFailure extends Failure {
  ValidationFailure(super.message);
}

class AccessDeniedFailure extends Failure {
  AccessDeniedFailure(super.message);
}
```

### Example File: lib/features/auth/data/repositories/auth_repository_impl.dart
```dart
import 'package:fpdart/fpdart.dart';
import 'package:my_app/core/error/failures.dart';

class AuthRepositoryImpl implements IAuthRepository {
  final IAuthDataSource _dataSource;

  AuthRepositoryImpl(this._dataSource);

  @override
  Future<Either<Failure, User>> login(LoginRequest request) async {
    try {
      final response = await _dataSource.login(request);
      if (response.success && response.data != null) {
        return Right(response.data!);
      }
      return Left(ServerFailure(response.message));
    } catch (e) {
      return Left(NetworkFailure('Failed to authenticate. Connection error.'));
    }
  }
}
```

---

## 12. Model implements Entity Setup (Implicit Mapping)
To avoid writing verbose mapping boilerplate methods (such as `.toEntity()`), Data Models should implement their corresponding Domain Entity class. This allows implicit casting of Models to Entities since the Model class satisfies the Entity's type interface.

### Example File: lib/features/auth/domain/entities/user.dart
```dart
import 'package:equatable/equatable.dart';

class User extends Equatable {
  final String id;
  final String email;
  final String fullName;

  const User({
    required this.id,
    required this.email,
    required this.fullName,
  });

  @override
  List<Object?> get props => [id, email, fullName];
}
```

### Example File: lib/features/auth/data/models/user_model.dart
```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:my_app/core/common/entities/user.dart';

part 'user_model.freezed.dart';
part 'user_model.g.dart';

@freezed
sealed class UserModel with _$UserModel implements User {
  const factory UserModel({
    required String id,
    required String email,
    required String fullName,
  }) = _UserModel;

  const UserModel._(); // Necessary for extending/implementing Equatable members

  factory UserModel.fromJson(Map<String, dynamic> json) =>
      _$UserModelFromJson(json);

  @override
  List<Object?> get props => [id, email, fullName];

  @override
  bool? get stringify => true;
}
```

---

## 13. Separation of Logic and UI (GetxController & Screens)
Ensure absolute separation of UI layout from business logic:
- **Screens are Stateless Slaves:** Screen files should extend `StatelessWidget` (or `GetView<Controller>`) and build layouts. They should not hold state or implement calculations.
- **Logics belong to GetxControllers:** Methods inside controllers trigger UseCases, and track state changes reactively. The UI listens to these changes using the `Obx` widget.
- **Separate sub-widgets:** Extract large parts of the widget tree into separate widgets inside `presentation/widgets/` files instead of maintaining large files or helper functions inside screens.

### Example File: lib/features/auth/presentation/controllers/auth_controller.dart
```dart
import 'package:get/get.dart';
import 'package:my_app/features/auth/domain/usecases/login_usecase.dart';

class AuthController extends GetxController {
  final LoginUseCase _loginUseCase;

  AuthController(this._loginUseCase);

  final rxStatus = RxStatus.empty().obs;
  final errorMessage = ''.obs;

  Future<void> login(String email, String password) async {
    rxStatus.value = RxStatus.loading();
    final result = await _loginUseCase(LoginParams(email: email, password: password));
    result.fold(
      (failure) {
        errorMessage.value = failure.message;
        rxStatus.value = RxStatus.error(failure.message);
        Get.snackbar('Error', failure.message, snackPosition: SnackPosition.BOTTOM);
      },
      (user) {
        rxStatus.value = RxStatus.success();
        Get.offAllNamed(AppRoutes.dashboard);
      },
    );
  }
}
```

### Example File: lib/features/auth/presentation/screens/login_screen.dart
```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';
import 'package:my_app/features/auth/presentation/controllers/auth_controller.dart';
import 'package:my_app/features/auth/presentation/widgets/login_form_widget.dart';

class LoginScreen extends GetView<AuthController> {
  const LoginScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Obx(() {
        if (controller.rxStatus.value.isLoading) {
          return const Center(
            child: CircularProgressIndicator(),
          );
        }
        return const LoginFormWidget(); // Extracted sub-widget
      }),
    );
  }
}
```

---

## 14. Theme Extensions, Typography, and UI Tokens
Avoid hardcoding layout metrics, text sizes, or hex colors. Define these tokens centrally and access them via themed context extensions.

### Example File: lib/core/theme/color_scheme_extension.dart
```dart
import 'package:flutter/material.dart';

extension BuildContextThemeExtension on BuildContext {
  ThemeData get theme => Theme.of(this);
  ColorScheme get colorScheme => theme.colorScheme;
  TextTheme get textTheme => theme.textTheme;
}
```

### Example File: lib/core/constants/app_ui_constants.dart
```dart
import 'package:flutter/material.dart';

class AppUIConstants {
  const AppUIConstants._();

  static const spacing = AppSpacing._();
  static const radius = AppRadius._();
}

class AppSpacing {
  const AppSpacing._();
  final double space$4 = 4.0;
  final double space$8 = 8.0;
  final double space$12 = 12.0;
  final double space$16 = 16.0;
  final double space$24 = 24.0;

  Widget get verticalBox$16 => const SizedBox(height: 16.0);
  Widget get horizontalBox$8 => const SizedBox(width: 8.0);
}

class AppRadius {
  const AppRadius._();
  final double radius$8 = 8.0;
  final double radius$12 = 12.0;
  final double radius$16 = 16.0;
}
```

### Example UI Usage:
```dart
Text(
  'Transaction Successful',
  style: context.textTheme.titleMedium?.copyWith(
    fontWeight: FontWeight.bold,
    color: context.colorScheme.primary,
  ),
)
```
