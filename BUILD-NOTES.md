# arrabli — build notes (for the next task agent)

- Repo: https://github.com/amtv-player/arrabli (public). Release asset name: `arrabli.apk`.
- Download URL inside the app: https://github.com/amtv-player/arrabli/releases/latest/download/arrabli.apk
- Update check inside the app: GitHub API `/repos/amtv-player/arrabli/releases/latest`, compared to `BuildConfig.VERSION_NAME`.
- Versions shipped: v1.0.0 (region mode), v1.1.0 (full-screen mode), v1.2.0 (camera-on-TV mode).

## How to ship a new version
1. Bump `versionCode` and `versionName` in `app/build.gradle`.
2. Build the source zip named `arrabli-<version>.zip`:
   `cd /tmp/tc/app && rm -rf app/build build .gradle local.properties && zip -qr /downloads/arrabli-<version>.zip . -x '*.apk' -x '*/build/*'`
3. Upload it to the repo root with the GitHub web upload (limit 25 MiB — the APK itself is ~49 MiB, which is why only the source zip is committed).
4. The CI workflow takes `arrabli-[0-9]*.zip` with the highest version, builds it and publishes release `v<versionName>`.
   GitHub's upload page renames a file to `name (2).zip` if a file of that name already exists — versioned names avoid that.

## Build environment
- JDK 17 (Temurin), Gradle 8.7, AGP 8.5.2, compileSdk/targetSdk 34, minSdk 24.
- ML Kit text-recognition 16.0.1 (bundled) + translate 17.0.3, CameraX 1.3.4, androidx.activity 1.8.2.
- Signing: `app/arrabli.jks`, alias `arrabli`, store/key password `arrabli2026`. Must stay identical across versions or Android refuses the update.
- The `/workspace` mount silently drops some files during a large `unzip`; extract toolchains into /tmp.

## Modes
- Mode 0 (default): reads only the user-chosen subtitle box, one translation, one overlay line. Fastest.
- Mode 1: full-screen OCR, groups ML Kit text blocks, translates up to 4/8/12 blocks (density setting), draws each Arabic block over its English position with a non-touchable full-screen overlay. Default refresh 1.8 s.
- Mode 2: camera mode — `CameraTranslateActivity` (CameraX). Live preview, region picker over the preview (Prefs `cl/ct/cr/cb`), ImageAnalysis RGBA 1280x720 every 1.2 s, OCR → translate → big text at the bottom. Stabilisation: a reading is skipped when identical or >88% similar (Levenshtein) to the last one. Font 16–64 sp.

## Dependency note
CameraX pulls kotlin-stdlib-jdk7/jdk8 1.6.21 which clashes with kotlin-stdlib 1.8.22 (duplicate classes). Fixed with `constraints { kotlin-stdlib-jdk7/jdk8:1.8.22 }` in app/build.gradle.

## Untested
Nothing has been run on a device or emulator yet (no emulator available here). Compiled, signed, dex-verified and structurally installable; first real test is the user's Redmi 13.
