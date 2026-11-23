# User Interface and Usage Guide

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 7 of 10 · *Screens, how to read them, and what to do with what you see*

---

## Abstract

A privacy tool is only as useful as the user's ability to read its output correctly. This chapter documents the user interface of Sentinel: a single Jetpack Compose activity with a monitoring switch and three tabs (Log, Apps, Settings). We describe the layout of each screen, the anatomy of a log entry, the alert behaviour, and the way the interface refreshes. We then turn to use: five usage scenarios, an interpretation guide for the *Suspicious* flag, and a troubleshooting table that connects each symptom to its cause in the code. The guiding principle of the interface is **plain language with honest hedging**: events say "Probably", unknown attribution says "App unknown", and the Settings tab states the application's limits in full.

**Keywords:** user interface, Jetpack Compose, usability, alerts, interpretation, troubleshooting, localization.

---

## 7.1 Interface map

The whole application is one activity (`MainActivity`) hosting one composable (`SentinelApp`). A header row and the monitoring switch are always visible. Below them, a tab row selects one of three panels.

### Figure 7.1: Navigation and state

```mermaid
stateDiagram-v2
    [*] --> LogTab: app opens (tab index 0)
    LogTab --> AppsTab: tap Apps
    LogTab --> SettingsTab: tap Settings
    AppsTab --> LogTab: tap Log
    AppsTab --> SettingsTab: tap Settings
    SettingsTab --> LogTab: tap Log
    SettingsTab --> AppsTab: tap Apps
    AppsTab --> SystemPrivacy: tap System privacy settings
    AppsTab --> AppSettings: tap Settings on a row
    SettingsTab --> UsageAccess: tap Grant
    SystemPrivacy --> AppsTab: back, list refreshes on resume
    AppSettings --> AppsTab: back, list refreshes on resume
    UsageAccess --> SettingsTab: back, status refreshes on resume
    note right of AppsTab
        Opens other system screens.
        If an OEM lacks a screen,
        the tap is ignored safely.
    end note
```

### Figure 7.2: Screen layout (wireframe)

```text
┌─────────────────────────────────────────┐
│  Sentinel                               │  header
├─────────────────────────────────────────┤
│  Monitoring                      [ ON ] │  always visible
│  Watches in the background when the     │
│  camera or microphone is used.          │
├───────────────┬───────────────┬─────────┤
│     Log       │     Apps      │Settings │  tab row
├───────────────┴───────────────┴─────────┤
│                         [ Clear log ]   │
│  Microphone started          Suspicious │  <- red label
│  Nov 23, 2026, 3:12:08 AM · screen off  │
│  · App unknown                          │
│ ─────────────────────────────────────── │
│  Camera stopped                         │
│  Nov 22, 2026, 9:41:55 PM               │
│ ─────────────────────────────────────── │
│  Camera started                         │
│  Nov 22, 2026, 9:41:20 PM · Probably:   │
│  Video Chat                             │
└─────────────────────────────────────────┘
```

*The entries above are an invented illustration of the layout, not real data.*

---

## 7.2 The Log tab

### 7.2.1 Anatomy of an entry

### Figure 7.3: How one line of text is assembled

```mermaid
flowchart LR
    subgraph Title["Headline"]
        T1["sensor + state selects one of:<br/>Camera started, Camera stopped,<br/>Microphone started, Microphone stopped"]
    end
    subgraph Support["Supporting line, joined with a middle dot"]
        S1["Date and time<br/>(device locale, medium format)"]
        S2["'screen off'<br/>only if the screen was off"]
        S3["Start events only:<br/>'Probably: app label'<br/>or 'App unknown'"]
    end
    subgraph Trail["Trailing label"]
        R1["'Suspicious' in the error colour<br/>only if flagged"]
    end
    T1 --> S1 --> S2 --> S3
    S3 --> R1
```

| Element | Shown when | Source |
|---|---|---|
| Headline | Always | `sensor` and `state` columns |
| Date and time | Always | `ts`, formatted with the device locale |
| *screen off* | The screen was not interactive | `screen_on = 0` |
| *Probably: name* | Start event with a known app | `app`, resolved to a label at display time |
| *App unknown* | Start event with no app | `app` is null |
| *Suspicious* (red) | The rule in Chapter 5 matched | `suspicious = 1` |

Stop events never show an app name and are never flagged. Newest entries come first, up to 500 are shown, and **Clear log** (disabled when the list is empty) erases everything.

### 7.2.2 Empty state

When there are no entries the tab reads *"No events yet. Turn monitoring on, then open the camera to test."* This is the first test of a new installation.

---

## 7.3 The Apps tab

The tab lists every installed app that **requests** camera or microphone permission, with the current state of each.

| Display | Meaning |
|---|---|
| `Camera: allowed` | The app requests the permission and it is currently granted |
| `Camera: not allowed` | The app requests the permission and it is not granted |
| `Camera: n/a` | The app does not request this permission |
| Order | Apps that currently hold camera or microphone permission come first, then alphabetical |
| **Settings** button | Opens that app's system details page, where you can revoke the permission |
| **System privacy settings** | Opens the Android privacy settings (including the camera and microphone switches on Android 12+) |

The list refreshes every time you return to the app, so a revocation made in system settings appears immediately.

### Figure 7.4: The audit loop

```mermaid
flowchart LR
    A["Open Apps tab"] --> B["Scan installed packages"]
    B --> C["Sort: holders first"]
    C --> D{"Something<br/>unexpected?"}
    D -- "No" --> E(["Done"])
    D -- "Yes" --> F["Tap Settings on that row"]
    F --> G["Android app details page"]
    G --> H["Revoke the permission"]
    H --> I["Return to Sentinel"]
    I --> B
```

---

## 7.4 The Settings tab

| Control | Behaviour |
|---|---|
| **Identify the probable app** | Shows *Grant* (opens Usage access settings) or *Granted*. Optional. |
| **Alert on every use** | Off by default. When off, only suspicious starts raise an alert. When on, every camera or microphone start does. |
| **Limits** | A permanent statement that Sentinel detects and reports through public APIs, cannot block other software or the system, shows only a best-guess app, and has no internet permission. |

The *Limits* text is part of the design. It exists so that an empty log is never mistaken for proof of safety.

### Localization

The interface is available in **English** and **Romanian**, with 42 strings in each. For example, the tab names are *Log, Apps, Settings* in English and *Jurnal, Aplicații, Setări* in Romanian. Contributions of more languages are welcome; each string must be added to both `values/strings.xml` and the new `values-xx/strings.xml`.

---

## 7.5 Notifications

| Notification | Channel | Importance | Behaviour |
|---|---|---|---|
| *Sentinel is watching the camera and microphone. Nothing leaves your phone.* | Monitoring status | Low | Ongoing and silent; required for a foreground service; tapping it opens the app |
| Alerts (for example *Microphone active with the screen off*) | Alerts | High | Auto-dismiss on tap, opens the app; up to 50 alert slots are reused cyclically |

### Figure 7.5: What a user sees over time

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant N as Notification shade
    participant A as Sentinel app
    Note over U,A: Monitoring on, phone in pocket
    N-->>U: Ongoing: Sentinel is watching (silent)
    Note over N: Microphone starts, screen off
    N-->>U: High priority alert: Microphone active with the screen off
    U->>N: Taps the alert
    N->>A: Opens Sentinel
    A-->>U: Log tab: entry marked Suspicious
    U->>A: Reads time, screen off, probable app
    U->>A: Apps tab, then Settings, then revoke if needed
```

---

## 7.6 Usage scenarios

### Scenario 1: Check that Sentinel works on your phone (five minutes)

1. Install, allow notifications, switch **Monitoring** on.
2. Open the camera app, then close it. Expect *Camera started* then *Camera stopped* (test T1).
3. Record a voice memo, then stop it. Expect *Microphone started* and *Microphone stopped* (T2).
4. Start a recording and turn the screen off. Expect a *Suspicious* entry and an alert (T3).

If one of these fails on your device, please report it using the results table in Chapter 10.

### Scenario 2: "My phone's microphone light came on at night"

Open the **Log**. Look for a *Suspicious* entry around that time. Read the time, whether the screen was off and the probable app. Then follow the interpretation guide in 7.7.

### Scenario 3: Housekeeping after installing many apps

Open **Apps**. Scan for apps that hold camera or microphone permission and do not need it (a flashlight app, a simple game). Use **Settings** on each row to revoke.

### Scenario 4: A new app asks for the camera

Install the app, use it normally, then check the **Log** for what appeared. With Usage access granted, the entries show *Probably: &lt;that app&gt;*.

### Scenario 5: Reduce noise

If *Suspicious* alerts from a legitimate scheduled recorder bother you, leave **Alert on every use** off, and rely on the Log. The flag is a prompt to look, not a verdict.

---

## 7.7 Interpreting a *Suspicious* entry

### Figure 7.6: Decision guide

```mermaid
flowchart TD
    A(["Suspicious entry"]) --> B{"Do you recognise<br/>the time?"}
    B -- "Yes: voice recorder,<br/>alarm, scheduled task" --> C["Probably legitimate.<br/>Consider whether that app<br/>needs the permission."]
    B -- "No" --> D{"Does it say<br/>Probably: app?"}
    D -- "Yes" --> E["Open Apps tab,<br/>inspect that app"]
    D -- "No: App unknown" --> F["Attribution is limited:<br/>Usage access off, or no app<br/>found. Review all holders<br/>in the Apps tab"]
    E --> G{"Does the app<br/>need the sensor?"}
    F --> G
    G -- "No" --> H["Revoke the permission<br/>or uninstall the app"]
    G -- "Yes or unsure" --> I["Check whether it repeats.<br/>Use the System privacy<br/>settings switches if needed"]
    H --> J["Watch the Log for recurrence"]
    I --> J
    J --> K{"Still happening<br/>with no known app?"}
    K -- "Yes" --> L["Possible adversary below the<br/>app layer. See Chapter 8 and<br/>consider a hardened OS or<br/>a hardware kill switch"]
    K -- "No" --> M(["Resolved"])
```

Two reminders. First, *Probably* names the app that was on screen, which is not necessarily the app that used the sensor. Second, an empty log does not prove that nothing happened: see the limits in Chapter 8.

---

## 7.8 Troubleshooting

| Symptom | Likely cause (from the code and docs) | What to do |
|---|---|---|
| The Log stays empty | Monitoring is off, or the service was stopped by the OS | Check the switch and the ongoing notification; exclude Sentinel from battery optimization |
| Events missing after a long idle period | OEM battery management killed the service | Battery optimization exemption; test T11 |
| Every row says *App unknown* | Usage access not granted | Settings tab, **Grant** |
| *App unknown* even with Usage access | No foreground event in the last 12 hours, the last app was moved to the background (for example the screen turned off), or the app found was Sentinel itself | Expected in some cases; it is a heuristic |
| No alerts appear | Notification permission denied (Android 13+), or the notification channel was muted in system settings | Allow notifications for Sentinel |
| A non-suspicious use shows no alert | *Alert on every use* is off | Turn it on in Settings |
| Calls trigger *Suspicious* | The audio mode did not report a call at the moment the recording began | Report device and Android version (tests T4, T5) |
| A camera event when you did not open the camera | Some devices mark the camera busy for non-app reasons, or the service started while a camera was busy | Check against the camera behaviour in Chapter 5 |
| The Apps tab shows nothing | The scan returned no apps, or is still loading (a spinner is shown) | Wait; return to the tab |
| A Settings button does nothing | The OEM lacks that settings screen; the app ignores the failure | Use system Settings manually |

---

## 7.9 Summary

The interface is deliberately small: one switch, three tabs, one line of text per event. Its wording tells the truth about its limits. Used well, the Log answers *"when?"*, the flag answers *"was this unexpected?"*, the probable app suggests *"who?"*, and the Apps tab gives the means to act. The following chapters examine how far this evidence can be trusted.

---

*Previous: [6. Data Model and Persistence](Data-Model-and-Persistence) · Next: [8. Threat Model and Security Analysis](Threat-Model-and-Security-Analysis)*
