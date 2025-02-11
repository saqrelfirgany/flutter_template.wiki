### **Wiki Structure** 📚

1. **Home Page** (`Home.md`)
```markdown
# Flutter Enterprise Template Documentation 🚀


A production-grade Flutter starter kit for building scalable, maintainable applications.

**Key Features**:
- 🏗 Clean Architecture Implementation
- 📱 Adaptive UI System
- 🌓 Theme Management
- ⚡ State Management (BLoC/Cubit)
- 🌐 Network Layer (Dio)
- ✅ Testing Infrastructure
- 🛠 CI/CD Ready

```

2. **Getting Started**
```markdown
# Getting Started 🏁

## Requirements
- Flutter 3.16.0+
- Dart 3.3.0+
- Android Studio/VSCode

## Installation
```bash
git clone https://github.com/saqrelfirgany/flutter_template.git
cd flutter_template
flutter pub get
```

## Running the App
```bash
# Development
flutter run -d chrome

# Production Build
flutter build apk --release
```

[Project Structure →](#project-structure)
```

3. **Architecture Overview**
```markdown
# Clean Architecture 🏗

![Clean Architecture Layers](assets/clean-arch.png)

## Layer Structure
1. **Presentation Layer**
   - UI Components
   - State Management
   - Theme Management

2. **Domain Layer**
   - Business Logic
   - Use Cases
   - Entities
   - Repository Contracts

3. **Data Layer**
   - API Clients
   - Local Storage
   - Repository Implementations

[See Implementation Details →](#implementation-details)
```

4. **Feature Implementation Guide**
```markdown
# Implementing a New Feature 🧩

## Step-by-Step Process
1. Create Domain Contracts
2. Implement Data Layer
3. Build Presentation Layer
4. Add Tests

**Example: User Authentication**
```dart
// Domain
abstract class AuthRepository {
  Future<User> login(String email, String password);
}

// Data
class AuthRepositoryImpl implements AuthRepository {
  /* ... */
}

// Presentation
class LoginCubit extends Cubit<LoginState> {
  /* ... */
}
```

[View Example Code →](https://github.com/saqrelfirgany/flutter_template/tree/main/lib/features/auth)
```

5. **Theme Management**
```markdown
# Theme System 🌓

## Configuration
```dart
// core/theme/app_theme.dart
ThemeData _buildLightTheme() {
  return ThemeData(
    colorScheme: ColorScheme.light(
      primary: AppColors.primary,
      // ...
    ),
  );
}
```

## Usage
```dart
// Get current theme
final isDark = AdaptiveTheme.of(context).mode.isDark;

// Toggle theme
AdaptiveTheme.of(context).toggleThemeMode();
```

[Theme Customization Guide →](#theme-customization)
```

6. **Testing Guide**
```markdown
# Testing Strategy ✅

## Test Types
1. **Unit Tests**: Business Logic
2. **Widget Tests**: UI Components
3. **Integration Tests**: Full Flow

**Example Test**:
```dart
test('Login success returns valid user', () async {
  final mockRepo = MockAuthRepository();
  when(mockRepo.login()).thenAnswer((_) async => User());
  
  final useCase = LoginUseCase(mockRepo);
  final result = await useCase.execute();
  
  expect(result, isA<User>());
});
```

[View Test Examples →](https://github.com/saqrelfirgany/flutter_template/tree/main/test)
```

7. **Contributing Guide**
```markdown
# Contributing 🤝

## Workflow
1. Fork the repository
2. Create feature branch
3. Submit PR with:
   - Tests
   - Documentation
   - Clean commit history

## Coding Standards
- Follow Clean Architecture
- 100% Null Safety
- Document Public APIs
- Maintain 80%+ Test Coverage

[Issue Template →](.github/ISSUE_TEMPLATE.md)
```

8. **FAQ**
```markdown
# Frequently Asked Questions ❓

### Q: How to modify API base URL?
```dart
// core/network/dio_client.dart
BaseOptions(baseUrl: 'https://your.api.url')
```

### Q: How to add new dependencies?
1. Add to `pubspec.yaml`
2. Run `flutter pub get`
3. Register in DI container

[Full Dependency Guide →](#dependency-management)
```

9. **Roadmap**
```markdown
# Development Roadmap 🗺️

## Q3 2024
- [ ] Firebase Integration
- [ ] Localization Support
- [ ] CI/CD Pipeline

## Q4 2024
- [ ] Desktop Support
- [ ] State Persistence
- [ ] Performance Optimization

[View Full Roadmap →](https://github.com/saqrelfirgany/flutter_template/projects/1)
```

10. **Troubleshooting**
```markdown
# Common Issues 🔧

## Dio Network Errors
- Verify API endpoints
- Check internet connection
- Validate request/response models

## Theme Not Updating
- Check AdaptiveTheme configuration
- Verify theme not overridden locally
```