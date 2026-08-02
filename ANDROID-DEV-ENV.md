# Android Dev Environment — Termux (Android 14, aarch64)

**Date**: 2026-08-03
**System**: Termux 0.118.3, Linux 6.1.118, aarch64

---

## Toolchain Summary

| Tool | Version | Status | Notes |
|------|---------|--------|-------|
| JDK (java/javac) | OpenJDK 21.0.12 | OK | `--release 17` works for Android API |
| Gradle | 9.6.1 | OK | Kotlin 2.3.21, Groovy 4.0.32 |
| ADB | 35.0.2 | OK | Emulator detected |
| Android SDK | 36.0.0 | OK | platform android-36, build-tools 36.1.0 |
| NDK | 29.0.14206865 | OK | Included with SDK |
| aapt2 | 16.0.0-4 | OK | Termux package |
| d8 | SDK 36.1.0 | OK | Located at `build-tools/36.1.0/d8` |
| zipalign | bundled | OK | |
| apksigner | 37.0.0 | OK | Standalone Termux package |
| keytool | JDK 21 | OK | Debug keystore at `~/.android/debug.keystore` |
| apktool | 3.0.3 | OK | |
| dex2jar | 2.4-1 | OK | |

## SDK Layout

```
ANDROID_HOME=/data/data/com.termux/files/usr/opt/android-sdk
├── build-tools/
│   ├── 34.0.0/       (downloading via sdkmanager)
│   └── 36.1.0/
│       ├── d8
│       ├── aapt2  (same as standalone)
│       └── lib/d8.jar
├── cmdline-tools/bin/
│   └── sdkmanager
├── cmake/
├── ndk/29.0.14206865/
├── platform-tools/
├── platforms/android-36/
│   └── android.jar
└── licenses/
```

Standard env vars:

```bash
export ANDROID_HOME=/data/data/com.termux/files/usr/opt/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
```

---

## Offline APK Build Pipeline

Build an APK with zero network dependency using only on-device tools:

```bash
# 1. Compile Java
javac --release 17 \
  -classpath $ANDROID_HOME/platforms/android-36/android.jar \
  -processorpath /dev/null \
  src/com/test/Main.java -d build/classes

# 2. Dex to DEX
$ANDROID_HOME/build-tools/36.1.0/d8 \
  --lib $ANDROID_HOME/platforms/android-36/android.jar \
  build/classes/com/test/Main.class \
  --output build/

# 3. Package with aapt2
aapt2 link \
  -I $ANDROID_HOME/platforms/android-36/android.jar \
  --manifest AndroidManifest.xml \
  --java build/gen \
  -o build/app.unaligned.apk \
  --auto-add-overlay

# 4. Add classes.dex to APK
cp build/classes.dex .
zip -r build/app.unaligned.apk classes.dex

# 5. Align
zipalign -p 4 build/app.unaligned.apk build/app.aligned.apk

# 6. Sign (generate debug key if needed)
apksigner sign \
  --ks ~/.android/debug.keystore \
#   --ks-pass pass:android \
#   --ks-key-alias androiddebugkey \
#   --key-pass pass:android \
#   --min-sdk 21 \
  build/app.aligned.apk

# 7. Install
adb install -r build/app.aligned.apk
```

## Verified Results

- [x] Java compile `javac --release 17`
- [x] DEX conversion `classes.dex` produced
- [x] aapt2 APK packaging
- [x] Alignment (`zipalign`)
- [x] APK signing: **v1, v2, v3 all verified**
- [x] Install to emulator via ADB (inc install, 523ms)
- [x] App launch (`am start`, confirmed)

---

## Known Gaps

- **Network Gradle plugin download**: Android Gradle Plugin (`com.android.tools.build:gradle`) requires download from Google Maven, which is unreliable in this environment
- **Sdkmanager is slow**: initial SDK component downloads may timeout
- **Google Maven mirror** resolves different IPs per-call; some unreachable, others 15ms pingam