# Genius Mobile updates

Public online-update channel for Genius Mobile Android.

- `update.json` is the version manifest checked by the app.
- `Genius.apk` is the current signed Android release.
- The app verifies the SHA-256 in `update.json` before opening Android's installer.
- Shorebird Code Push will be added after its free account is created; Dart-only patches can then ship without reinstalling, while native changes still need a new APK.
