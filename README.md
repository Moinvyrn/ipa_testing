# iOS Build Pipeline (ipa_testing)

A GitHub Actions workflow that builds a Flutter iOS app on a cloud Mac and attaches the `.ipa` to a GitHub release. No local Mac or Xcode session needed.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Platform](https://img.shields.io/badge/platform-iOS-000000?logo=apple&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

<p align="center">
  <img src="docs/media/demo.gif" alt="Demo: the iOS build workflow runs step by step and publishes an .ipa release" width="720">
</p>
<p align="center"><a href="docs/media/demo.mp4">Watch the full-quality video</a> · <a href="https://portfolio.mwien.com/projects/ios-build-pipeline">Project page</a></p>

## What the workflow does

[`.github/workflows/dart.yml`](.github/workflows/dart.yml) (`iOS-ipa-build`) runs on demand on a `macos-latest` runner:

1. Checks out the repo and installs Flutter (stable channel).
2. Runs `flutter pub get`.
3. Installs CocoaPods, updates the pod repo and pins the Podfile platform to iOS 15.
4. Builds the app with `flutter build ios --release --no-codesign`.
5. Wraps `Runner.app` in a `Payload/` folder and zips it into `FlutterIpaExport.ipa`.
6. Uploads the `.ipa` to the `v1.0` GitHub release (overwriting the previous file).

The result is an **unsigned** `.ipa`, meant for quick testing and sideloading. Re-sign it with your own certificate before installing it on a device; TestFlight and the App Store need a signed build.

## Using it

1. Fork the repo (or copy `.github/workflows/dart.yml` into your own Flutter project).
2. In **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions** so the job can create the release.
3. Open the **Actions** tab, pick **iOS-ipa-build** and click **Run workflow**.
4. When it finishes, download `FlutterIpaExport.ipa` from the `v1.0` release.

## The sample app

The workflow needs a real Flutter project to build, so the repo includes one: a copy of **JOL**, a multiplayer math puzzle game (solo play, rooms, groups, score board, settings). It uses Firebase Realtime Database, Google Sign-In, Google Mobile Ads and Provider. The app is just the payload here; swap in any Flutter project.

```
.github/workflows/dart.yml   # The iOS build pipeline
lib/
├── main.dart                # App entry: Firebase, AdMob, portrait lock
├── constants/               # Ad unit helper
├── assets/                  # Images, logo, fonts (Digitalt, Aleo)
└── screens/                 # auth, onboarding, dashboard, play, group,
                             # score board, settings, affiliates
```

To run the sample app locally:

```bash
flutter pub get
flutter run
```

It expects your own Firebase config (`google-services.json` / `GoogleService-Info.plist`).

## Tech stack

- GitHub Actions (macOS runner), Flutter CLI, CocoaPods
- [`subosito/flutter-action`](https://github.com/subosito/flutter-action) and [`svenstaro/upload-release-action`](https://github.com/svenstaro/upload-release-action)
- Sample app: Flutter, Dart, Firebase Realtime Database, Provider

## About

Built by **Mueen Aly**, a mobile developer working in Flutter, Swift and Kotlin.
Portfolio: [portfolio.mwien.com](https://portfolio.mwien.com) · GitHub: [@Moinvyrn](https://github.com/Moinvyrn)

Released under the [MIT License](LICENSE).
