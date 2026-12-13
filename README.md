# HTT Flutter app

The High Tech Target phone app discovers and connects to ESP32 targets over Bluetooth Low Energy (BLE). The app runs the games, sends LED commands to the targets, and uses hit notifications and reaction times to score play. The targets run the companion [HTT ESP32 firmware](https://github.com/davidswygart/HTT_ESP32).

## Run on Android

Install the Flutter SDK and Android development tools. The dependency lockfile on this branch requires Flutter 3.47.0 or newer, and `pubspec.yaml` requires Dart 3.14.3 or newer within Dart 3.x. The Android project compiles against SDK 37.

Connect a physical Android phone with USB debugging enabled, then run these commands from the repository root:

```sh
flutter doctor
flutter pub get
flutter devices
flutter run
```

## Connect and play

1. Power on the targets. Use firmware that matches their board revision.
2. Open the app, allow the requested permissions, and select **Scan for targets** on the home screen if needed. The app requests Bluetooth scan and connect permissions on Android 12 and later, and location permission on earlier Android versions.
3. Open **Advanced settings** to flash the LEDs, check hit detection, or adjust the hit threshold and refractory period. The refractory period is the interval after a hit during which the target suppresses another hit notification.
4. Select **Play Game** to choose a game and configure a round.

## Source layout

- [lib/main.dart](lib/main.dart) is the app entry point.
- [lib/pages/](lib/pages/) contains the target connection screens, game settings, gameplay, and scoreboards.
- [lib/bluetooth/](lib/bluetooth/) handles target discovery, connections, LED writes, and incoming hit notifications.
- [assets/](assets/) contains the audio and images bundled with the app.

Run `flutter analyze` for static analysis. Check discovery, LED commands, and hit notifications on a physical Android phone with a powered target.
