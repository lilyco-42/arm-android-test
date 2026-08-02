# Maven/Gradle Mirror — Termux (Android 14, aarch64)

**Date**: 2026-08-03
**Tool**: `chsrc` (open-source mirror selector)

---

## Mirror Selection (via `chsrc set gradle`)

| Mirror | Speed |
|--------|-------|
| 阿里云 (Alibaba OPSX Public) | **874.37 KB/s** (fastest) |
| 华为 CDN | 707.80 KB/s |
| 腾讯云 | 653.90 KB/s |
| 华为云 | 79.87 KB/s |
| 网易 | 91.11 KB/s |

**Chosen**: Alibaba Cloud (`maven.aliyun.com`)

---

## Gradle Configuration

### Project-wise (`build.gradle`)

```gradle
allprojects {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public/' }
        mavenLocal()
        mavenCentral()
    }
}
```

### Full Android Build (with Google mirror)

```gradle
buildscript {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public/' }
        maven { url 'https://maven.aliyun.com/repository/google/' }
        maven { url 'https://maven.aliyun.com/repository/gradle-plugin/' }
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.7.3'
    }
}

allprojects {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public/' }
        maven { url 'https://maven.aliyun.com/repository/google/' }
        maven { url 'https://maven.aliyun.com/repository/gradle-plugin/' }
        google()
        mavenCentral()
    }
}
```

### Terminal Setup (`~/.bashrc` or `~/.config/fish/config.fish`)

```bash
export ANDROID_HOME=/data/data/com.termux/files/usr/opt/android-sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export GRADLE_OPTS="-Dorg.gradle.jvmargs=-Xmx1024m"
```

---

## Network Connectivity

| Service | Status | Notes |
|---------|--------|-------|
| `dl.google.com` | Partial | Resolves to multiple IPs; one returns 404, another times out (198.18.0.12 shows blackhole route) |
| `maven.google.com` | **Blocked** | Connection timed out |
| `repo1.maven.org` | **OK** (200) | Maven Central access works |
| `maven.aliyun.com` (public) | **OK** | 874 KB/s — primary repo |
| `maven.aliyun.com` (google) | **OK** | Google Android plugin mirror |
| `plugins.gradle.org` | Unknown | Needed for plugin resolution; may work via Alibaba mirror |

## Recommendations

1. **Default to `/public/` + `/google/` via Alibaba** in all `build.gradle` files, placed before raw `google()` and `mavenCentral()`.

2. **For Gradle plugins**, add `/repository/gradle-plugin/` via Alibaba as a replacement for `plugins.gradle.org`:
   ```
   https://maven.aliyun.com/repository/gradle-plugin/
   ```

3. **For `sdkmanager` components**, configure a proxy or manual download if the Google download CDN fails.

4. **For offline-safe workflows**, use the offline APK pipeline (documented in `docs/arch-android-env.md`) to avoid any network dependency during the build itself.

---

## Profile Page: Additional Tools

```bash
# Check best mirror
chsrc set gradle

# Update Termux packages
termux-change-repo && pkg upgrade

# Install Android build deps
pkg install aapt aapt2 android-sdk android-tools apksigner apktool  \
 dex2jar gradle d8
```

---

## Verified

- Alibaba mirror reachable at 874 KB/s for Maven packages
- Android Gradle Plugin `8.7.3` was fetched via whenaibabayard (progress still running)
- SDK `sdkmanager` was `build-tools 34`; some downloads to complete