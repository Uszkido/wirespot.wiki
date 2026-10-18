# 🚀 Getting Started

## Requirements

### Development Environment
- Windows development machine
- Flutter SDK
- Android Studio
- Android SDK and platform tools
- Git for Windows

### Testing
- Android phone for real VPN / Bluetooth / router testing
- MikroTik RouterOS router with API enabled for full live hotspot operations
- Ruijie/Reyee, OpenWrt, TP-Link Omada, UniFi, or generic router for planned connector discovery

### iOS development
- macOS with Xcode and CocoaPods for local iOS builds
- Apple Developer account for device installation, TestFlight, or App Store distribution

### Desktop development
- Ubuntu/Debian Linux with `clang`, `cmake`, `ninja-build`, `pkg-config`, `libgtk-3-dev`, `liblzma-dev`, and `libsecret-1-dev`
- Windows 10/11 with Visual Studio Desktop C++ workload for Windows builds

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Uszkido/wirespot.git
cd wirespot
```

### 2. Install Dependencies

```powershell
flutter pub get
```

### 3. Analyze the Code

```powershell
flutter analyze
```

### 4. Run Tests

```powershell
flutter test
```

### 5. Build Debug APK

```powershell
flutter build apk --debug --target-platform android-arm64
```

Debug APK output:

```
build\app\outputs\flutter-apk\app-debug.apk
```

Current packaged debug APK:

```
outputs\WireSpot-0.1.27+31-brand-collaboration-debug.apk
```

---

## Installing the APK

1. Transfer the debug APK to your Android phone.
2. Android may ask to allow installs from the source app — approve it.
3. Install and open WireSpot.

---

## First Launch

1. **Open WireSpot** on your Android device.
2. **Create a local PIN** — this is your app access code (stored as a salted hash).
3. **Enable biometric login** if your device supports it.
4. **Add a router** from the Dashboard → Routers.
5. **Review Settings** for language, currency, license, VPN, and printer.

## Cloud and first-time setup

After local PIN setup, use the in-app onboarding guide. Create or sign in to a
cloud account when synchronization is needed. The app obtains the API base URL,
organization ID, and authenticated access session from the configured backend;
users should not invent bearer tokens or place secrets in source code. See
[[Cloud Sync and Companion Devices]] for the mobile/web pairing flow.

---

## What's Next?

- [[User Manual]] — Full end-to-end operator guide
- [[Router Setup and Fleet Management]] — Configure your first router
- [[Licensing]] — Activate your trial or license
- [[Architecture Overview]] — Understand the codebase
