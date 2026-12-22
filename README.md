# Smart Update Manager 📦

A plug-and-play solution to detect app updates and enforce soft or force updates on Android, iOS, macOS, Windows, and Linux.

[![pub package](https://img.shields.io/pub/v/smart_update_manager.svg)](https://pub.dev/packages/smart_update_manager)
[![License: MIT](https://img.shields.io/badge/License: MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- ✅ **Semantic Versioning**: Robust numerical comparison (ignoring build numbers).
- ✅ **Update States**: Distinct logic for `Force`, `Soft`, and `No Update`.
- ✅ **Platform-Specific Versions**: Set different version thresholds for Android, iOS, macOS, Windows, and Linux (with global fallback).
- ✅ **Plug-and-Play UI**: Default Material and Cupertino dialogs built-in.
- ✅ **Store Redirection**: Automatic handling for Google Play Store, Apple App Store, Mac App Store, and Microsoft Store.
- ✅ **Customizable**: Override titles, messages, and dialog styling.
- ✅ **Production Ready**: Lightweight with minimal dependencies.
- ✅ **Cross-Platform Support**: Android, iOS, macOS, Windows, Linux, and Web (Web skips updates).

## Installation

Add the following to your `pubspec.yaml`:

```yaml
dependencies:
  smart_update_manager: ^0.2.0
```

> **Important**: After adding this package, stop your application completely and run it again using `flutter run`. A Hot Reload or Hot Restart is not sufficient because the package depends on native plugins.

## Basic Usage

### 1. Initialize Configuration

Create an `UpdateConfig` with your version thresholds and store identifiers. Usually, you'll fetch these from your backend or Firebase Remote Config.

**Option 1: Global versions for all platforms**
```dart
final config = UpdateConfig(
  minimumRequiredVersion: AppVersion.parse('1.1.0'), // Force update below this
  latestAvailableVersion: AppVersion.parse('1.2.0'), // Soft update below this
  androidId: 'com.your.package',
  iosId: '123456789',
);
```

**Option 2: Platform-specific versions (with global fallback)**
```dart
final config = UpdateConfig(
  // Global versions (used if no platform-specific version is set)
  minimumRequiredVersion: AppVersion.parse('1.0.0'), // Fallback for all platforms
  latestAvailableVersion: AppVersion.parse('1.0.6'), // Fallback for all platforms
  // Android versions (overrides global)
  minimumRequiredAndroidVersion: AppVersion.parse('1.2.0'),
  latestAndroidVersion: AppVersion.parse('1.3.0'),
  androidId: 'com.your.package',
  // iOS versions (not set, so uses global versions)
  iosId: '123456789',
);
```

> **How it works**: Platform-specific versions take precedence. If a platform doesn't have specific versions set, it falls back to the global versions. This is perfect for when you want most platforms to use the same versions but need different thresholds for one or two specific platforms.

### 2. Check and Show Update Dialog

Call `checkAndShowUpdate` on app launch or whenever needed. The manager automatically detects the platform and shows the appropriate dialog.

```dart
await SmartUpdateManager.checkAndShowUpdate(
  context,
  config: config,
);
```

## Advanced Customization

You can customize the text and basic styling of the built-in dialogs:

```dart
await SmartUpdateManager.checkAndShowUpdate(
  context,
  config: config,
  softUpdateTitle: 'New Version Found',
  updateButtonText: 'Update Now!',
  titleTextStyle: TextStyle(fontWeight: FontWeight.bold, color: Colors.deepPurple),
  updateButtonStyle: ElevatedButton.styleFrom(backgroundColor: Colors.deepPurple),
  barrierDismissible: true,
);
```

## Full UI Customization

A custom builder replaces the built-in dialog, including its back button handling. For a required update, the manager disables taps outside the dialog and supplies a null `onLater`. Use `PopScope` to prevent back navigation too.

Copy the [Material dialog builder](https://github.com/greelogix/smart_update_manager/blob/main/example/lib/custom_update_dialog.dart) into your app and pass it to the manager.

```dart
await SmartUpdateManager.checkAndShowUpdate(
  context,
  config: config,
  dialogBuilder: buildUpdateDialog,
);
```

Wire the buttons directly to the supplied callbacks. For an optional update, `onLater` dismisses the dialog and `onUpdate` dismisses it before opening the store. Calling `Navigator.pop` again can close the page underneath.

## Manual Control

If you prefer to build your own UI, you can just use the logic directly:

```dart
final state = await SmartUpdateManager.checkUpdate(config);

if (state == UpdateState.force) {
  // Show your own custom full-screen blocking UI
}
```

## Desktop store destinations

Pass the store identifier itself for macOS and Windows. On Linux, supply a complete download URL. Replace these sample values with your own before enabling the update button.

```dart
final desktopConfig = UpdateConfig(
  latestAvailableVersion: AppVersion.parse('2.0.0'),
  minimumRequiredWindowsVersion: AppVersion.parse('1.5.0'),
  macAppStoreId: '123456789',
  windowsStoreId: '9EXAMPLE1234',
  linuxUpdateUrl: 'https://example.com/download',
);
```

With this configuration, Windows users below 1.5.0 must update. On macOS and Linux the latest version alone prompts an optional update. Omit `customUrl` when using platform destinations because it overrides every store ID and the Linux URL.

When building your own button, await `StoreService.openStore` and handle a `false` result. For example, offer a link the user can copy when the platform has no store handler.

## Supported Platforms

| Platform | Supported | Redirection |
|----------|-----------|-------------|
| Android  | ✅         | Google Play Store |
| iOS      | ✅         | Apple App Store |
| macOS    | ✅         | Mac App Store |
| Windows  | ✅         | Microsoft Store |
| Linux    | ✅         | Custom Update URL |
| Web      | ✅         | (skips update checks) |

## License

MIT
