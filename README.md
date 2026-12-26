# PlantApp

A Persian, right-to-left plant browsing app built with **Flutter** and **Dart**. PlantApp presents a catalog of plants with care information and a simple shopping-style interface.

## Features

- Browse a curated list of plants.
- Explore plant categories such as suggested plants, indoor plants, workplace plants, garden plants, and toxic plants.
- Open a plant details page with information including plant size, humidity, and recommended temperature.
- Mark plants as favorites and view the favorites section.
- Use the cart-oriented selection flow in the app.
- Open the camera/scanning flow from the scan screen.
- Navigate between the app's main sections.
- Persian user interface with right-to-left layout and custom typography.

## Tech Stack

- **Flutter** and **Dart** — cross-platform application development
- **mobile_scanner** — camera/scanning functionality
- **animated_bottom_navigation_bar** — bottom navigation
- **page_transition** — page navigation transitions
- **Vazirmatn** — Persian typography

## Project Structure

```text
lib/
├── const/
├── models/
├── screens/
│   ├── camera_page.dart
│   ├── card_page.dart
│   ├── detail_page.dart
│   ├── favorite_page.dart
│   ├── home_page.dart
│   ├── profile_page.dart
│   ├── scan_page.dart
│   └── root.dart
├── widgets/
└── main.dart

assets/
├── images/
├── fonts/
└── launcher_icon/
```

## Getting Started

### Requirements

- Flutter SDK (compatible with the Dart SDK constraint in `pubspec.yaml`)
- Android Studio, VS Code, or another Flutter-compatible IDE
- Android SDK or an iOS development environment for the target platform

### Run locally

```bash
git clone https://github.com/thzu0/PlantApp.git
cd PlantApp
flutter pub get
flutter run
```

### Build an Android APK

```bash
flutter build apk --release
```

## Notes

The repository contains the Flutter application source code and assets. Camera/scanning behavior depends on the platform camera permissions and device support.

## Author

[thzu0](https://github.com/thzu0)
