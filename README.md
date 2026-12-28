# Flutter Calculator

A simple calculator implemented in Flutter, with expression parsing handled by the `math_expressions` package.

## Features

- Numeric input and arithmetic expression evaluation
- Calculator interface with operation and result display
- Single-source application entry point

## Technology stack

Flutter · Dart · math_expressions

## Getting started

### Prerequisites

- Flutter SDK and Dart compatible with [the project manifest](pubspec.yaml) (Dart constraint: `^3.9.0-100.2.beta`).
- A supported device/emulator and the required platform development tools.

### Run locally

```bash
git clone https://github.com/ShaheerAli5/calculator_master.git
cd calculator_master
flutter pub get
flutter run
```

### Development checks

```bash
flutter analyze
flutter test
```

## Code overview

- [`lib/main.dart`](lib/main.dart)
- [`pubspec.yaml`](pubspec.yaml)

## Project status

Small educational application; intended as a demonstration of Flutter UI and expression handling.

Setup commands are provided as a development guide; a build or live deployment has not been verified as part of this documentation update.
