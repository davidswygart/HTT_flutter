# Working on HTT_flutter

## Questions and code changes

- When the owner asks how or why code works, asks for an investigation, or asks for a proposal, inspect the relevant code and discuss the findings first. Wait for an explicit implementation request before editing code.
- Write clean, easy-to-read code. Use descriptive names and straightforward control flow. Reuse existing code where it fits, and keep the diff focused on the requested change.

## App conventions

- The Flutter app owns the game rules, settings, and scoring. The ESP32 firmware owns the target LEDs, hit detection, and reaction-time measurement.
- Keep target discovery, connection management, and BLE payload handling in `lib/bluetooth/`. Game screens should use those APIs.
- Treat BLE UUIDs, payload sizes, byte order, timing units, and LED channel order as a shared protocol. For changes that affect the protocol, check `lib/bluetooth/id.dart`, `lib/bluetooth/single_target.dart`, and the sibling `HTT_ESP32` firmware together.

## Verification

- Run `flutter analyze` after Dart changes and run any relevant tests.
- For BLE changes, check discovery, connection, LED control, and hit reporting on a physical Android phone with a target when available. Report which checks ran and which still need hardware.
