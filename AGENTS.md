# Repository Guidelines

## Project Structure

Passmint is a Flutter app for local password generation and management. The repository currently contains the Flutter scaffold. `lib/main.dart` is the app entry point, and `test/widget_test.dart` contains the scaffold smoke test. Keep new Dart modules under `lib/` and group related files by feature as the app grows.

Platform runners and launcher assets live in `android/`, `ios/`, `linux/`, `macos/`, `web/`, and `windows/`. Declare shared Flutter assets and dependencies in `pubspec.yaml`. Commit `pubspec.lock` when application dependencies change.

## Build, Test, and Development

Use a Flutter SDK with Dart `^3.10.9`, as declared in `pubspec.yaml`. Run commands from the repository root.

- `flutter pub get` resolves and fetches dependencies.
- `flutter devices` lists available targets. `flutter run -d <device-id>` launches the app on a target.
- `flutter build macos` builds the macOS app on a Mac with the platform toolchain installed.
- `dart format lib test` formats Dart source and tests. `flutter analyze` checks them against the configured Flutter lints.
- `flutter test` runs the suite. `flutter test test/widget_test.dart` runs the scaffold smoke test alone.

## Coding Style and Naming

Use two-space indentation and follow `dart format` and `flutter_lints` in `analysis_options.yaml`. Use `snake_case.dart` for files, `UpperCamelCase` for types, and `lowerCamelCase` for methods and variables. Keep password generation and storage logic separate from widgets so each can be tested independently.

## Testing

Use `flutter_test` for unit and widget tests. Name files `*_test.dart` and describe the expected behavior in test names. Cover failure cases and regressions when changing password generation or vault behavior. Use synthetic credentials in fixtures. The repository has no configured coverage threshold.

## Commits and Pull Requests

Follow the recent Conventional Commits style with a short Traditional Chinese summary, such as `chore: 初始化 Flutter 專案`. In pull requests, summarize the change, name the platforms tested, and include verification commands and results. Link the related issue when available and attach screenshots for visible UI changes using sample data.
