# PATHIAN BOOK — Volume 2

A Flutter offline PDF reader project for **PATHIAN THANGṬHATNAK HLAREMH, Vol. 2**.
The original 110-page PDF and the supplied original cover image are bundled locally.

## Included
- Dark green/black and gold library screen
- Original book cover as the library artwork and launcher-icon source
- Offline PDF viewing with pinch-to-zoom and page scrolling
- Android and iOS/iPadOS Flutter targets

## Build requirements
Install Flutter (stable), Android Studio/Android SDK for Android builds, and macOS with Xcode for iOS builds. An iPad alone cannot compile/sign an iOS app; iOS packaging requires a Mac/Xcode build service and, for normal device/App Store distribution, Apple signing credentials.

## Run locally
```bash
flutter pub get
flutter run
```

## Generate app icons
```bash
dart run flutter_launcher_icons
```

## Build Android APK
```bash
flutter build apk --release
```
Output: `build/app/outputs/flutter-apk/app-release.apk`

## Build iOS
On macOS with Xcode configured:
```bash
flutter build ios --release
```
For a distributable IPA, configure Apple Developer signing/provisioning in Xcode or your CI service. The project source is not itself an installable IPA/APK.
