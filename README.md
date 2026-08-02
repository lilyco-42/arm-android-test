# arm-android-test

Android development environment verified and documented for **ARM64** — running inside **Termux** on Android 14, using **OpenJDK 21**.

## What this repo contains

**Two Markdown reports** from a real end-to-end test:

### 1. `ANDROID-DEV-ENV.md` — Android Dev Environment Test Report

Full toolchain inventory (JDK, Gradle, ADB, aapt2, d8, apksigner, NDK) and a **verified offline APK build pipeline**: javac → d8 → aapt2 → zipalign → apksigner → adb install.

Key findings:
- All on-device tools confirmed working — offline build to emulator install succeeds without network
- JDK 21 compiles API 36 targets correctly using `--release 17`
- APK signs with v1/v2/v3 schemes, verified by apksigner
- Installed to emulator-5554 and launched successfully

### 2. `GRADLE-MIRROR.md` — Maven/Gradle mirror config

`chsrc set gradle` benchmark and mirror setup:

| Mirror | Speed |
|--------|-------|
| Alibaba (Aliyun) | 874 KB/s | ← selected
| Huawei CDN | 708 KB/s |
| Tencent | 654 KB/s |
| Huawei | 80 KB/s |
| NetEase | 91 KB/s |

Includes complete `build.gradle` configuration with Alibaba mirrors for `public`, `google`, and `gradle-plugin` repos.

##  Files

```
.
|-- ANDROID-DEV-ENV.md
|-- GRADLE-MIRROR.md
`-- README.md
```

##  Quick sniff test (offline APK build)

```bash
export ANDROID_HOME=/data/data/com.termux/files/usr/opt/android-sdk

# 1. Compile
javac --release 17 \
  -classpath $ANDROID_HOME/platforms/android-36/android.jar \
  src/Main.java -d build/classes

# 2. Dex
$ANDROID_HOME/build-tools/36.1.0/d8 \
  --lib $ANDROID_HOME/platforms/android-36/android.jar \
  build/classes/Main.class --output build/

# 3. Link + sign + install (see full pipeline in ANDROID-DEV-ENV.md)
```

##  Environment

- **Platform:** Android 14 (Termux 0.118.3)
- **Arch:** aarch64
- **JDK:** OpenJDK 21.0.12
- **Gradle:** 9.6.1
- **Android,NDK:** 36.0.0 / NDK 29.0.14206865

---

_Tested and **working** as of 2026-08-03._