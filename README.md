<!-- faceonlive-brand:start -->
<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
<a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/docs.svg" alt="Read the docs" width="137" height="28"></a>&nbsp;
<a href="https://huggingface.co/FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/demos.svg" alt="Try live demos" width="142" height="28"></a>&nbsp;
<a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/evaluation.svg" alt="Request evaluation" width="152" height="28"></a>
<br>
<a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter" title="FaceOnLive website"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/faceonlive.svg" alt="FaceOnLive website" width="24" height="24"></a>&ensp;
<a href="mailto:contact@faceonlive.com" title="Email FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/email.svg" alt="Email FaceOnLive" width="24" height="24"></a>&ensp;
<a href="https://www.linkedin.com/company/faceonlive-sdk/" title="FaceOnLive on LinkedIn"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/linkedin.svg" alt="FaceOnLive on LinkedIn" width="24" height="24"></a>&ensp;
<a href="https://x.com/face_on_live" title="FaceOnLive on X"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/x.svg" alt="FaceOnLive on X" width="24" height="24"></a>&ensp;
<a href="https://huggingface.co/FaceOnLive" title="FaceOnLive on Hugging Face"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/huggingface.svg" alt="FaceOnLive on Hugging Face" width="24" height="24"></a>
<br>
<a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/agent-solutions-badge.png" alt="Agent Solutions" width="168" height="23" align="absmiddle"></a>&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.
</p>

<p align="center"><sub><b>Cross-platform Flutter plugin for on-device face recognition and passive liveness detection on Android and iOS. Offline, no cloud. FaceOnLive.</b></sub></p>

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) · [Face-Recognition-SDK-Flutter on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter)
<!-- faceonlive-brand:end -->

# FaceOnLive Face Recognition & Liveness Detection SDK for Flutter — Android & iOS, On-Device

<!-- faceonlive-overview:start -->
<p align="center">
<img src="https://img.shields.io/badge/platform-Flutter-7A5BC4?style=flat-square&logo=flutter&logoColor=white" alt="badge">
<img src="https://img.shields.io/badge/runs-100%25_offline-2A1E3D?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/liveness-passive-C0541A?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/by-FaceOnLive-EC8A3A?style=flat-square" alt="badge">
</p>

On-device **face recognition SDK for Flutter (Android & iOS)** with passive **liveness detection (anti-spoofing)**, 1:1 face matching and 1:N face identification. Everything runs offline on the phone: no images or biometric data leave the device.

| | |
| --- | --- |
| **Platform** | Flutter (Android & iOS) |
| **Integration** | Dart plugin |
| **Deployment** | On-device — runs inside your app, no backend needed |
| **Website** | [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) |

### Highlights

- **Passive liveness detection** — one capture, no blinks or head turns; rejects photo, screen-replay and mask attacks
- **Face recognition** — detection, 1:1 matching and 1:N identification against your own enrolled people
- **Private by design** — offline, no cloud calls; biometric data stays on your device or server
- **Production licensing** — license keys bound to your app id or machine code

### Use cases

eKYC and customer onboarding · access control and face attendance · visitor and workforce check-in · fraud prevention · presentation-attack detection.
<!-- faceonlive-overview:end -->

<!-- faceonlive-seo:start -->
## Face recognition & liveness on Flutter: FAQ

**What is a face recognition SDK for Flutter?**
A library you embed to detect faces, match two faces (1:1) and identify people against enrolled faces (1:N). This SDK also includes passive liveness detection to reject printed photos, screen replays and masks, and it runs on the device with no cloud calls.

**How does liveness detection stop spoofing in an eKYC flow?**
Run it on the selfie before you trust the face match. Combine it with a check that the ID document is genuine, and keep a manual review path for borderline scores.

**Does it work offline? Where does biometric data go?**
It works offline. Images and biometric data stay on the device; nothing is sent to FaceOnLive.

**Can I use it for face attendance, access control or customer identification?**
Yes. Enrol people once, then identify them against the gallery (1:N), or match a selfie to a single ID portrait (1:1) for eKYC.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter). License keys are bound to your Android `applicationId` and iOS bundle identifier.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| ID card, passport & driver license OCR (with document liveness) (Flutter) | [ID-Card-Passport-Recognition-SDK-Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) |
| Face attendance system (open source) | [face-attendance-system](https://github.com/FaceOnLive/face-attendance-system) |
| Face access control (open source) | [face-access-control](https://github.com/FaceOnLive/face-access-control) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Flutter docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter#fr-flutter) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter).

<!-- faceonlive-seo:end -->


Jump: [Quick start](#quick-start) · [Features](#features) · [Get the runtimes](#get-the-runtimes) · [Run the demo](#run-the-demo) · [SDK License](#sdk-license) · [Setup on your own app](#setup-on-your-own-app) · [About SDK](#about-sdk)

## Quick start

- [ ] Open the `Face-Recognition-SDK-Flutter` folder
- [ ] Place the native runtimes — [Get the runtimes](#get-the-runtimes)
- [ ] `python run_android.py` (or `python run_ios.py` on macOS) with a **physical** phone plugged in
- [ ] The demo ships with license keys for `com.facesdk.facerecognitionsdk` (Android) and `com.facesdk.facerecognition.app` (iOS)

That is the whole setup. The scripts do the rest: `flutter pub get` in the plugin and the example,
`pod install` on macOS, the build, and the install onto the phone. They need Flutter 3.22+ and the
Android SDK (plus Xcode 15+ on macOS) on PATH, and stop with a named hint if anything is missing.

## Features

The repository contains the Flutter plugin (`face_recognition_sdk`), its Android and iOS bridges, and an example app built on that plugin.

| Feature | API |
| ------- | --- |
| **1:N identification** on a live camera feed | `startVideoWorker` · `syncVideoWorkerDatabase` · `applyLiveFrame` |
| Face detection (bounding box, landmarks, pose, attributes) | `faceDetection` |
| Passive liveness (anti-spoofing) | `faceDetection` with liveness, live `VideoWorker` events |
| Face image quality | `quality` |
| Face template extraction and similarity | `templateExtraction` · `similarity` |
| Face crop for enrollment | `cropFace` |
| License and engine lifecycle | `getMachineCode` · `setActivation` · `init` · `getLicenseStatus` |

## Before you start

| Step | What you need |
| ---- | ------------- |
| 1 | Flutter 3.19+, and a mobile toolchain (Android Studio, and Xcode 15+ on macOS) |
| 2 | The Android AAR and the iOS frameworks — see [Get the runtimes](#get-the-runtimes) |
| 3 | A **physical** phone. Emulators and the simulator have no usable camera for liveness |
| 4 | A license key for your ids (see [How to get a key](#how-to-get-a-key)). The demo already has keys for the ids above |

### System requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| Android | `minSdk 24`, `arm64-v8a` | Android 10 or newer |
| iOS | 15.0, arm64 device | iPhone 11 or newer |
| Flutter | 3.19 | Latest stable |
| RAM (device) | 4 GB | 6 GB or more |

## Get the runtimes

This copy already contains the runtimes under `ios/Frameworks/` and `example/android/libfacesdk/`. If you start without them, take the Android AAR and the iOS frameworks from the same FaceOnLive release — both platforms use the same engine.

### Android — `facerecognitionsdk.aar`

| Where | Path |
| ----- | ---- |
| The plugin | `android/libs/facerecognitionsdk.aar` |
| The example app | `example/android/libfacesdk/facerecognitionsdk.aar` |

`dart run tool/bootstrap.dart` wires the example module for you once the file is in place.

### iOS — frameworks

Place them in `ios/Frameworks/`, device arm64 only:

```text
ios/Frameworks/
├── facerecognitionsdk.framework
├── FaceSDKCoreXX.xcframework
├── FaceSDKKit.xcframework
└── FaceDetect.xcframework
```

Then `cd example/ios && pod install`.

## Run the demo

```bash
python run_android.py     # downloads Releases assets if missing; or: python run_ios.py on macOS
```

The runner fetches packages, runs `pod install` on macOS, builds and installs the app. By hand:

```bash
flutter pub get
cd example && flutter pub get && flutter run
```

`dart run tool/bootstrap.dart` from the repository root is a setup check: it fetches packages and
reports any runtime file that is still missing.

Keep the demo ids so the included license activates:

| Platform | Id |
| -------- | -- |
| Android `applicationId` | `com.facesdk.facerecognitionsdk` |
| iOS bundle id | `com.facesdk.facerecognition.app` |

The example app has five tabs:

| Tab | What it shows |
| --- | ------------- |
| **Identity** | Live 1:N against everyone enrolled, with liveness, then a ranked result |
| **People** | Enroll from photos or the capture coach, search, edit, delete |
| **Attribute** | Every face in a photo: liveness, quality, pose, expression, age, gender, landmarks |
| **Liveness** | Live anti-spoofing check on the camera feed |
| **Settings** | Match, liveness, and pose thresholds; license status |

## SDK License

The demo runs as it is: a FaceOnLive key for `com.facesdk.facerecognitionsdk` (Android) and `com.facesdk.facerecognition.app` (iOS) is already in the code. Licenses are **offline** — once activated, nothing phones home — and each one is bound to your `applicationId` and bundle identifier, so your own app needs its own key.

### Set your SDK license

| What | File | What to find |
| ---- | ---- | ------------ |
| The keys | [`example/lib/core/constants/license.dart`](example/lib/core/constants/license.dart) | `androidLicense`, `iosLicense` |
| Where they are used | [`example/lib/shell/app.dart`](example/lib/shell/app.dart) | `_engine.start(demoLicense())` |
| The ids they are bound to | [`example/lib/core/constants/license.dart`](example/lib/core/constants/license.dart) | `androidApplicationId`, `iosBundleId` |

Find this, and put your key in place of the demo one:

```dart
const androidLicense =
    '<YOUR_LICENSE_KEY>';
```

Rebuild the native app — a hot reload is not enough, because activation happens once at start-up. `demoLicense()` picks the Android or iOS key at runtime, so set both.

### How to get a key

Request a key for the id you will ship from FaceOnLive. If we ask for a machine code, `getMachineCode()` returns it. After activation, `getLicenseStatus()` reports what the key unlocks.

### License capabilities (Recognition + Liveness)

| Capability | Meaning |
| ---------- | ------- |
| **Recognition** | Detection, attributes, quality, templates, 1:1 similarity, and 1:N identification |
| **Liveness** | Passive anti-spoofing on camera frames and stills |

## Setup on your own app

You integrate from **this repository** — there is no pub.dev package, and no package-server dependency to add.

1. Place this repository next to your app (for example `../Face-Recognition-SDK-Flutter`).

2. Add it as a **path** dependency in your `pubspec.yaml`:

   ```yaml
   dependencies:
     face_recognition_sdk:
       path: ../Face-Recognition-SDK-Flutter
   ```

   Then `flutter pub get`.

3. Copy the native runtimes — [Get the runtimes](#get-the-runtimes):

   | Platform | What to do |
   | -------- | ---------- |
   | Android | Copy `example/android/libfacesdk/` into **your app** at `android/libfacesdk/`, put `facerecognitionsdk.aar` there, and add `include(":libfacesdk")` to `settings.gradle(.kts)`. Do not add the AAR with `implementation(files(…))` inside the plugin — AGP fails `bundleDebugAar`. |
   | iOS | Put the frameworks in the plugin's `ios/Frameworks/`, then `pod install` in your app's `ios/` |

4. Set **your** `applicationId` / bundle id, and request a license for those ids.
5. Add camera and photo permissions (see the example's `AndroidManifest.xml` and `Info.plist`).

You do **not** need the `example/` app or its person database. Full wiring and result JSON: see the Android and iOS SDK READMEs.

## About SDK

Activate once at start-up, then call the engine. `sdkSuccess` (`0`) means success.

**1. Activate and initialize**

```dart
import 'package:face_recognition_sdk/face_recognition_sdk.dart';

Future<void> activate() async {
  final machine = await getMachineCode();        // send this when you request a key
  final act = await setActivation('…');      // bound to YOUR applicationId / bundle id
  if (act != sdkSuccess) throw StateError(await lastLicenseError());

  final code = await init();
  if (code != sdkSuccess) throw StateError('init failed: $code');

  final status = await getLicenseStatus();
}
```

**2. Read a face, and enroll it**

```dart
final faces = await faceDetection(imagePath);
if (faces.length == 1) {
  final template = await templateExtraction(imagePath, faces.first);
  final crop = await cropFace(imagePath, faces.first);
  // store the template and the crop in YOUR database
}

final score = await similarity(templateA, templateB);   // 1:1
```

**3. Live 1:N identification**

```dart
await startVideoWorker(const VideoWorkerConfig(matchThreshold: 0.67));
await syncVideoWorkerDatabase(templates);
// feed camera frames with applyLiveFrame(...)
await stopVideoWorker();
```

**4. Status codes**

| Code | Constant | Meaning |
| ---- | -------- | ------- |
| 0 | `sdkSuccess` | Activate / init OK |
| 1 | `sdkLicenseInvalid` | Invalid license |
| 2 | `sdkLicenseExpired` | Expired license |
| 3 | `sdkNotActivated` | Not activated |

Thresholds (match, liveness, pose, eye-close) are parameters you pass from Dart, so you can tune them for your product. The example's Settings tab shows the defaults the native apps use.

<!-- faceonlive-footer:start -->
---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | [Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) · [.NET](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows-DotNet) |
| **Face Liveness Detection (anti-spoofing)** | [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS) · [Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| **ID Card, Passport & Driver License** | [Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| **ID Document Liveness** | [Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| **DeepFake Detection** | [Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| **AI agents & MCP** | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) |

**Website** [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Flutter) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** [contact@faceonlive.com](mailto:contact@faceonlive.com) · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
<!-- faceonlive-footer:end -->
