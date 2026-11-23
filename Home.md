<p align="center">
  <img src="https://raw.githubusercontent.com/Ciprian-LocalPulse/privacy-sentinel/main/docs/images/banner.png" alt="Sentinel: camera and microphone watchdog for Android" width="100%">
</p>

# Sentinel: A Transparent, Offline Watchdog for Camera and Microphone Use on Android

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**License:** MIT · **Repository:** <https://github.com/Ciprian-LocalPulse/privacy-sentinel>
**Wiki series:** Page 1 of 10 · *Overview and Abstract*

---

## Abstract

A smartphone camera and microphone are on the body, in the pocket and on the bedside table for most of the day. Android has become better at telling users when these sensors are active: there are runtime permissions, on-screen indicators and system-wide switches. Yet every one of those mechanisms is **ephemeral**. If you were not looking at the screen at the right second, nothing remains for you to inspect afterwards.

Sentinel is a free, open-source Android application that closes this gap. It listens to the camera and microphone through public Android APIs only, writes every start and stop to a private local log, flags activity that happens while the screen is off, offers a best-effort guess of which app was responsible, and lists which installed apps are allowed to use these sensors. The application declares no `INTERNET` permission, so the information it collects physically cannot leave the device through the network.

This wiki documents the project as a sequence of ten self-contained chapters. They describe the problem, the design, the detection logic, the data model, the user interface, the threat model, the privacy and verification properties, and the current state of validation. One idea runs through all of them: Sentinel is a **detector, not a shield**. It can tell you that something happened. It cannot prevent it, and it cannot see below the operating system.

**Keywords:** Android, privacy, camera, microphone, sensor monitoring, permission audit, offline application, threat model, open source, Jetpack Compose, Kotlin.

---

## 1. What Sentinel is

Sentinel is an Android application (minimum Android 8.0, API 26) written in Kotlin with Jetpack Compose. In one sentence, it tells you **when** the camera or microphone is used, **by whom** (as a best guess), and **whether it happened while your screen was off**.

It is built from five ideas:

1. **Observe, never intervene.** Sentinel registers callbacks with the operating system. It never opens the camera or microphone itself.
2. **Keep a durable record.** Each start and stop is stored in a local SQLite log, capped at 5,000 events.
3. **Highlight the unexpected.** A start event with the screen off, outside a call, is flagged *Suspicious* and raises a high-priority alert.
4. **Show who may do it.** An audit tab lists every installed app that requests camera or microphone permission and whether the permission is currently granted.
5. **Stay offline and verifiable.** No `INTERNET` permission, no analytics, no ads, no third-party SDKs. Anyone can check this with one command.

### Figure 1.1: Concept map of the project

```mermaid
mindmap
  root((Sentinel))
    Observes
      Camera start and stop
      Microphone start and stop
      Screen state at that moment
      Call state
    Records
      Private SQLite log
      5000 event cap
      Excluded from backups
    Alerts
      Suspicious flag
      Screen off rule
      Calls excluded
      Optional alert on every use
    Audits
      Apps requesting CAMERA
      Apps requesting RECORD_AUDIO
      Granted or not granted
      One tap to app settings
    Guarantees
      No INTERNET permission
      No third party SDKs
      Public APIs only
      CI gate on permissions
    Honest limits
      Detector not shield
      Blind below the OS
      Attribution is a guess
```

---

## 2. What it helps with

Sentinel is useful wherever the question is *"did something use my camera or microphone while I was not watching?"*

| Situation | How Sentinel helps | What it cannot tell you |
|---|---|---|
| You suspect an app records more than it should | The log shows each start and stop with a timestamp; the optional attribution names the probable foreground app | Whether the recording was malicious; what was recorded |
| Something happened at night or while the phone was in a pocket | Events with the screen off are flagged *Suspicious* and trigger an alert | Why it happened (a scheduled voice recorder looks the same) |
| You installed many apps and forgot what you allowed | The Apps tab lists every app with camera or microphone permission, granted or not, sorted with active holders first | How often each app actually uses the sensor |
| You want to revoke a permission quickly | Each row opens that app's system settings page | Nothing is revoked automatically |
| You want a durable history, not a momentary indicator | The log persists until you clear it, up to 5,000 events | Events from before monitoring was switched on |
| You are concerned about stalkerware | Use of the sensors through normal APIs is usually visible in the log | Anything hidden by root, system-level or hardware adversaries (see [Threat Model](Threat-Model-and-Security-Analysis)) |

### Figure 2.1: From problem to outcome

```mermaid
flowchart LR
    P["Problem:<br/>sensor use leaves no trace<br/>the user can inspect later"]
    S["Sentinel<br/>foreground service<br/>+ local log"]
    O1["Outcome 1:<br/>timestamped history"]
    O2["Outcome 2:<br/>screen-off alert"]
    O3["Outcome 3:<br/>permission review"]
    A["User action:<br/>revoke, investigate,<br/>or ignore with confidence"]
    P --> S
    S --> O1
    S --> O2
    S --> O3
    O1 --> A
    O2 --> A
    O3 --> A
    classDef problem fill:#fde2e2,stroke:#c0392b,color:#000
    classDef core fill:#e1ecf7,stroke:#2c6aa0,color:#000
    classDef out fill:#e3f4e1,stroke:#2e8b57,color:#000
    class P problem
    class S core
    class O1,O2,O3,A out
```

---

## 3. What it does **not** do

Precision about limits matters more than any feature, so this section comes early.

- It **cannot block** access by other software, by the operating system vendor, or by system-level spyware.
- Anything running with root or system privileges, or on a compromised OS, can hide from it.
- It **does not prove** which app used a sensor. The "probable app" is the app that was last in the foreground, which is a heuristic.
- It may report **false positives**: some devices mark the camera as busy for reasons unrelated to an app.
- It **does not read or store** audio, video, images, messages, contacts, files or location.
- It has **not yet been validated** across many devices. The test results table in the repository is still empty (see [Evaluation, Limitations and Roadmap](Evaluation-Limitations-and-Roadmap)).

If you need hardware-level guarantees, look at devices with physical kill switches. For the strongest software-level protection, look at hardened operating systems such as GrapheneOS. Sentinel is meant to complement them.

---

## 4. What you need

A short version here; the full treatment is in [Requirements, Installation and Build](Requirements-Installation-and-Build).

| You are... | You need |
|---|---|
| An **end user** | An Android 8.0+ phone; permission to show notifications on Android 13+; optionally "Usage access" for app attribution; ideally an exemption from battery optimization so the OS does not stop the service |
| A **builder** | JDK 17, Android Studio (Ladybug or newer) or the Android SDK, and Gradle (CI uses 8.9) |
| A **tester or contributor** | A real device (emulators do not behave like real camera and microphone hardware) and the [manual test plan](Evaluation-Limitations-and-Roadmap) |

---

## 5. Project at a glance

Figures below were measured from the repository snapshot that this wiki describes (non-blank lines, version 0.1.0).

| Metric | Value |
|---|---|
| Kotlin source files | 9 |
| Kotlin lines (non-blank) | 756 |
| Declared permissions | 6 (1 optional and user-granted) |
| Exported components | 1 (the launcher activity) |
| Languages in the UI | 2 (English, Romanian; 42 strings each) |
| Third-party SDKs | 0 |
| Minimum / target / compile SDK | 26 / 35 / 35 |
| Current version | 0.1.0 (version code 1) |

### Figure 5.1: Where the code lives (non-blank Kotlin lines per file)

```mermaid
pie showData title "Kotlin source composition, 756 non-blank lines"
    "MainActivity.kt (UI)" : 319
    "MonitorService.kt (detection)" : 118
    "EventStore.kt (persistence)" : 113
    "Notifier.kt (alerts)" : 59
    "ForegroundAppResolver.kt (attribution)" : 53
    "PermissionAuditor.kt (audit)" : 45
    "Theme.kt" : 22
    "BootReceiver.kt" : 15
    "Prefs.kt" : 12
```

The small size is deliberate. One of the stated goals is that the whole application should be *"simple enough to audit in an afternoon"*, and the numbers above support that claim: the detection engine itself is about a hundred lines.

---

## 6. How this wiki is organized

The ten chapters are written to be read in order, but each one stands alone.

### Figure 6.1: Reading map

```mermaid
flowchart TD
    H["1. Home<br/>Overview and abstract"]
    B["2. Background and Related Work"]
    R["3. Requirements, Installation and Build"]
    A["4. System Architecture"]
    D["5. Detection Engine"]
    M["6. Data Model and Persistence"]
    U["7. User Interface and Usage Guide"]
    T["8. Threat Model and Security Analysis"]
    P["9. Privacy and Verifiability"]
    E["10. Evaluation, Limitations and Roadmap"]

    H --> B --> R --> A
    A --> D
    A --> M
    A --> U
    D --> T
    M --> P
    T --> P
    U --> E
    P --> E

    subgraph Newcomer["Just want to use it"]
        H
        R
        U
    end
    subgraph Engineer["Want to understand or extend it"]
        A
        D
        M
    end
    subgraph Auditor["Want to judge its claims"]
        T
        P
        E
    end
```

| # | Page | Question it answers |
|---|---|---|
| 1 | [Home](Home) | What is Sentinel and why does it exist? |
| 2 | [Background and Related Work](Background-and-Related-Work) | What does Android already offer, and where is the gap? |
| 3 | [Requirements, Installation and Build](Requirements-Installation-and-Build) | What do I need, and how do I install or build it? |
| 4 | [System Architecture](System-Architecture) | How is it put together? |
| 5 | [Detection Engine](Detection-Engine) | Exactly how does it decide that something happened, and that it is suspicious? |
| 6 | [Data Model and Persistence](Data-Model-and-Persistence) | What is stored, where, and for how long? |
| 7 | [User Interface and Usage Guide](User-Interface-and-Usage-Guide) | How do I read the screens and act on what I see? |
| 8 | [Threat Model and Security Analysis](Threat-Model-and-Security-Analysis) | Who can it see, and who can hide from it? |
| 9 | [Privacy and Verifiability](Privacy-and-Verifiability) | Why should I believe the privacy claims, and how can I check them? |
| 10 | [Evaluation, Limitations and Roadmap](Evaluation-Limitations-and-Roadmap) | How well does it work, and what comes next? |

---

## 7. Responsible use

Sentinel is meant for monitoring **your own device**. It contains no feature for watching other people, and the project's Code of Conduct prohibits using it to promote stalkerware or surveillance without consent. Because the app has no network permission, it cannot be turned into a remote surveillance tool without a visible change to its manifest.

## 8. How to cite

> Pleșca, C. Ș. (2026). *Sentinel: A Transparent, Offline Watchdog for Camera and Microphone Use on Android* (version 0.1.0). GitHub. https://github.com/Ciprian-LocalPulse/privacy-sentinel

```bibtex
@software{plesca2026sentinel,
  author  = {Pleșca, Ciprian Ștefan},
  title   = {Sentinel: A Transparent, Offline Watchdog for Camera and Microphone Use on Android},
  year    = {2026},
  version = {0.1.0},
  url     = {https://github.com/Ciprian-LocalPulse/privacy-sentinel},
  license = {MIT}
}
```

---

*Next: [2. Background and Related Work](Background-and-Related-Work)*
