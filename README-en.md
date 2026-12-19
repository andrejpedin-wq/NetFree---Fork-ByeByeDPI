# NetFree for Android

**NetFree** is a fork of the open-source [ByeByeDPI for Android](https://github.com/romanvht/ByeByeDPI) app (version 1.8.2), released under GPL-3.0. Like the original, it runs ByeDPI locally and routes traffic through it using Android's VPN mode; nothing is sent to remote servers.

[Русская версия](README.md)

**Download APK:** [Releases → 1.4.4](https://github.com/andrejpedin-wq/NetFree---Fork-ByeByeDPI/releases) (Android 5.0+, `armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`).

## Changes compared to ByeByeDPI 1.8.2

- App name **NetFree**, its own package id `com.buddyapps.netfree`, and its own icon.
- **Redesigned main screen:** gradient hero backdrop, 160 dp round power button with a decorative ring, larger status and proxy address, current-strategy chip, 2×2 grid of tile buttons (Editor, Settings, Testing, Lists) with 20 dp corners and a thin stroke.
- **Emerald palette** (teal / emerald) for light and dark themes, including Android 12+ Material You: `ThemeOverlay.NetFree` is applied and dynamic colors are disabled (`isMaterial3DynamicColorApplied = false`), with explicit color values.
- **Animations:**
  - tapping the power button — the card pulses (scale 1.0 → 0.92, 110 ms, reverse) and the icon spins 360° (650 ms);
  - connected — the card "breathes" (scale 1.0 ↔ 1.035, 1400 ms, infinite, AccelerateDecelerate);
  - disconnected — a short "settle" pulse (1.0 → 0.94, 160 ms, reverse).
- Updated list and test-result cards (20 dp corners, thin outline, refined text colors).
- UI strings: mentions of ByeByeDPI replaced with NetFree / "DPI bypass".

VPN, strategy and testing logic is unchanged. Native parts — [byedpi](https://github.com/hufrea/byedpi) and [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) — are vendored in the repository (pinned to the upstream ByeByeDPI v.1.8.2 revisions) and built with the NDK.

## Build layout (native components)

The layout matches upstream ByeByeDPI v.1.8.2 and is intentionally unchanged:

- `app/src/main/cpp/` — **CMake** builds `libbyedpi` from the vendored `byedpi` sources (`externalNativeBuild` in `app/build.gradle.kts`, entry point `app/src/main/cpp/CMakeLists.txt`).
- `app/src/main/jni/hev-socks5-tunnel/` — **ndk-build** builds `libhev-socks5-tunnel` (the `runNdkBuild` task in `app/build.gradle.kts`, `APP_BUILD_SCRIPT=src/main/jni/Android.mk`, `NDK_APPLICATION_MK=src/main/jni/Application.mk`). Vendored deps inside: `src/core` (hev-socks5-core), `third-part/{hev-task-system,lwip,yaml}`.
- `jni/Application.mk` sets `APP_CFLAGS` with `PKGNAME=io/github/romanvht/byedpi/core` (as in upstream) — this is expected and does not require a separate `jni/byedpi` directory.

## Building with Gradle

Requirements:

- JDK 17;
- Android SDK Platform 36 and Build-Tools 36.0.0;
- NDK (side by side) and CMake 3.22.1 — easiest via Android Studio (SDK Manager → SDK Tools) or `sdkmanager`.

```bash
git clone https://github.com/andrejpedin-wq/NetFree---Fork-ByeByeDPI.git
cd NetFree---Fork-ByeByeDPI

echo "sdk.dir=/path/to/Android/Sdk" > local.properties

./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # release APK (signing required)
```

Outputs go to `app/build/outputs/apk/debug/` and `app/build/outputs/apk/release/`.

> Note: builds were verified up to the Kotlin/dex stage on a minimal Linux host; the native part (byedpi + hev-socks5-tunnel via NDK/CMake) needs a regular x86_64 Linux/macOS/Windows machine or CI. To sign a release build, add a `signingConfigs { create("release") { ... } }` block in `app/build.gradle.kts` and point `buildTypes.release.signingConfig` at it (see README.md for a sample).

## License

GPL-3.0 — see [LICENSE](LICENSE). Based on ByeByeDPI for Android © romanvht and contributors; native components keep their own licenses (byedpi — MIT, hev-socks5-tunnel — GPL-3.0).
