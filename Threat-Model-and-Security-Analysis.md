# Threat Model and Security Analysis

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 8 of 10 · *Who Sentinel can see, who can hide from it, and how Sentinel itself can be attacked*

---

## Abstract

A security tool must be judged by what it admits it cannot do. This chapter presents Sentinel's threat model in two directions. The first direction is **outward**: which adversaries can be observed through public Android APIs, and which operate at a level the application cannot reach. We place five adversary classes in a layered "privilege" picture and show that Sentinel's visibility ends where the operating system's honesty ends. The second direction is **inward**: how Sentinel itself can be attacked or misled. We analyse its attack surface from the manifest, apply a STRIDE review, and build an attack tree for the central question *"how could real sensor use be made to vanish from the log?"* The result is a clear statement of promises, non-promises, known weaknesses and residual risk. The most important residual risk is **false reassurance**: an empty log is not proof of safety.

**Keywords:** threat model, adversary classes, STRIDE, attack tree, trust boundary, false reassurance, stalkerware, residual risk.

---

## 8.1 Assets and security goals

| Asset | Why it matters |
|---|---|
| The user's privacy: audio and video of their surroundings | The thing Sentinel exists to protect |
| The integrity of Sentinel's own log | If the log can silently lie, it gives false reassurance, which is worse than no log |
| The confidentiality of the log itself | It reveals when and (optionally) which app used the sensors |

### Figure 8.1: Security goals and their opposites

```mermaid
flowchart LR
    G1["Goal: report sensor use<br/>that Android exposes"] --- F1["Failure: real use<br/>not reported"]
    G2["Goal: never send data<br/>off the device"] --- F2["Failure: any<br/>network channel"]
    G3["Goal: flag screen-off use"] --- F3["Failure: missed or<br/>mis-flagged event"]
    G4["Goal: honest limits<br/>in the UI and docs"] --- F4["Failure: user believes<br/>an empty log means safe"]
    classDef goal fill:#e3f4e1,stroke:#2e8b57,color:#000
    classDef fail fill:#fde2e2,stroke:#c0392b,color:#000
    class G1,G2,G3,G4 goal
    class F1,F2,F3,F4 fail
```

---

## 8.2 Adversaries

### 8.2.1 Catalogue

| ID | Adversary | Example | Can Sentinel see it? |
|---|---|---|---|
| **A1** | Ordinary app with camera or microphone permission | A game or social app that records more than it should | **Yes, usually.** The OS reports the sensor as busy while it records |
| **A2** | Stalkerware or abusive app with elevated *app-level* rights (accessibility, device admin, notification access) | A hidden "parental control" app installed by an abuser | **Mostly yes** when it uses the sensors through normal APIs. Sentinel does not stop it from running |
| **A3** | Malware with root, system-level or vendor spyware, or a compromised OS | Spyware exploiting the kernel | **No guarantee.** Such software can bypass or falsify what Sentinel observes |
| **A4** | Firmware, baseband or hardware-level access | A backdoored modem or a microphone wired to another chip | **No.** Outside the reach of any app |
| **A5** | Someone with physical access to an unlocked phone | A partner or colleague | **Partly.** Sentinel can show past use, but the person can also uninstall it or clear the log |

### 8.2.2 The privilege picture

The deeper an adversary sits, the less an ordinary app can see. Sentinel lives in the outermost ring and receives only what the framework chooses to report.

### Figure 8.2: Layers of the device and Sentinel's visibility

```mermaid
flowchart TB
    subgraph HW["Hardware, firmware, baseband (A4): INVISIBLE to any app"]
        direction TB
        subgraph KN["Kernel, root, vendor and system services (A3): NO GUARANTEE"]
            direction TB
            subgraph FWK["Android framework: public callbacks, the ONLY signals Sentinel gets"]
                direction TB
                CB["Camera and audio<br/>callbacks"]
                subgraph APPS["Ordinary app layer"]
                    direction LR
                    A1["A1 ordinary apps<br/>VISIBLE"]
                    A2["A2 stalkerware with<br/>app-level rights<br/>MOSTLY VISIBLE"]
                    SN["Sentinel"]
                end
            end
        end
    end
    A1 -- "uses sensor" --> CB
    A2 -- "uses sensor" --> CB
    CB -- "reports busy or idle" --> SN
    PH["A5 person with<br/>the unlocked phone"] -. "can uninstall or clear" .-> SN
    classDef vis fill:#e3f4e1,stroke:#2e8b57,color:#000
    classDef part fill:#fff4d6,stroke:#b8860b,color:#000
    classDef blind fill:#fde2e2,stroke:#c0392b,color:#000
    class A1 vis
    class A2,PH part
    class SN vis
```

### 8.2.3 Coverage as an ordinal scale

The chart encodes the verdicts of the catalogue as an **ordinal scale** (3 = detects usually, 2 = mostly detects, 1 = partial, 0 = no guarantee or none). It is a visual aid for comparing categories, not a measurement.

### Figure 8.3: Ordinal coverage by adversary class

```mermaid
xychart-beta
    title "Detection coverage by adversary (ordinal, not measured)"
    x-axis ["A1 app", "A2 stalkerware", "A3 root or system", "A4 firmware", "A5 physical"]
    y-axis "0 none ... 3 usually" 0 --> 3
    bar [3, 2, 0, 0, 1]
```

---

## 8.3 What Sentinel promises, and what it does not

### Promises

1. It reports camera and microphone use that Android itself exposes through public APIs.
2. It flags use with the screen off as suspicious, except microphone use during calls.
3. It never sends data off the device, because it has no internet permission.

### Non-promises

| Not promised | Reason |
|---|---|
| **Prevention** | It cannot block or kill other software's access |
| **Completeness** | Use that Android does not report to ordinary apps will not appear |
| **Attribution** | The probable app is a heuristic |
| **Protection against A3 and A4** | They sit below the layer Sentinel can observe |

### Out of scope

Root detection, tamper-proofing against system-level attackers, network monitoring and content inspection.

---

## 8.4 Attack surface of the application

### Figure 8.4: Components and exposure

```mermaid
flowchart LR
    EXT["Other apps and the system"]
    subgraph SENT["Sentinel manifest"]
        ACT["MainActivity<br/>exported = true<br/>(launcher only)"]
        SVC["MonitorService<br/>exported = false"]
        RCV["BootReceiver<br/>exported = false<br/>BOOT_COMPLETED only"]
        PRV["Content provider<br/>NONE"]
        WV["WebView<br/>NONE"]
    end
    EXT -- "MAIN / LAUNCHER intent" --> ACT
    EXT -. "cannot call" .-> SVC
    EXT -. "cannot call" .-> RCV
    SYS["System broadcast<br/>BOOT_COMPLETED"] --> RCV
    classDef exposed fill:#fff4d6,stroke:#b8860b,color:#000
    classDef closed fill:#e3f4e1,stroke:#2e8b57,color:#000
    class ACT exposed
    class SVC,RCV,PRV,WV closed
```

| Surface | State | Comment |
|---|---|---|
| Exported activity | 1 (launcher) | Standard entry point; takes no input from the intent |
| Exported service / receiver | 0 | Both `exported="false"`; the receiver reacts only to the system boot broadcast and checks the action |
| Content provider | none | No data is shared with other apps |
| Web view / external deserialization | none | No parsing of untrusted external data |
| Network | none | No `INTERNET` permission |
| Pending intents | `FLAG_IMMUTABLE` | Notification actions only open the app's own activity |

### Riskiest permissions

| Permission | Risk | Containment |
|---|---|---|
| `PACKAGE_USAGE_STATS` | Reveals foreground-app history to Sentinel | Optional, granted by the user, data used only to name one package per event |
| `QUERY_ALL_PACKAGES` | Reveals the list of installed apps | Used only for the audit tab; nothing is sent anywhere |

---

## 8.5 STRIDE review of Sentinel itself

| Threat | Scenario | Existing mitigation | Residual |
|---|---|---|---|
| **S**poofing | An app sends a fake intent to make Sentinel log a false event | No exported service or receiver; the log is written only by the service's own callbacks | Low |
| **T**ampering | An attacker edits the SQLite file | App-private storage, excluded from backups | Root or physical access defeats it (out of scope, A3 and A5) |
| **R**epudiation | The owner denies the log is genuine, or the log has gaps | Not a goal; no signing of entries | The log is not evidence-grade |
| **I**nformation disclosure | The log or settings leak to other apps or the network | Private storage, no provider, no `INTERNET`, no backup | Anyone with unlocked access can open the app and read it |
| **D**enial of service | The service is killed so events are missed | Foreground service, `START_STICKY`, boot receiver | OEM power managers can still kill it; gaps are not yet detected |
| **E**levation of privilege | Sentinel's permissions are abused by another app | Only user-grantable or normal permissions; no exported components | Low |

---

## 8.6 Attack tree: making real sensor use vanish from the log

This is the in-scope question from `SECURITY.md`: *"a way to make real camera or microphone use disappear from the log through public APIs."*

### Figure 8.5: Attack tree

```mermaid
flowchart TD
    ROOT["GOAL: sensor use happens<br/>but the log shows nothing"]
    ROOT --> B1["Prevent Sentinel from running"]
    ROOT --> B2["Avoid triggering the callbacks"]
    ROOT --> B3["Make the log not show the use"]
    ROOT --> B4["Make the use look innocent"]

    B1 --> B1a["OEM kills service<br/>(documented, mitigated partly)"]
    B1 --> B1b["User or abuser force-stops<br/>or uninstalls Sentinel<br/>(A5, out of scope)"]
    B1 --> B1c["Use sensor before service started<br/>(by design, not logged)"]

    B2 --> B2a["Hardware or firmware path<br/>(A4, out of scope)"]
    B2 --> B2b["Privileged system service<br/>(A3, no guarantee)"]
    B2 --> B2c["Sensor use the OS does not<br/>report to ordinary apps"]

    B3 --> B3a["Clear log or edit database<br/>(A5 or root, out of scope)"]
    B3 --> B3b["Flood the log to push the<br/>entry beyond 5000 events"]
    B3 --> B3c["Wait until the entry is beyond<br/>the newest 500 shown"]

    B4 --> B4a["Use sensor while screen on<br/>(not flagged suspicious)"]
    B4 --> B4b["Use microphone during a call<br/>(exempt from the flag)"]

    classDef mit fill:#e3f4e1,stroke:#2e8b57,color:#000
    classDef doc fill:#fff4d6,stroke:#b8860b,color:#000
    classDef oos fill:#fde2e2,stroke:#c0392b,color:#000
    class B1a,B1c,B2c,B3b,B3c,B4a,B4b doc
    class B1b,B2a,B2b,B3a oos
```

| Branch | Status |
|---|---|
| Red nodes (A3, A4, A5, root) | **Out of scope**, documented in the threat model |
| Yellow nodes | **Known limits or heuristics**, documented; some are candidates for improvement (gap detection, flood resistance) |

**Observation on B3b and B3c.** The ring buffer is a retention rule, and also an adversary-relevant property: a malicious app that can cause many sensor events could push older entries out of the 5,000-row window, and entries older than the newest 500 are not displayed. The code does not protect against this, and no document claims otherwise. It is listed here for completeness, and the planned *export* feature would let users keep a longer record.

---

## 8.7 The false-reassurance scenario

### Figure 8.6: Why an empty log proves little

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as Sentinel
    participant OS as Android (public APIs)
    participant X as Adversary at system level (A3)
    X->>OS: Records audio through a privileged path
    Note over OS,S: The OS does not report this to ordinary apps
    S->>S: Nothing arrives, nothing is logged
    U->>S: Opens the Log tab
    S-->>U: "No events yet"
    Note over U: Wrong conclusion: "I am safe"
    S-->>U: Settings tab: Limits text states this risk
```

The application's Settings screen, its README and the whitepaper all say this plainly. The mitigation is communication, not code.

---

## 8.8 Known weaknesses and mitigations

| Weakness | Effect | Mitigation or status |
|---|---|---|
| Service killed by OEM battery optimization | Events missed while it is dead | Foreground service with notification; the user should exclude Sentinel from battery optimization; gap detection is on the roadmap |
| Events before the service started | Not logged | By design: only changes after start are tracked |
| Camera "busy" for non-app reasons | False positives | Documented |
| Microphone callbacks expose limited information for other apps | Cannot always identify who records | Documented; attribution is best effort |
| Foreground-app attribution wrong | Wrong app named | Marked "Probably" in the UI |
| User uninstalls or clears the app | Log lost | Out of scope |
| Malicious app abuses Sentinel's non-exported components | None expected | Only the launcher activity is exported |

---

## 8.9 Handling vulnerability reports

Sentinel's security policy sets out a process and a safe harbor for good-faith research.

### Figure 8.7: Report handling commitments

```mermaid
flowchart LR
    R(["Private report<br/>(GitHub Security tab)"]) -->|"within 7 days"| A["Acknowledgement"]
    A -->|"within 14 days"| B["First assessment"]
    B -->|"within 90 days"| C["Fix or mitigation plan<br/>for confirmed issues"]
    C --> D["Credit in release notes<br/>if the reporter wants it"]
    B -. "severe issues" .-> E["Handled sooner"]
```

| In scope | Out of scope |
|---|---|
| Anything that makes Sentinel leak data off the device or expose its log to other apps | Anything requiring root, a compromised OS or physical access to an unlocked device |
| Bypasses of the app's own permission or storage protections | Known limits documented in the threat model |
| Supply-chain issues: build files, CI workflows, dependencies | Vulnerabilities in Android itself or in third-party libraries (report upstream) |
| Logic flaws that cause **false safety** | |

**Safe harbor.** Good-faith research on your own device, following the policy, will not be met with legal action. Do not access other people's data and do not degrade other people's devices.

---

## 8.10 Residual risk and summary

The honest summary fits in three sentences. Against ordinary apps and most stalkerware, Sentinel gives useful visibility. Against root, system-level and hardware adversaries, it gives **no guarantee**. Against anyone with unlocked physical access, it gives a record that can be erased.

The security of Sentinel therefore rests less on technical strength than on **calibrated trust**: knowing what an empty log can and cannot mean. The next chapter examines the strongest claim the project makes, that nothing leaves the device, and shows how anyone can verify it.

---

*Previous: [7. User Interface and Usage Guide](User-Interface-and-Usage-Guide) · Next: [9. Privacy and Verifiability](Privacy-and-Verifiability)*
