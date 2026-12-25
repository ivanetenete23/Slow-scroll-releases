# Slow Scroll releases

APK releases and update manifest for Slow Scroll, Ivan's Android app that
makes infinite scroll progressively harder instead of blocking apps.

- `update.json` - manifest the in-app updater checks on open.
- `slow-scroll-vX.Y.apk.b64` - APK base64-encoded as text (the publishing
  connector only writes UTF-8 files). The updater decodes it and verifies
  the SHA-256 from the manifest before opening the Android installer.

Latest: v0.50. Install manually once; later versions arrive through the
in-app updater (open Slow Scroll, tap Install).
