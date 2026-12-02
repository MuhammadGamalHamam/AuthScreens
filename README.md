# AuthScreens

> Sign-up and sign-in UI screens built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-2.x-02569B)
![Dart](https://img.shields.io/badge/Dart-2.7-0175C2)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue)

## What is it?

A Flutter UI demo: sign-up and sign-in screens with form fields and navigation between the two screens. UI only - there is no real authentication: no backend, no Firebase Auth, no network calls. The Sign In button only runs an empty form check with a `TODO` where the logic would go, and the Sign Up button has no press handler at all.

## Features

- Sign-up screen with username, email, and password fields
- Sign-in screen with email and password
- Navigation between sign-up and sign-in (and back)
- Social buttons (Google / Facebook) and "Forgot password?" shown as UI only - their handlers are empty

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart SDK `>=2.7.0 <3.0.0`) |
| Language | Dart |
| UI | Flutter widgets (Material) |
| Platforms | Android, iOS |

## Getting started

**Prerequisites:** Flutter SDK, Android Studio / Xcode, an emulator or a device.

```bash
git clone https://github.com/MuhammadGamalHamam/AuthScreens.git
cd AuthScreens
flutter pub get
flutter run
```

## Project structure

```
android/     # Android runner
ios/         # iOS runner
assets/      # Images and resources
lib/         # Dart source (main.dart + screens)
pubspec.yaml # Dependencies
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
