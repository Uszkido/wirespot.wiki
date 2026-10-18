# 🖥️ Platform Builds and Distribution

WireSpot uses one Flutter codebase with platform runners for Android, iOS,
Windows, and Linux. Platform support does not mean every native feature is
identical: VPN, Bluetooth printing, biometrics, and system sharing require a
platform implementation and must be tested on the target device.

## CI artifacts

The `WireSpot CI` workflow runs on pushes and pull requests to `main`:

| Target | Runner | Artifact | Distribution note |
|---|---|---|---|
| Android | Ubuntu | Release APK | Installable for testing; Play release needs signing and Play Console setup |
| Windows | Windows | `WireSpot-windows-x64` | Distribute the complete folder, not only the executable |
| Linux | Ubuntu | `WireSpot-linux-x64` | Portable release bundle; package for a chosen distro before broad distribution |
| iOS | macOS | `WireSpot-ios-unsigned` | Unsigned validation artifact only |

An unsigned iOS artifact cannot be installed on normal iPhones or uploaded to
TestFlight. A signed archive requires an Apple Developer team, a registered
bundle ID (`com.wirespot.app`), certificates/profiles, and an App Store Connect
app record. Consult Apple's [distribution guide](https://developer.apple.com/documentation/xcode/preparing-your-app-for-distribution)
and [App Store Connect workflow](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-workflow).

## Local builds

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
flutter build windows --release
flutter build linux --release
flutter build ios --release --no-codesign
```

Linux CI installs `libsecret-1-dev` because `flutter_secure_storage_linux`
uses libsecret for desktop secret storage.

## Release checklist

1. Run analysis and tests on the exact commit to release.
2. Confirm the app version and build number in `pubspec.yaml`.
3. Test login, cloud sync, router connection, voucher generation, export, and
   backup restore on a real target device.
4. Keep Android keystores, Apple signing certificates, and backend secrets out
   of Git.
5. Attach CI artifacts to the release and record the commit SHA.
6. For iOS, archive and sign on macOS, upload to App Store Connect, and test
   through TestFlight before App Review.
