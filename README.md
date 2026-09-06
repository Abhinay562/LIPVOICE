# LipSpeech

A Flutter-based lip reading and speech recognition application with real-time captioning capabilities.

## 📋 Prerequisites

- Flutter SDK (^3.0.0)
- Dart SDK
- VS Code with Flutter & Dart extensions
- Android SDK / Xcode (for mobile development)
- Chrome (for web development)

## 🚀 Running in VS Code

### Step 1: Install Flutter SDK

1. Download Flutter SDK from https://docs.flutter.dev/get-started/install/windows
2. Extract to `C:\flutter` (or your preferred location)
3. Add `C:\flutter\bin` to your system PATH:
   - Search "Environment Variables" in Windows
   - Edit "Path" under System Variables
   - Add new entry: `C:\flutter\bin`
   - Click OK and restart VS Code

### Step 2: Install VS Code Extensions

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Install these extensions:
   - **Flutter** (by Dart Code)
   - **Dart** (by Dart Code)

### Step 3: Verify Flutter Installation

Open VS Code terminal (Ctrl+`) and run:
```bash
flutter doctor
```

This checks your setup. Install any missing components it suggests.

### Step 4: Open Project in VS Code

1. Open VS Code
2. File → Open Folder
3. Select the `lipspeech` project folder
4. VS Code will detect it's a Flutter project

### Step 5: Get Dependencies

In VS Code terminal, run:
```bash
flutter pub get
```

Or use Command Palette (Ctrl+Shift+P) → "Flutter: Get Packages"

### Step 6: Select a Device

1. Click on device selector in bottom-right corner of VS Code
2. Choose from available devices:
   - **Chrome (web)** - Easiest to start with
   - **Windows (desktop)** - If you have Windows desktop support
   - **Android Emulator** - If you have Android Studio installed
   - **Connected Android Device** - If phone is connected via USB

### Step 7: Run the App

**Method 1: Using Run Button**
- Press F5 or click "Run → Start Debugging"
- Or click the play button in top-right corner

**Method 2: Using Command Palette**
- Press Ctrl+Shift+P
- Type "Flutter: Launch Emulator" (for Android)
- Then "Flutter: Run Flutter App"

**Method 3: Using Terminal**
```bash
# Run on Chrome (recommended for first run)
flutter run -d chrome

# Run on Windows desktop
flutter run -d windows

# Run on Android
flutter run -d android

# List all available devices
flutter devices
```

### Step 8: Hot Reload

While app is running:
- Press `r` in terminal for hot reload
- Press `R` for hot restart
- Press `q` to quit
- Or use VS Code's hot reload button

## 🎯 Quick Start Commands

```bash
# Check Flutter installation
flutter doctor

# Get dependencies
flutter pub get

# Run on Chrome (easiest)
flutter run -d chrome

# Run on Windows
flutter run -d windows

# Clean build files
flutter clean

# Analyze code
flutter analyze
```

## 🔧 Troubleshooting

**Flutter command not found:**
- Make sure Flutter is in your PATH
- Restart VS Code after adding to PATH

**No devices available:**
- For web: Install Chrome
- For Android: Install Android Studio and create an emulator
- For Windows: Run `flutter config --enable-windows-desktop`

**Build errors:**
- Run `flutter clean` then `flutter pub get`
- Delete `pubspec.lock` and run `flutter pub get` again

**VS Code not detecting Flutter:**
- Install Flutter & Dart extensions
- Reload VS Code window (Ctrl+Shift+P → "Reload Window")

## 🛠️ Installation

1. Install dependencies:
```bash
flutter pub get
```

2. Run the application:
```bash
flutter run
```

## 📁 Project Structure

```
flutter_app/
├── android/            # Android-specific configuration
├── ios/                # iOS-specific configuration
├── lib/
│   ├── core/           # Core utilities and services
│   │   └── utils/      # Utility classes
│   ├── presentation/   # UI screens and widgets
│   │   └── splash_screen/ # Splash screen implementation
│   ├── routes/         # Application routing
│   ├── theme/          # Theme configuration
│   ├── widgets/        # Reusable UI components
│   └── main.dart       # Application entry point
├── assets/             # Static assets (images, fonts, etc.)
├── pubspec.yaml        # Project dependencies and configuration
└── README.md           # Project documentation
```

## 🧩 Adding Routes

To add new routes to the application, update the `lib/routes/app_routes.dart` file:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_app/presentation/home_screen/home_screen.dart';

class AppRoutes {
  static const String initial = '/';
  static const String home = '/home';
  
  static Map<String, WidgetBuilder> routes = {
    initial: (context) => const SplashScreen(),
    home: (context) => const HomeScreen(),
    // Add more routes as needed
  };
}
```

## 🎨 Theming

This project includes a comprehensive theming system with both light and dark themes:

```dart
// Access the current theme
ThemeData theme = Theme.of(context);

// Use theme colors
Color primaryColor = theme.colorScheme.primary;
```

The theme configuration includes:
- Color schemes for light and dark modes
- Typography styles
- Button themes
- Input decoration themes
- Card and dialog themes

## 📱 Responsive Design

The app is built with responsive design using the Sizer package:

```dart
// Example of responsive sizing
Container(
  width: 50.w,  // 50% of screen width
  height: 20.h, // 20% of screen height
  child: Text('Responsive Container'),
)
```

## 📦 Deployment

Build the application for production:

```bash
# For Android
flutter build apk --release

# For iOS
flutter build ios --release
```

## 🙏 Acknowledgments

- Built with [Rocket.new](https://rocket.new)
- Powered by [Flutter](https://flutter.dev) & [Dart](https://dart.dev)
- Styled with Material Design

Built with ❤️ on Rocket.new
