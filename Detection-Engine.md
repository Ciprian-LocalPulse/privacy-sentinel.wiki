# Detection Engine

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 5 of 10 · *How Sentinel decides that a sensor was used, and that the use was suspicious*

---

## Abstract

The detection engine is the part of Sentinel that turns two operating-system callbacks into a readable history. This chapter specifies it precisely. We give the state machines for the camera and the microphone, the single rule that marks an event *Suspicious*, the alert policy, and the optional heuristic that guesses the responsible app. For each part we state what the algorithm guarantees and, more importantly, where it can be wrong. The engine is deliberately simple: a set, a boolean, one conjunction and one fold over a list of events. It will produce false positives and false negatives. Its purpose is to prompt the user to look, and it does not issue a verdict.

**Keywords:** edge detection, state machine, heuristic, false positives, attribution, AudioRecordingCallback, CameraManager.

---

## 5.1 Overview of the engine

Detection runs in `MonitorService`. It has three stages, shown below.

### Figure 5.1: The three stages

```mermaid
flowchart LR
    subgraph S1["Stage 1: Sense"]
        A["Camera availability<br/>callback"]
        B["Audio recording<br/>callback"]
    end
    subgraph S2["Stage 2: Decide"]
        C["Edge detection<br/>idle to busy, busy to idle"]
        D["Context capture<br/>screen, call mode"]
        E{"Suspicious?"}
    end
    subgraph S3["Stage 3: Act"]
        F["Attribute (optional)"]
        G["Write log entry"]
        H{"Alert?"}
        I["Notification"]
    end
    A --> C
    B --> C
    C --> D --> E
    E --> F --> G --> H
    H -- "yes" --> I
    H -- "no" --> J(["Done"])
    I --> J
```

---

## 5.2 Camera detection

### 5.2.1 Principle

Sentinel never opens a camera. It registers a `CameraManager.AvailabilityCallback`. When another app opens a camera device, the framework reports that device as *unavailable*. When the app releases it, the device is reported *available* again. Sentinel keeps the set of camera IDs that are currently unavailable.

### 5.2.2 Specification

| Event from the OS | Action | Log entry |
|---|---|---|
| `onCameraUnavailable(id)` and the set was **empty** | add `id` | `camera / start` |
| `onCameraUnavailable(id)` and the set was non-empty | add `id` | none |
| `onCameraAvailable(id)` and removing `id` **empties** the set | remove `id` | `camera / stop` |
| `onCameraAvailable(id)` otherwise | remove `id` if present | none |

The set matters because some devices make several camera IDs unavailable at once when one is opened. Without it, a single session would produce several start events.

### Figure 5.2: Camera state machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> InUse: unavailable(id) with empty set, log camera start
    InUse --> InUse: unavailable(another id), add to set, no log
    InUse --> InUse: available(id) with others still unavailable, no log
    InUse --> Idle: available(id) empties the set, log camera stop
    Idle --> Idle: available(id) not in set, ignored
```

---

## 5.3 Microphone detection

### 5.3.1 Principle

Sentinel registers an `AudioManager.AudioRecordingCallback`. Each time the set of active recordings changes, the framework passes the current list of recording configurations. For recordings made by other apps, Android deliberately limits the detail given to unprivileged callers. Sentinel therefore uses only one bit of information: **is the list empty or not?**

### 5.3.2 Specification

| Previous `micActive` | List is | Action | Log entry |
|---|---|---|---|
| false | non-empty | set true | `mic / start` |
| true | empty | set false | `mic / stop` |
| true | non-empty | unchanged | none |
| false | empty | unchanged | none |

At service start Sentinel **reads** the current state (`activeRecordingConfigurations.isNotEmpty()`) without logging it, so that only *changes* are recorded.

### Figure 5.3: Microphone state machine

```mermaid
stateDiagram-v2
    [*] --> Init
    Init --> Silent: service starts, no active recording
    Init --> Recording: service starts, recording already active (not logged)
    Silent --> Recording: list becomes non-empty, log mic start
    Recording --> Silent: list becomes empty, log mic stop
    Recording --> Recording: list changes but stays non-empty, no log
    Silent --> Silent: list stays empty, no log
```

---

## 5.4 The "suspicious" rule

### 5.4.1 Definition

Only **start** events can be suspicious. A start event is flagged when the screen is not interactive, unless it is a microphone event during a phone or communication call.

```text
suspicious = isStart
             AND NOT screenInteractive
             AND NOT (sensor == MIC AND audioMode IN {MODE_IN_CALL, MODE_IN_COMMUNICATION})
```

### Figure 5.4: Decision tree

```mermaid
flowchart TD
    A(["Sensor event arrives"]) --> B{"Is it a start event?"}
    B -- "No (stop)" --> N1["Not suspicious"]
    B -- "Yes" --> C{"Screen interactive?"}
    C -- "Yes (screen on)" --> N2["Not suspicious"]
    C -- "No (screen off)" --> D{"Sensor is microphone?"}
    D -- "No (camera)" --> S1["SUSPICIOUS"]
    D -- "Yes" --> E{"Audio mode is in call<br/>or in communication?"}
    E -- "Yes" --> N3["Not suspicious<br/>(phone or VoIP call)"]
    E -- "No" --> S2["SUSPICIOUS"]
    classDef bad fill:#fde2e2,stroke:#c0392b,color:#000
    classDef good fill:#e3f4e1,stroke:#2e8b57,color:#000
    class S1,S2 bad
    class N1,N2,N3 good
```

### 5.4.2 Truth table

| # | Sensor | Event | Screen | In call | **Suspicious** |
|---|---|---|---|---|---|
| 1 | camera | start | on | n/a | No |
| 2 | camera | start | off | any | **Yes** |
| 3 | mic | start | on | any | No |
| 4 | mic | start | off | no | **Yes** |
| 5 | mic | start | off | yes | No |
| 6 | any | stop | any | any | No |

Row 2 is worth noting. The call exemption applies to the microphone only. A camera start with the screen off is flagged even during a call.

### 5.4.3 Why this rule

The rule is intentionally simple and explainable. A user can read the line above, understand it and predict what it will do. The price is imprecision, discussed in section 5.7.

### 5.4.4 Alert policy

A notification is posted when the event is a **start** and either the event is suspicious or the user has switched on *Alert on every use*.

| Sensor | Suspicious? | Alert title |
|---|---|---|
| Camera | Yes | Camera active with the screen off |
| Camera | No (alert on every use) | Camera in use |
| Microphone | Yes | Microphone active with the screen off |
| Microphone | No (alert on every use) | Microphone in use |

The alert body shows *"Probably: &lt;app&gt;"* when attribution found an app, and otherwise *"Open Sentinel to see the log."* Alerts go to a high-importance channel, and the ongoing monitoring notification goes to a low-importance, silent one.

---

## 5.5 Capturing context safely

Context must describe the moment of the callback, not the moment of the database write. The code therefore reads screen state and audio mode on the main thread inside `record()`, and only then hands the work to the executor.

### Figure 5.5: Why context is captured first

```mermaid
sequenceDiagram
    autonumber
    participant OS as Android
    participant M as Main thread
    participant X as Executor
    OS->>M: callback (sensor started)
    M->>M: screenOn = isInteractive
    M->>M: inCall = audio mode check
    M->>M: suspicious = rule(screenOn, inCall, sensor)
    M->>X: execute { usage query, insert, alert }
    Note over M,X: The screen may change state<br/>before the executor runs,<br/>but the captured values stay correct.
    X->>X: insert row with captured values
```

---

## 5.6 Probable-app attribution

### 5.6.1 What it answers

If the user grants *Usage access*, Sentinel queries the usage events of the last **12 hours** and replays them in order. It keeps the package of the most recent *moved to foreground* event, and clears it when that same package is *moved to background*. The result is "the app that appears to be on screen". Sentinel's own package is excluded.

This answers *"which app was on screen?"*. It does **not** answer *"which app opened the sensor?"* That is why the interface says **Probably**.

### Figure 5.6: Attribution algorithm

```mermaid
flowchart TD
    S(["Start event, Usage access granted"]) --> Q["queryEvents(now - 12 h, now)"]
    Q --> L{"More events?"}
    L -- "No" --> R{"current is null<br/>or is Sentinel itself?"}
    L -- "Yes" --> T{"Event type"}
    T -- "MOVE_TO_FOREGROUND" --> F["current = package"]
    T -- "MOVE_TO_BACKGROUND" --> G{"package equals current?"}
    T -- "other" --> L
    G -- "Yes" --> H["current = null"]
    G -- "No" --> L
    F --> L
    H --> L
    R -- "Yes" --> U(["Return null: App unknown"])
    R -- "No" --> V(["Return current: Probably app"])
```

The loop is linear in the number of usage events in the window. Attribution is only attempted for start events, and only on the background executor.

### 5.6.2 Expected weaknesses (from reading the algorithm)

- A background app that opens the sensor while another app is on screen is blamed on the **foreground** app.
- When the screen is off, the previously visible app has typically been moved to the background, so the algorithm may return *unknown* in exactly the cases that are flagged *Suspicious*. This is a hypothesis from reading the code; test case T7 and a screen-off variant of it would confirm or refute it on real devices.
- If the user never granted Usage access, attribution is skipped entirely, and the row reads *App unknown*.

---

## 5.7 Error analysis

### Figure 5.7: What the verdict can and cannot mean

| | Sensor really misused | Sensor used legitimately |
|---|---|---|
| **Flagged Suspicious** | True positive (for example a hidden recorder at 3 a.m.) | **False positive** (for example a scheduled voice recorder or an alarm-style app) |
| **Not flagged** | **False negative** (hostile use while the screen is on, or during a call, or hidden below the OS) | True negative (you opened the camera yourself) |

| Error type | Cause | Consequence for the user |
|---|---|---|
| False positive | Legitimate screen-off use: scheduled recorders, voice assistants, background media apps | An unnecessary alert; the user should look, not panic |
| False negative | Misuse while the screen is on; misuse during calls (microphone); activity Android does not report | False reassurance: see the residual-risk discussion in Chapter 8 |
| Missing event | Service killed by an aggressive OEM power manager | A gap in the log with no warning (gap detection is planned) |
| Camera noise | Some devices report the camera busy for non-app reasons | Occasional spurious camera events |
| Pre-start use | Use that began before the service started | Not logged by design for the microphone (see 5.8) |

### Figure 5.8: A constructed example (not a measurement)

The timeline below is an illustration of how the rule behaves. The numbers are invented to show the logic.

```mermaid
gantt
    title Constructed example of a night-time microphone session
    dateFormat HH:mm
    axisFormat %H:%M
    section Screen
    Screen on          :done, s1, 23:00, 15m
    Screen off         :crit, s2, 23:15, 45m
    section Microphone
    Recording active   :active, m1, 23:30, 4m
    section Sentinel
    Start flagged as suspicious :milestone, e1, 23:30, 0m
    Stop logged                 :milestone, e2, 23:34, 0m
```

---

## 5.8 Edge cases found by code reading

These are not measured results. They are questions that the code raises and that the test plan should answer.

| ID | Observation | Why it matters | How to check |
|---|---|---|---|
| E1 | The microphone's initial state is read and **not logged** at service start, but the camera callback has no equivalent step. According to the API documentation, the first registration triggers an immediate callback with the current state of each camera. A camera already unavailable at that moment would produce a `camera / start` entry when the service starts | The two sensors are treated asymmetrically at start-up | Start monitoring while the camera app is open; start it again after reboot (T8) |
| E2 | The "in call" exemption reads the audio mode at the instant of the callback. The relative order of the mode change and the recording callback is not specified in the code | A call could be flagged if the mode changes slightly later | T4 and T5 on several devices |
| E3 | Attribution replays only 12 hours of usage events | An app that has been in the foreground longer than that is not found | Long-idle test |
| E4 | `MOVE_TO_FOREGROUND` and `MOVE_TO_BACKGROUND` are the older event constants (the code suppresses the deprecation warning) | They are still delivered, but newer constants exist | Review on newer Android versions |
| E5 | Overlapping camera sessions from different apps are folded into one start and one stop | The log cannot distinguish two apps that share the camera in sequence without a gap | Concurrent camera use test |

### Figure 5.9: Where each limitation sits in the pipeline

```mermaid
flowchart LR
    A["OS reports<br/>(limited detail)"] --> B["Edge detection<br/>E1 E5"]
    B --> C["Context capture<br/>E2"]
    C --> D["Attribution<br/>E3 E4 + heuristic limit"]
    D --> E["Log"]
    X1["Service killed:<br/>missing events"] -.-> B
    X2["Hidden below OS:<br/>never reported"] -.-> A
    classDef limit fill:#fff4d6,stroke:#b8860b,color:#000
    class X1,X2 limit
```

---

## 5.9 Summary

The engine has four moving parts: a **set** for the camera, a **boolean** for the microphone, a **conjunction** for suspicion and a **fold** for attribution. It records changes, not contents, and it says "probably" when it guesses. It cannot be more certain than the public APIs allow. The next chapter looks at what happens to each event once it has been decided.

---

*Previous: [4. System Architecture](System-Architecture) · Next: [6. Data Model and Persistence](Data-Model-and-Persistence)*
