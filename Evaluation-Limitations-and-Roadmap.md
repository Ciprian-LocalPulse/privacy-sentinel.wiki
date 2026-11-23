# Evaluation, Limitations and Roadmap

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 10 of 10 · *How the claims will be tested, what is known to be limited, and where the project goes next*

---

## Abstract

The previous chapters describe what Sentinel is designed to do. This final chapter asks how well it actually does it, and the honest answer for version 0.1.0 is: **not yet measured**. The code has been written and reviewed but not validated across many devices, and the results table in the repository is still empty. We therefore present the evaluation as a protocol: the goals to be tested, the twelve manual test cases and their traceability to those goals, the five planned metrics with operational definitions, and a reporting template that lets independent contributors add results in the open. We then consolidate the known limitations, separate threats to validity from threats to security, and lay out the roadmap, including several improvements suggested by the analysis in this wiki. The chapter closes with a conclusion for the whole series, a glossary and the references.

**Keywords:** evaluation protocol, validation, threats to validity, test plan, limitations, roadmap, open-source contribution.

---

## 10.1 Where evaluation stands

| Question | Status in version 0.1.0 |
|---|---|
| Does the code build in CI? | Yes: a build workflow and a CodeQL workflow are defined |
| Is the `INTERNET` permission absent from the APK? | Checked automatically on every build |
| Do the detection rules behave as intended on real devices? | **Not yet validated** |
| Are there quantitative results (detection rate, latency, battery)? | **None claimed** |
| Is there a device results table? | Yes, with a single example row marked *not yet tested* |

The project's documents deliberately restrict their claims to design properties that follow from the code and from the documentation of the public APIs. This wiki follows the same rule. Where a chart in the earlier chapters looks quantitative, it is either a **measurement of the repository itself** (lines of code, number of permissions), a **deterministic consequence of a constant** (the retention curve), or an **explicitly labelled qualitative or ordinal illustration**.

### Figure 10.1: Evidence ladder

```mermaid
flowchart TB
    L4["Level 4: Independent field results<br/>many devices, many OEMs, many Android versions<br/>STATUS: not started"]
    L3["Level 3: Maintainer manual test run<br/>T1 to T12 on at least one device<br/>STATUS: not recorded in the repository"]
    L2["Level 2: Automated gates<br/>build, CodeQL, INTERNET check<br/>STATUS: defined"]
    L1["Level 1: Design and code review<br/>threat model, whitepaper, small codebase<br/>STATUS: done"]
    L1 --> L2 --> L3 --> L4
    classDef done fill:#e3f4e1,stroke:#2e8b57,color:#000
    classDef todo fill:#fde2e2,stroke:#c0392b,color:#000
    classDef part fill:#fff4d6,stroke:#b8860b,color:#000
    class L1 done
    class L2 part
    class L3,L4 todo
```

---

## 10.2 Goals to be evaluated

The whitepaper lists six goals. They define what "works" means.

| ID | Goal |
|---|---|
| G1 | Show when the camera or microphone becomes active or inactive, with timestamps |
| G2 | Highlight use that is unlikely to be intended by the owner (screen off, not a call) |
| G3 | Give a best-effort indication of which app was responsible |
| G4 | Let the user review which apps hold camera or microphone permission and jump to their settings |
| G5 | Keep all data on the device and make this verifiable by anyone |
| G6 | Be simple enough to audit in an afternoon |

---

## 10.3 Manual test plan and traceability

### 10.3.1 Setup for every tester

1. Install the APK, enable **Monitoring**, grant notifications.
2. Optionally grant **Usage access**.
3. Exclude Sentinel from battery optimization.

### 10.3.2 The twelve cases

| # | Action | Expected | Primary goal |
|---|---|---|---|
| T1 | Open the camera app, then close it | *Camera started*, then *Camera stopped* | G1 |
| T2 | Record a voice memo, stop it | *Microphone started*, then *Microphone stopped* | G1 |
| T3 | Start a voice recorder, turn the screen off | Mic event flagged **Suspicious**, alert shown | G2 |
| T4 | Make a phone call with the screen off | **Not** flagged | G2 |
| T5 | VoIP call (any messenger) with the screen off | **Not** flagged | G2 |
| T6 | Switch on *Alert on every use*, open the camera | Alert appears | G2 |
| T7 | Grant Usage access, open a video-call app that uses the camera | Event shows *Probably: app* | G3 |
| T8 | Reboot the phone with Monitoring on | Monitoring resumes without opening the app | Reliability |
| T9 | Open the Apps tab | Apps with camera or microphone permission listed; *Settings* opens the correct page | G4 |
| T10 | Clear log | The list becomes empty | User control |
| T11 | Lock the phone for 30 minutes, then use the camera | Event still logged (checks OEM service killing) | Reliability |
| T12 | Rotate the screen or switch dark mode | No crash, state preserved | Robustness |

### Figure 10.2: Traceability from goals to tests

```mermaid
flowchart LR
    subgraph Goals
        G1["G1 Timestamps"]
        G2["G2 Flag unexpected use"]
        G3["G3 Probable app"]
        G4["G4 Permission review"]
        G5["G5 Verifiable privacy"]
        G6["G6 Auditable size"]
    end
    subgraph Manual["Manual tests"]
        T1["T1"] 
        T2["T2"]
        T3["T3"]
        T4["T4"]
        T5["T5"]
        T6["T6"]
        T7["T7"]
        T9["T9"]
        T8["T8"]
        T10["T10"]
        T11["T11"]
        T12["T12"]
    end
    subgraph Auto["Automated or static"]
        CI["CI: aapt INTERNET gate"]
        CQ["CodeQL"]
        SZ["Code size: 756 lines"]
    end
    G1 --- T1
    G1 --- T2
    G2 --- T3
    G2 --- T4
    G2 --- T5
    G2 --- T6
    G3 --- T7
    G4 --- T9
    G5 --- CI
    G5 --- CQ
    G6 --- SZ
    T8 -. "cross-cutting reliability" .- G1
    T11 -. "cross-cutting reliability" .- G1
    T10 -. "user control" .- G5
    T12 -. "robustness" .- G4
```

*The mapping of tests to goals is the author's reading of the test plan.*

Two points stand out. **G5 and G6 have no manual test**, because they are checked by the CI gate and by reading the code. And **G3 is covered by one test only**, although attribution is the weakest heuristic in the system. Chapter 5 suggests at least one screen-off variant of T7.

---

## 10.4 Planned metrics

| Metric | Operational definition | How to collect |
|---|---|---|
| **Detection rate** | (known sessions that produce both a start and a stop event) / (known sessions performed) | Perform N scripted sessions per sensor and compare with the log |
| **Latency** | Time between the physical activation and the log timestamp | Note the activation time on a second clock, compare with `ts` |
| **False-positive rate** | (events flagged *Suspicious* that the tester knows were legitimate) / (all flagged events) | Run scripted legitimate screen-off uses, such as a scheduled recorder |
| **Reliability** | Fraction of sessions logged after long idle periods, per OEM build | Repeat T11 with 30 minutes, then several hours |
| **Battery cost** | Drain attributable to the service over 24 hours | Compare with monitoring on and off under similar use |

### Figure 10.3: Tester protocol

```mermaid
sequenceDiagram
    autonumber
    actor T as Tester
    participant D as Device with Sentinel
    participant R as Results table (pull request)
    T->>D: Install, enable Monitoring, disable battery optimization
    loop For each case T1 to T12
        T->>D: Perform the action
        D-->>T: Observed log and alert
        T->>T: Record pass, fail or partial plus notes
    end
    T->>T: Note manufacturer, model, Android version, Sentinel version
    T->>R: Add one row to the results table
    R-->>T: Reviewed and merged by maintainers
```

### Reporting guidance for contributors

- Report **counts**, not only percentages. "9 of 10 sessions" is more honest than "90%" when the sample is small.
- Always give the device, the Android version, the Sentinel version and whether battery optimization was disabled.
- Record failures as carefully as successes. A device on which T11 fails is the most valuable row in the table.

### Results table (to be filled by contributors)

| Device | Android | Sentinel | T1 | T2 | T3 | T4 | T5 | T6 | T7 | T8 | T9 | T10 | T11 | T12 | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| *example: Pixel 8* | 15 | 0.1.0 | | | | | | | | | | | | | not yet tested |

---

## 10.5 Threats to validity

| Type | Threat | Why it matters here |
|---|---|---|
| **Construct** | "Suspicious" means "screen off, not a call". That is a proxy for "unwanted", not the same thing | A high detection rate for the proxy does not imply that unwanted use is detected |
| **Internal** | Camera and microphone callbacks differ across OEMs and Android versions | A test that passes on one device may fail on another |
| **Internal** | Test actions are performed by the same person who knows when the sensor is active | Latency and detection rates may look better than in real conditions |
| **External** | Early testers are likely to be privacy-minded technical users | Results may not generalise to the broader population |
| **Conclusion** | Small samples per device | Report counts and avoid strong statements |
| **Security** | Tests use ordinary apps, not adversaries | Passing T1 to T12 says nothing about A3 or A4 |

---

## 10.6 Consolidated limitations

| ID | Limitation | Category |
|---|---|---|
| L1 | Detector, not shield: Sentinel cannot block or terminate anything | Scope |
| L2 | Root, system-level and hardware adversaries are out of reach | Scope |
| L3 | Some manufacturers aggressively kill background apps; events during such gaps are lost; gap detection is planned | Platform |
| L4 | A camera may be reported unavailable for reasons other than a third-party app opening it | Platform |
| L5 | Android limits what unprivileged apps learn about other apps' recordings | Platform |
| L6 | The foreground app is not necessarily the one using the sensor | Heuristic |
| L7 | Sensor use that began before the service started is not logged (microphone, by design) | Design |
| L8 | Not yet validated across devices and Android versions | Validation |

### Figure 10.4: Limitations by category

The classification is the author's, applied to the eight limitations in the whitepaper.

```mermaid
pie showData title "The eight documented limitations by category"
    "Platform (L3, L4, L5)" : 3
    "Scope (L1, L2)" : 2
    "Heuristic (L6)" : 1
    "Design (L7)" : 1
    "Validation (L8)" : 1
```

Platform limitations dominate. They are also the ones that more testing, rather than more code, will clarify.

### Additional observations from code reading

These are not in the project's own limitation list. They are offered as questions for maintainers and testers, and the first two are discussed in more detail in earlier chapters.

| # | Observation | Where |
|---|---|---|
| O1 | Camera start-up state is not read-and-ignored the way the microphone's is | Chapter 5, E1 |
| O2 | Attribution may often return *unknown* for exactly the screen-off events that are flagged | Chapter 5, section 5.6 |
| O3 | The CI release job attaches the debug APK; the signed release path is manual | Chapter 9, section 9.4.3 |
| O4 | A flood of events could push older entries out of the 5,000-row window | Chapter 8, section 8.6 |
| O5 | A checksum published next to the APK proves integrity, not authorship | Chapter 9, section 9.4.3 |

---

## 10.7 Roadmap

### 10.7.1 Committed roadmap (from the repository)

| Item | Purpose |
|---|---|
| Gap detection and a warning when the service was not running | Turns silent OEM kills into visible events |
| Quick-settings tile to toggle monitoring | Faster access |
| User-initiated export (CSV or JSON) | Longer-term records outside the 5,000-event window |
| Optional Shizuku integration for precise attribution via AppOps (no root) | Replaces the foreground-app guess with exact attribution |
| Additional languages | Wider audience |
| F-Droid distribution and reproducible builds | Stronger verifiability |
| Community-contributed device test matrix | Evidence for Level 3 and 4 |

### 10.7.2 Suggestions arising from this wiki (not committed)

| Suggestion | Motivation |
|---|---|
| Publish a signed release APK and a detached signature or an independently published checksum | Authorship, not only integrity (O3, O5) |
| Run the `INTERNET` check on the release APK as well as the debug APK | Covers every shipped path |
| Align camera and microphone start-up handling, or document the asymmetry | Consistency (O1) |
| Add a screen-off variant of T7 | Test the weakest heuristic where it matters (O2) |
| Add a simple "events per hour" warning or an export prompt | Flood awareness (O4) |

### Figure 10.5: Roadmap by theme and dependency

```mermaid
flowchart LR
    subgraph REL["Reliability"]
        R1["Gap detection"]
        R2["Quick-settings tile"]
    end
    subgraph ACC["Accuracy"]
        A1["Shizuku attribution via AppOps"]
        A2["Screen-off attribution test (suggested)"]
        A3["Camera start-up handling (suggested)"]
    end
    subgraph DATA["Data ownership"]
        D1["CSV or JSON export"]
        D2["Flood warning (suggested)"]
    end
    subgraph DIST["Distribution and trust"]
        T1["Signed release APK (suggested)"]
        T2["Release APK permission check (suggested)"]
        T3["F-Droid metadata"]
        T4["Reproducible builds"]
    end
    subgraph COM["Community"]
        C1["Device test matrix"]
        C2["More languages"]
    end
    C1 --> A2
    C1 --> R1
    C1 --> A3
    T1 --> T3
    T2 --> T3
    T3 --> T4
    R1 --> D2
    D1 --> D2
    classDef sug fill:#eef2ff,stroke:#4c5fd5,color:#000,stroke-dasharray: 4 3
    class A2,A3,D2,T1,T2 sug
```

Dashed blue boxes are suggestions from this wiki. Solid boxes are in the repository's roadmap. Arrows mean "benefits from" or "is easier after".

### Release history

```mermaid
timeline
    title Release history
    2026-11-23 : 0.1.0 first release : Foreground service, local log, suspicious flag : Apps audit, English and Romanian UI : CI, CodeQL, Dependabot, whitepaper
    Unreleased : Build fix: jvmTarget moved to compilerOptions DSL : Named catch parameter for Kotlin 2.0.x
```

---

## 10.8 How to contribute

The project's rules are short.

1. **Privacy first.** No network access, no trackers, no closed-source dependencies.
2. **Honest claims.** Never describe the app as *preventing* access that it can only *detect*.
3. **Public APIs only.** If a feature needs root, hidden APIs or a vendor ROM, discuss it in an issue first.
4. Keep it small and readable: Kotlin, Jetpack Compose, no DI framework, no ORM.
5. Add or update strings in both `values/strings.xml` and `values-ro/strings.xml`. More languages are welcome.

### Pull-request checklist

- Camera: open the camera app and expect *Camera started*; close it and expect *Camera stopped*.
- Microphone: record a voice memo and expect start and stop events.
- Turn the screen off while a recorder runs and expect *Suspicious* plus an alert.
- Make a phone call with the screen off and confirm it is **not** flagged.
- Reboot and confirm monitoring resumes if it was on.

### Figure 10.6: Contribution flow

```mermaid
flowchart TD
    S(["Idea or bug"]) --> K{"Security problem?"}
    K -- "Yes" --> PR["Private report via the Security tab.<br/>Do not open a public issue"]
    K -- "No" --> I["Open an issue<br/>(bug or feature template)"]
    I --> Q{"Needs root, hidden APIs<br/>or network access?"}
    Q -- "Yes" --> DS["Discuss first.<br/>INTERNET will be rejected"]
    Q -- "No" --> BR["Fork, branch, implement"]
    BR --> TS["Run the PR testing checklist<br/>on a real device"]
    TS --> PQ["Open pull request"]
    PQ --> CIJ{"CI passes?<br/>build, CodeQL, INTERNET gate"}
    CIJ -- "No" --> BR
    CIJ -- "Yes" --> RV["Maintainer review"]
    RV --> M(["Merge"])
```

If you edit `docs/WHITEPAPER.md`, rebuild the PDF with `python3 docs/build_whitepaper.py` (needs `reportlab`, `pillow` and the DejaVu fonts). All participants are asked to follow the Code of Conduct, which also prohibits using the project to promote stalkerware or non-consensual surveillance.

---

## 10.9 Conclusion of the series

Across ten chapters, a consistent picture emerges.

- **What Sentinel is.** A small, offline, open-source Android application that gives you a durable log of camera and microphone use, a screen-off alert and a permission review.
- **Why it exists.** Android's sensor-privacy controls are good but forgetful. Sentinel adds memory.
- **How it works.** Two public callbacks, one decision rule, one table of at most 5,000 rows and a thin Compose interface, in about 750 lines of Kotlin.
- **What can be trusted.** The privacy claim, because it is cheap to verify. The reporting of activity that Android exposes to ordinary apps, within the documented caveats.
- **What cannot.** Protection against root, system-level or hardware adversaries; proof of which app used a sensor; and, for now, any claim about real-world accuracy.
- **What comes next.** Real-device evidence, gap detection, export, and stronger release signing.

The project's strength was never power. It is **honesty and verifiability**: public APIs only, no network access, open code and limits stated in the user interface itself. The most useful thing a reader can do next is to run the twelve tests on their own phone and add one row to the table.

---

## 10.10 Glossary

| Term | Meaning |
|---|---|
| **Detector** | Software that reports that something happened; contrasted with a *shield*, which prevents it |
| **Foreground service** | An Android service that shows a persistent notification and is less likely to be stopped by the system |
| **Edge detection** | Recording only the *change* between idle and busy, not every callback |
| **Heuristic** | A rule of thumb that is usually right and sometimes wrong |
| **Probable app** | The app that was last moved to the foreground; a best guess, not proof |
| **Usage access** | An optional special permission that lets an app read which apps were used recently |
| **OEM** | The phone manufacturer, whose power management may stop background apps |
| **Stalkerware** | Software installed to covertly monitor another person |
| **Ring buffer** | A fixed-size store in which the oldest item is overwritten by the newest |
| **STRIDE** | A threat classification: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege |
| **Ordinal scale** | A scale where order matters but distances between values do not |

## 10.11 References

1. Android Developers. *CameraManager.AvailabilityCallback*. developer.android.com/reference/android/hardware/camera2/CameraManager.AvailabilityCallback
2. Android Developers. *AudioManager.AudioRecordingCallback*. developer.android.com/reference/android/media/AudioManager.AudioRecordingCallback
3. Android Developers. *UsageStatsManager*. developer.android.com/reference/android/app/usage/UsageStatsManager
4. Android Developers. *PowerManager* and *AudioManager* class references. developer.android.com
5. Android Open Source Project. source.android.com
6. GrapheneOS. grapheneos.org
7. Contributor Covenant 2.1. contributor-covenant.org
8. Keep a Changelog; Semantic Versioning. keepachangelog.com, semver.org
9. Sentinel repository documents: `README.md`, `docs/WHITEPAPER.md`, `docs/THREAT_MODEL.md`, `docs/TESTING.md`, `PRIVACY_POLICY.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `THIRD_PARTY_NOTICES.md`. github.com/Ciprian-LocalPulse/privacy-sentinel

---

*Previous: [9. Privacy and Verifiability](Privacy-and-Verifiability) · Back to: [1. Home](Home)*

*Document version 1.0, describing Sentinel 0.1.0. Corrections and test results are welcome through the repository's issues and pull requests.*
