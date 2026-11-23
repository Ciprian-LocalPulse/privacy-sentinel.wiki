# Background and Related Work

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 2 of 10 · *Problem statement, platform background, related approaches*

---

## Abstract

This chapter explains the gap that Sentinel fills. It starts from the observation that Android's sensor-privacy controls are effective but transient, then describes the public platform mechanisms an ordinary app can use to observe sensor activity. It then compares Sentinel with four neighbouring approaches: operating-system indicators, hardened operating systems, hardware kill switches, and permission managers. The comparison is qualitative, and it is presented as a positioning argument. It is not a benchmark. Sentinel's niche is narrow by design: a **durable, private, understandable record** of sensor activity on any Android 8.0+ phone, without root, without a network connection and without replacing the protections that already exist.

**Keywords:** sensor privacy, Android permission model, indicators, observability, related work, positioning.

---

## 2.1 Problem statement

Three observations motivate the project.

**Ephemerality.** An on-screen indicator is visible only while the user is looking at the screen at the right moment. A short recording made in a pocket or in the middle of the night leaves nothing the user can inspect later.

**Permission drift.** Many people install apps whose need for camera or microphone access is unclear, and rarely revisit what they granted. The permission list grows quietly.

**Few accessible tools for people at risk.** Those who fear targeted surveillance, for example in an abusive relationship, have few simple ways to check their own device.

From these follows the single research-style question the project asks:

> *With nothing beyond what Android officially exposes to ordinary apps, can a user obtain a trustworthy, private and durable record of camera and microphone activity, together with a review of who is allowed to cause it?*

The answer Sentinel gives is **partially yes**. The record is trustworthy for activity that Android reports through public APIs, and it is blind to adversaries who operate below that level. Chapter 8 draws that boundary carefully.

### Figure 2.1: The visibility gap

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant OS as Android OS
    participant App as Some app
    participant S as Sentinel
    Note over U,OS: Without a durable log
    U->>OS: Puts phone in pocket (screen off)
    App->>OS: Opens microphone for a few seconds
    OS-->>U: Indicator appears... on a dark screen
    App->>OS: Stops recording
    Note over U: Later, nothing remains to inspect
    Note over U,S: With Sentinel running
    App->>OS: Opens microphone
    OS-->>S: onRecordingConfigChanged (list not empty)
    S->>S: Screen off, not a call, so flag Suspicious
    S-->>U: High-priority alert and a log entry
```

---

## 2.2 How Android controls sensor access

Android regulates camera and microphone access in layers. The summary below follows the platform behaviour that the project's whitepaper relies on.

| Layer | Mechanism | Property relevant to Sentinel |
|---|---|---|
| Runtime permissions | `CAMERA`, `RECORD_AUDIO` must be granted by the user | Defines *who may* use a sensor; Sentinel's audit tab reads these grants |
| Indicators | An on-screen cue while a sensor is active (recent Android releases) | Real time only; no history |
| System switches | Quick toggles that disable the camera or microphone for all apps (Android 12+) | Strong prevention, controlled by the user, not logged |
| Background limits | On recent versions an app generally needs to be visible, or run a foreground service of the matching type, to use these sensors | Narrows how covertly a normal app can use a sensor |
| Public observation APIs | Callbacks that tell any app *that* a sensor is busy | The only signals Sentinel uses |

### Figure 2.2: Platform levels that matter to Sentinel

```mermaid
timeline
    title Android API levels referenced by the project
    API 26 (Android 8.0) : Minimum supported version : Notification channels available
    API 31 (Android 12) : System camera and microphone switches : Privacy settings shortcut becomes useful
    API 33 (Android 13) : POST_NOTIFICATIONS runtime permission : App asks for it on first launch
    API 34 (Android 14) : Foreground service types enforced : Sentinel declares the specialUse type
    API 35 (Android 15) : Compile and target SDK of version 0.1.0
```

---

## 2.3 What an ordinary app can observe

Sentinel is built from a small set of public framework APIs. The table lists each one, what it reveals and, just as important, what it deliberately does **not** reveal.

| API | Reveals | Does not reveal |
|---|---|---|
| `CameraManager.AvailabilityCallback` | A camera device became unavailable or available again | Which app opened it |
| `AudioManager.AudioRecordingCallback` | The set of active audio recordings changed | For other apps' recordings, Android limits the detail given to unprivileged callers, so the observer learns that recording is active, not necessarily who is recording |
| `PowerManager.isInteractive` | Whether the screen is on | Why it is off |
| `AudioManager.getMode` | Whether a phone or communication call is in progress | The content or party of the call |
| `UsageStatsManager` (optional, special permission) | Which app was last moved to the foreground | Which app actually touched the sensor |
| `PackageManager` (with `QUERY_ALL_PACKAGES`) | Which installed apps request and hold camera or microphone permission | How often they use it |

### Figure 2.3: Signals combined into a verdict

```mermaid
flowchart TB
    subgraph Signals["Public signals (inputs)"]
        C["Camera availability<br/>callback"]
        M["Audio recording<br/>callback"]
        P["Screen interactive?"]
        K["Audio mode:<br/>in call?"]
        F["Foreground app<br/>(optional)"]
    end
    subgraph Logic["Sentinel logic (about 100 lines)"]
        E["Start or stop event"]
        R{"Suspicious rule"}
    end
    subgraph Output["Outputs"]
        L["Log entry"]
        N["Alert notification"]
        G["Probable app label"]
    end
    C --> E
    M --> E
    P --> R
    K --> R
    E --> R
    F --> G
    R --> L
    R --> N
    G --> L
```

---

## 2.4 Related approaches

Sentinel is designed to be used **alongside** these approaches, not instead of them.

| Approach | Strength | Weakness relative to Sentinel's niche |
|---|---|---|
| OS indicators and sensor switches | Built in and authoritative | Ephemeral; no history |
| Hardened OS (for example GrapheneOS) | Strong isolation and real prevention | Requires specific hardware and a reinstall |
| Hardware kill switches | A physical guarantee | Requires special hardware |
| Permission managers | Review and revoke | No record of *actual* use |
| **Sentinel** | History, fully offline, works on any Android 8+ phone | Detects only; cannot see below the OS |

### Figure 2.4: Qualitative positioning

The chart places each approach on two ordinal axes. The positions are the author's qualitative judgement, derived from the comparison table above. They are **not measurements**, and only their relative order should be read.

```mermaid
quadrantChart
    title Positioning of approaches (qualitative judgement)
    x-axis Needs special hardware or a reinstall --> Works on any Android 8 plus phone
    y-axis No record of past use --> Durable record of past use
    quadrant-1 Accessible and historical
    quadrant-2 Historical but hard to reach
    quadrant-3 Hard to reach and no history
    quadrant-4 Accessible but no history
    "OS indicators and switches": [0.92, 0.12]
    "Permission managers": [0.85, 0.28]
    "Hardened OS": [0.15, 0.30]
    "Hardware kill switch": [0.08, 0.06]
    "Sentinel": [0.88, 0.82]
```

### Figure 2.5: Prevention versus detection

```mermaid
flowchart LR
    subgraph Prevent["Prevention (stops access)"]
        K["Hardware kill switch"]
        G["Hardened OS"]
        T["OS sensor switches"]
        R["Revoking a permission"]
    end
    subgraph Detect["Detection (tells you it happened)"]
        I["OS indicator<br/>real time only"]
        S["Sentinel<br/>durable log + audit"]
    end
    S -. "points you to" .-> R
    S -. "complements" .-> G
    S -. "complements" .-> K
    I -. "has no history,<br/>so Sentinel adds one" .-> S
```

---

## 2.5 Positioning statement and contribution

The contribution is modest and concrete, and the wiki avoids dressing it up. Sentinel offers:

1. **A durable record** of when the camera and microphone were used, with screen state attached.
2. **A review** of which apps are permitted to cause such use, with a one-tap path to revoke.
3. **A verifiable privacy claim**: because the manifest has no `INTERNET` permission, anyone can confirm with a single command that the application cannot open network sockets.
4. **A documented boundary**: the threat model says plainly what is out of reach.

What Sentinel does **not** contribute is a new detection technique. It combines existing public APIs in a simple, explainable way. Its value lies in the combination, in the honesty of the claims and in the ease of auditing.

## 2.6 Threats to the argument

A fair reader should weigh the following before accepting the positioning.

- **Visibility is not completeness.** Sensor use that Android does not report to ordinary apps will not appear in the log.
- **Heuristics are imperfect.** The screen-off rule produces false positives (a scheduled voice recorder) and false negatives (hostile use while the screen is on).
- **No empirical results yet.** Claims in this wiki are limited to design properties that follow from the code and from the public API documentation. See Chapter 10.

---

## 2.7 Summary

Android already prevents a lot and indicates a lot, but it does not *remember*. Sentinel adds memory and a permission review, within the limits of public APIs. It is a complement to stronger tools, and its honest positioning is the foundation for everything that follows.

## References

1. Android Developers. *CameraManager.AvailabilityCallback*. developer.android.com/reference/android/hardware/camera2/CameraManager.AvailabilityCallback
2. Android Developers. *AudioManager.AudioRecordingCallback*. developer.android.com/reference/android/media/AudioManager.AudioRecordingCallback
3. Android Developers. *UsageStatsManager*. developer.android.com/reference/android/app/usage/UsageStatsManager
4. Android Developers. *PowerManager* and *AudioManager* class references. developer.android.com
5. Android Open Source Project. source.android.com
6. GrapheneOS. grapheneos.org
7. Sentinel repository, `docs/WHITEPAPER.md` (sections 1, 3 and 9).

---

*Previous: [1. Home](Home) · Next: [3. Requirements, Installation and Build](Requirements-Installation-and-Build)*
