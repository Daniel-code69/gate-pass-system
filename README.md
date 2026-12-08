# Digital Gate Pass System

A Flutter mobile application designed to digitize college gate-pass workflows, with separate interfaces for teachers and security staff.

## Features

- Teacher dashboard, pass generation and pass history
- PDF pass preview, printing and sharing
- Security dashboard, QR scanning and entry/exit screens
- Sign-in and registration flows, including Google sign-in support
- Firebase integration with local Hive storage

## Technology stack

| Technology | Purpose |
| --- | --- |
| Flutter / Dart | Cross-platform mobile UI |
| Firebase Authentication | Account authentication |
| Firebase Realtime Database | Remote data |
| Hive | Local storage |
| mobile_scanner | QR code scanning |
| pdf, printing, share_plus | Pass documents and sharing |

## Getting started

Install the Flutter SDK (Dart 3.x), Android Studio or Xcode as appropriate, and a compatible device or emulator.

```bash
git clone https://github.com/Daniel-code69/gate-pass-system.git
cd gate-pass-system
flutter pub get
flutter doctor
flutter run
```

For connected authentication and data features, configure your own Firebase project, platform configuration, sign-in providers and database access rules. Camera permissions and physical-device testing are recommended for scanning. The app also contains local demo-user initialization; demo accounts must not be used in a real access-control deployment.

## Project structure

- `lib/main.dart` — application initialization
- `lib/screens/teacher/` — teacher workflows
- `lib/screens/security/` — scanning and entry/exit workflows
- `lib/services/` — application services
- `lib/utils/` — shared utilities and theme
- `assets/` — application assets
- `test/` — Flutter test directory

## Validation

```bash
flutter analyze
flutter test
```

This is a development project, not a certified physical-security system. Before real-world use, validate server-side authorization, pass expiry/replay prevention, offline synchronization and data privacy. The build and tests have not been independently run for this documentation update.

[Flutter documentation](https://docs.flutter.dev/) · [Developer profile](https://github.com/Daniel-code69)
