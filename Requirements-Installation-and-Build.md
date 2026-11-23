# Requirements, Installation and Build

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 3 of 10 · *What you need to run, build and verify Sentinel*

---

## Abstract

This chapter answers the practical question *"what do I need?"* for three kinds of reader: an end user who wants to run Sentinel, a developer who wants to build it, and a contributor who wants to test it. It lists platform requirements, explains every declared permission and why it exists, documents the toolchain pinned by the build files, and walks through installation, first-run configuration, an unsigned debug build and a signed release build. Each step is tied to the behaviour visible in the source code, so the instructions can be checked rather than trusted.

**Keywords:** requirements, Android 8.0, API 26, permissions, Gradle, Jetpack Compose, installation, signed release.

---

## 3.1 Requirements at a glance

### Figure 3.1: What do I need? (decision flow)

```mermaid
flowchart TD
    Start(["I want Sentinel"]) --> Q1{"What do I want to do?"}
    Q1 -->|"Use it on my phone"| U1{"Android 8.0 or newer?"}
    Q1 -->|"Build it myself"| B1["JDK 17 + Android Studio<br/>or Android SDK + Gradle"]
    Q1 -->|"Test or contribute"| T1["Real device recommended<br/>plus the manual test plan"]

    U1 -->|"No"| X["Not supported<br/>(API 26 is the minimum)"]
    U1 -->|"Yes"| U2{"Android 13 or newer?"}
    U2 -->|"Yes"| U3["Allow notifications<br/>when asked"]
    U2 -->|"No"| U4["No notification prompt needed"]
    U3 --> U5["Switch Monitoring on"]
    U4 --> U5
    U5 --> U6{"Want app attribution?"}
    U6 -->|"Yes"| U7["Grant Usage access<br/>(optional special permission)"]
    U6 -->|"No"| U8["Events show App unknown"]
    U7 --> U9["Exclude Sentinel from<br/>battery optimization"]
    U8 --> U9
    U9 --> Done(["Ready"])
    B1 --> Done
    T1 --> Done
```

---

## 3.2 End-user requirements

| Requirement | Level | Notes |
|---|---|---|
| Android 8.0 or newer (API 26) | **Required** | `minSdk = 26` |
| Notification permission | Required on Android 13+ | Requested on first launch; without it the monitoring notification and alerts may not be shown |
| Monitoring switched on | **Required** | Off by default; the service only runs when you enable it |
| Usage access | Optional | Enables the "Probably: app" label. Without it events show *App unknown* |
| Battery-optimization exemption | Strongly recommended | Some manufacturers aggressively stop background apps, and events during such gaps are lost |
| Internet connection | **Not needed and not possible** | The app declares no `INTERNET` permission |
| Root, Shizuku, Google services | **Not needed** | Public APIs only; no Google-specific blobs in the APK |

### Behaviour that depends on the Android version

The code branches on the platform version in exactly three places.

| Android version | Behaviour in Sentinel |
|---|---|
| 8.0 to 12 | Foreground service started with no explicit type; no notification prompt |
| 13 (API 33) and newer | Asks for `POST_NOTIFICATIONS` at first launch |
| 14 (API 34) and newer | Foreground service started with the `specialUse` type |
| 10 (API 29) and newer | Usage access is checked with `unsafeCheckOpNoThrow`; older versions use the deprecated variant |
| 13 (API 33) and newer | Installed-package scan uses `PackageInfoFlags`; older versions use the legacy call |

---

## 3.3 Permissions explained

Six permissions are declared in the manifest. One of them is optional, and one has a distribution consequence.

| Permission | Required? | Why it exists | What it does **not** allow |
|---|---|---|---|
| `FOREGROUND_SERVICE` | Yes | Keep monitoring alive in the background | Does not give access to any sensor |
| `FOREGROUND_SERVICE_SPECIAL_USE` | Yes | Declares the service type (`privacy_monitoring_camera_microphone`) | Does not give access to any sensor |
| `POST_NOTIFICATIONS` | Yes (Android 13+) | Show the monitoring notification and alerts | Nothing beyond notifications |
| `RECEIVE_BOOT_COMPLETED` | Yes | Resume monitoring after reboot if you enabled it | Does not start anything you did not enable |
| `PACKAGE_USAGE_STATS` | **Optional**, user-granted | Guess which app was in the foreground | Does not reveal who used the sensor; no content access |
| `QUERY_ALL_PACKAGES` | Yes (for the audit) | List which installed apps can use the camera or microphone | Does not read app data. Play Store distribution would need a policy justification; GitHub and F-Droid do not |

Notably **absent**: `CAMERA`, `RECORD_AUDIO` and `INTERNET`. Sentinel never opens the sensors and cannot open a network socket.

### Figure 3.2: Permissions grouped by purpose

```mermaid
pie showData title "Six declared permissions grouped by purpose"
    "Keep monitoring running (service x2, boot)" : 3
    "Show notifications" : 1
    "App attribution (optional)" : 1
    "Permission audit" : 1
```

---

## 3.3.1 First-run setup

### Figure 3.3: First launch, step by step

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Sentinel UI
    participant OS as Android
    participant S as MonitorService
    U->>A: Opens the app
    A->>OS: Is POST_NOTIFICATIONS granted? (Android 13+)
    OS-->>A: No
    A->>U: System permission dialog
    U->>OS: Allows notifications
    U->>A: Switches Monitoring on
    A->>A: Prefs.setMonitoringEnabled(true)
    A->>OS: startForegroundService(MonitorService)
    OS->>S: onCreate then onStartCommand
    S->>OS: startForeground (ongoing notification)
    S->>OS: registerAvailabilityCallback and registerAudioRecordingCallback
    S-->>U: Notification: Sentinel is watching the camera and microphone
    opt Optional attribution
        U->>A: Settings tab, Grant
        A->>OS: Opens Usage access settings
        U->>OS: Enables access for Sentinel
    end
```

---

## 3.4 Developer requirements

The build files pin the following toolchain.

| Component | Version / value | Source |
|---|---|---|
| JDK | 17 | `compileOptions`, `jvmTarget`, CI |
| Android Gradle Plugin | 8.6.1 | root `build.gradle.kts` |
| Kotlin and Compose compiler plugin | 2.0.20 | root `build.gradle.kts` |
| Gradle (CI) | 8.9 | `.github/workflows/build.yml` |
| `compileSdk` / `targetSdk` / `minSdk` | 35 / 35 / 26 | `app/build.gradle.kts` |
| Compose BOM | 2024.09.00 | `app/build.gradle.kts` |
| AndroidX Core KTX | 1.13.1 | `app/build.gradle.kts` |
| AndroidX Activity Compose | 1.9.2 | `app/build.gradle.kts` |
| AndroidX Lifecycle Runtime KTX | 2.8.6 | `app/build.gradle.kts` |
| IDE | Android Studio Ladybug or newer | `CONTRIBUTING.md` |

The repository does not ship the Gradle wrapper. Android Studio creates it for you, and you may commit it with `gradle wrapper`.

### Figure 3.4: Build dependency graph

```mermaid
flowchart BT
    subgraph Plugins["Gradle plugins (root build)"]
        AGP["Android Gradle Plugin 8.6.1"]
        KT["Kotlin Android 2.0.20"]
        KC["Kotlin Compose compiler 2.0.20"]
    end
    subgraph Libs["Runtime libraries (app module)"]
        BOM["Compose BOM 2024.09.00"]
        CUI["compose.ui"]
        CM3["compose.material3"]
        CORE["core-ktx 1.13.1"]
        ACT["activity-compose 1.9.2"]
        LC["lifecycle-runtime-ktx 2.8.6"]
    end
    APP["app module<br/>org.privacysentinel.app"]
    BOM --> CUI
    BOM --> CM3
    CUI --> APP
    CM3 --> APP
    CORE --> APP
    ACT --> APP
    LC --> APP
    AGP --> APP
    KT --> APP
    KC --> APP
    REPO["Repositories:<br/>google() and mavenCentral()<br/>(FAIL_ON_PROJECT_REPOS)"] -.-> Libs
```

All libraries are AndroidX, Jetpack Compose or Kotlin components under the Apache License 2.0. The build also sets `dependenciesInfo.includeInApk = false` so that no Google-specific dependency metadata blob is embedded in the APK.

---

## 3.5 Installing a ready-made APK

1. Download the APK from a GitHub Release, together with `SHA256SUMS.txt`.
2. Verify the checksum (Chapter 9 explains what this does and does not prove):
   ```bash
   sha256sum -c SHA256SUMS.txt          # Linux / macOS
   Get-FileHash app-debug.apk -Algorithm SHA256   # Windows PowerShell
   ```
3. Optionally confirm the permission list:
   ```bash
   aapt dump permissions app-debug.apk   # must NOT list android.permission.INTERNET
   ```
4. Install, open, allow notifications and switch **Monitoring** on.

## 3.6 Building from source

```bash
git clone https://github.com/Ciprian-LocalPulse/privacy-sentinel.git
cd privacy-sentinel
# Open in Android Studio and press Run, or:
gradle :app:assembleDebug
```

The debug APK appears at `app/build/outputs/apk/debug/app-debug.apk`.

### Signed release build

```bash
keytool -genkeypair -v -keystore release.jks -alias sentinel \
        -keyalg RSA -keysize 4096 -validity 10000
gradle :app:assembleRelease
# then sign with apksigner (Android SDK build-tools)
```

The release build type enables code shrinking and resource shrinking (`isMinifyEnabled` and `isShrinkResources`). **Never commit your keystore**; it is already listed in `.gitignore`.

### Figure 3.5: Build outputs and their trust level

```mermaid
flowchart LR
    SRC["Source at a tagged commit"] --> D["assembleDebug"]
    SRC --> R["assembleRelease"]
    D --> DA["Debug APK<br/>(debug-signed)"]
    R --> UA["Unsigned release APK"]
    UA --> SIG["apksigner with<br/>your own keystore"]
    SIG --> RA["Signed release APK"]
    DA --> CI["Attached to GitHub Release<br/>by CI, with SHA256SUMS.txt"]
    classDef warn fill:#fff4d6,stroke:#b8860b,color:#000
    classDef ok fill:#e3f4e1,stroke:#2e8b57,color:#000
    class DA,CI warn
    class RA ok
```

> **Note on release artifacts.** In version 0.1.0 the CI release job publishes the *debug* APK it just built, plus a checksum file. A properly signed release APK is a manual step described above. This matters for anyone who wants a long-lived, update-compatible signing identity.

---

## 3.7 After installation: recommended configuration

| Setting | Where | Why |
|---|---|---|
| Monitoring | Switch at the top of the main screen | Starts the foreground service |
| Usage access | Settings tab, **Grant** | Enables the "Probably: app" label |
| Alert on every use | Settings tab, switch | Off by default; otherwise only suspicious events alert |
| Battery optimization | Android Settings, Apps, Sentinel, Battery | Reduces the risk that the OS stops the service |

---

## 3.8 Summary

Running Sentinel needs very little: an Android 8.0+ phone, the notification permission on newer versions and a switch turned on. Building it needs JDK 17 and a standard Android toolchain. Every permission is justified, none gives access to sensor content, and the absence of `INTERNET`, `CAMERA` and `RECORD_AUDIO` is itself part of the design.

---

*Previous: [2. Background and Related Work](Background-and-Related-Work) · Next: [4. System Architecture](System-Architecture)*
