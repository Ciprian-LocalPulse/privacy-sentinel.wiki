# System Architecture

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 4 of 10 · *Components, threading, lifecycle and design decisions*

---

## Abstract

This chapter describes how Sentinel is put together. The application is a single Android module of nine Kotlin files, with one foreground service at its core, one local database, one notification helper, two small heuristics (attribution and permission audit) and a Jetpack Compose user interface. We present the system at four levels: the context in which it runs, the layering of components, the object model and the runtime behaviour (threads, lifecycle and event pipeline). We then record the design decisions and the trade-offs behind them. The architecture is intentionally plain: no dependency injection framework, no object-relational mapper, no network layer. Smallness is treated as a security property, because a codebase that can be read in an afternoon can be audited in an afternoon.

**Keywords:** architecture, foreground service, Jetpack Compose, SQLite, threading, lifecycle, separation of concerns.

---

## 4.1 System context

Sentinel talks to the Android framework, to the user, and to nothing else. There is no arrow leaving the device.

### Figure 4.1: Context diagram

```mermaid
flowchart LR
    U(("User"))
    subgraph Device["The user's Android device (trust boundary)"]
        direction LR
        subgraph Proc["Sentinel process"]
            SENT["Sentinel<br/>org.privacysentinel.app"]
        end
        subgraph FW["Android framework (public APIs)"]
            CAM["CameraManager"]
            AUD["AudioManager"]
            PWR["PowerManager"]
            USG["UsageStatsManager"]
            PKG["PackageManager"]
            NOT["NotificationManager"]
            SET["System Settings screens"]
        end
        OTH["Other apps<br/>(the observed parties)"]
    end
    NET["Internet"]
    U <--> SENT
    CAM -- "availability callbacks" --> SENT
    AUD -- "recording callbacks" --> SENT
    PWR -- "screen state" --> SENT
    USG -- "foreground events" --> SENT
    PKG -- "requested permissions" --> SENT
    SENT -- "alerts" --> NOT
    SENT -- "deep links" --> SET
    OTH -. "use sensors" .-> CAM
    OTH -. "use sensors" .-> AUD
    SENT x--x NET
    linkStyle 10 stroke:#c0392b,stroke-width:3px,stroke-dasharray: 5 5
```

The crossed red link is the most important line in the diagram: it is the connection that the manifest makes impossible (see Chapter 9).

---

## 4.2 Layered view

The code falls into four layers. Dependencies point downwards only.

### Figure 4.2: Layered component view

```mermaid
flowchart TB
    subgraph L1["Layer 1: Presentation (Jetpack Compose)"]
        MA["MainActivity.kt<br/>SentinelApp, LogTab, AppsTab, SettingsTab"]
        TH["Theme.kt<br/>SentinelTheme"]
    end
    subgraph L2["Layer 2: Runtime and orchestration"]
        MS["MonitorService<br/>foreground service"]
        BR["BootReceiver"]
        NF["Notifier<br/>channels and alerts"]
    end
    subgraph L3["Layer 3: Domain heuristics"]
        FR["ForegroundAppResolver<br/>probable app"]
        PA["PermissionAuditor<br/>apps with CAMERA or RECORD_AUDIO"]
    end
    subgraph L4["Layer 4: Persistence and settings"]
        ES["EventStore<br/>SQLite, 5000-row cap"]
        PR["Prefs<br/>SharedPreferences"]
    end
    MA --> MS
    MA --> ES
    MA --> PA
    MA --> FR
    MA --> PR
    TH --> MA
    BR --> MS
    BR --> PR
    MS --> NF
    MS --> FR
    MS --> ES
    MS --> PR
```

| Layer | Responsibility | Files | Non-blank lines |
|---|---|---|---|
| Presentation | Three tabs, monitoring switch, theming | `MainActivity.kt`, `Theme.kt` | 341 |
| Runtime | Sensor callbacks, boot restart, notifications | `MonitorService.kt`, `BootReceiver.kt`, `Notifier.kt` | 192 |
| Domain heuristics | Attribution and permission audit | `ForegroundAppResolver.kt`, `PermissionAuditor.kt` | 98 |
| Persistence | Event log and two boolean settings | `EventStore.kt`, `Prefs.kt` | 125 |

### Figure 4.3: Size of each source file

```mermaid
xychart-beta
    title "Non-blank Kotlin lines per file (total 756)"
    x-axis ["MainActivity", "MonitorService", "EventStore", "Notifier", "ForegroundApp", "PermAuditor", "Theme", "BootReceiver", "Prefs"]
    y-axis "Lines" 0 --> 350
    bar [319, 118, 113, 59, 53, 45, 22, 15, 12]
```

---

## 4.3 Object model

### Figure 4.4: Class diagram

```mermaid
classDiagram
    direction LR
    class MainActivity {
        +onCreate()
    }
    class MonitorService {
        -camerasInUse : HashSet
        -micActive : Boolean
        -registered : Boolean
        -io : ExecutorService
        +onStartCommand() Int
        +onDestroy()
        -record(sensor, state)
    }
    class BootReceiver {
        +onReceive(context, intent)
    }
    class EventStore {
        <<singleton>>
        +insert(sensor, state, app, screenOn, suspicious)
        +recent(limit) List
        +clear()
        +changes : StateFlow
        -MAX_ROWS : 5000
    }
    class SensorEvent {
        <<data>>
        +id : Long
        +timestamp : Long
        +sensor : String
        +state : String
        +app : String
        +screenOn : Boolean
        +suspicious : Boolean
    }
    class Prefs {
        <<object>>
        +monitoringEnabled()
        +alertAll()
    }
    class Notifier {
        <<object>>
        +ensureChannels()
        +monitorNotification()
        +alert()
    }
    class ForegroundAppResolver {
        <<object>>
        +hasUsageAccess() Boolean
        +probableForegroundApp() String
        +label() String
    }
    class PermissionAuditor {
        <<object>>
        +scan(ctx) List
    }
    class AppAccess {
        <<data>>
        +packageName : String
        +label : String
        +camera : Boolean
        +mic : Boolean
    }
    MainActivity ..> EventStore : reads log
    MainActivity ..> PermissionAuditor : scans
    MainActivity ..> Prefs : toggles
    MainActivity ..> MonitorService : start or stop
    BootReceiver ..> MonitorService : restarts
    BootReceiver ..> Prefs : checks enabled
    MonitorService --> EventStore : writes
    MonitorService ..> Notifier : alerts
    MonitorService ..> ForegroundAppResolver : attributes
    MonitorService ..> Prefs : alertAll
    EventStore o-- SensorEvent
    PermissionAuditor o-- AppAccess
```

---

## 4.4 Runtime view

### 4.4.1 Threading model

Callbacks arrive on the main thread, where Sentinel captures the device state it needs. Everything that can block runs on a single background executor.

### Figure 4.5: Threads and hand-offs

```mermaid
flowchart LR
    subgraph Main["Main thread"]
        CB1["Camera callback"]
        CB2["Audio callback"]
        CAP["Capture now:<br/>screen on? call mode?<br/>compute suspicious"]
        UI["Compose UI"]
    end
    subgraph IO["Single-thread executor (io)"]
        ATT["Usage query<br/>(only if start and access granted)"]
        INS["EventStore.insert<br/>+ trim to 5000"]
        ALR["Notifier.alert"]
    end
    subgraph DISP["Dispatchers.IO (UI side)"]
        RD["EventStore.recent(500)"]
        SC["PermissionAuditor.scan"]
    end
    CB1 --> CAP
    CB2 --> CAP
    CAP -- "io.execute" --> ATT
    ATT --> INS
    INS --> ALR
    INS -. "changes counter + 1" .-> UI
    UI -- "LaunchedEffect" --> RD
    UI -- "LaunchedEffect" --> SC
```

Two consequences follow. A slow usage-statistics query can never delay the callbacks. And because screen and call state are read *at the moment of the callback*, a delayed database write cannot record a stale state.

### 4.4.2 Service lifecycle

### Figure 4.6: MonitorService state machine

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Starting: startForegroundService (user switch or boot)
    Starting --> Watching: startForeground and callbacks registered
    Watching --> Watching: onStartCommand again (registered stays true)
    Watching --> Stopped: stopService (user switch off)
    Watching --> Killed: OS or OEM kills the process
    Killed --> Starting: START_STICKY restart
    Killed --> Stopped: restart denied or never happens
    note right of Killed
        Events during a gap are lost.
        Gap detection is on the roadmap.
    end note
    note right of Watching
        Callbacks registered once.
        Initial mic state is read, not logged.
    end note
```

### 4.4.3 Event pipeline

### Figure 4.7: From sensor callback to alert

```mermaid
sequenceDiagram
    autonumber
    participant OS as Android
    participant SV as MonitorService (main)
    participant IO as Executor (io)
    participant FR as ForegroundAppResolver
    participant DB as EventStore
    participant NF as Notifier
    participant UI as Compose UI
    OS->>SV: onCameraUnavailable(id) or onRecordingConfigChanged(list)
    SV->>SV: Edge detect (empty to non-empty, or back)
    SV->>SV: isInteractive, audioManager.mode
    SV->>SV: suspicious = start AND screen off AND NOT mic-in-call
    SV->>IO: execute(record)
    alt start event and Usage access granted
        IO->>FR: probableForegroundApp()
        FR-->>IO: package name or null
    end
    IO->>DB: insert(sensor, state, app, screenOn, suspicious)
    DB->>DB: trim rows beyond 5000
    DB-->>UI: changes counter incremented
    opt start AND (suspicious OR alert-on-every-use)
        IO->>NF: alert(title, text)
    end
    UI->>DB: recent(500) via LaunchedEffect
```

---

## 4.5 Deployment view

### Figure 4.8: What is on the device

```mermaid
flowchart TB
    subgraph APK["APK: org.privacysentinel.app"]
        M["Manifest<br/>6 permissions, 1 exported component"]
        K["Compiled Kotlin and Compose"]
        R["Resources<br/>values and values-ro, 42 strings each"]
    end
    subgraph PRIV["App-private storage (not backed up, not transferred)"]
        DB[("events.db<br/>table: events")]
        SP[("settings.xml<br/>monitoring, alert_all")]
    end
    subgraph SYS["System-owned"]
        N1["Ongoing notification<br/>channel: Monitoring status (low)"]
        N2["Alert notifications<br/>channel: Alerts (high)"]
    end
    K --> DB
    K --> SP
    K --> N1
    K --> N2
```

Exported components: only `MainActivity` (the launcher). `MonitorService` and `BootReceiver` are `exported="false"`. There is no content provider, no web view and no deserialization of external data.

---

## 4.6 Design decisions and trade-offs

| Decision | Alternative considered | Rationale | Trade-off accepted |
|---|---|---|---|
| Foreground service with persistent notification | WorkManager, JobScheduler | Callbacks must be registered continuously; background-only components cannot hold them reliably | A permanent notification; battery-optimization exposure |
| `specialUse` foreground service type | A sensor-specific type | Sentinel does not use the sensors; declaring a camera or microphone type would be misleading | Needs a declared subtype property; Play Store review would require a justification |
| `SQLiteOpenHelper`, no ORM | Room | Fewer dependencies, easier to read, one table | Hand-written cursor code |
| No dependency injection | Hilt, Koin | A nine-file app does not need it | Singletons via `object` and a double-checked `EventStore.get` |
| Compose single activity, three tabs | Multi-activity | Simple state sharing and one exported component | Navigation is a local `tab` index, not a nav graph |
| Edge detection with set and boolean | Logging every callback | One start and one stop per session, easy to read in the log | Overlapping camera IDs are folded into one session |
| Capture state on the main thread, work on one executor | Everything on one thread | Callbacks never block; ordering of writes is preserved | Slight code complexity in `record()` |
| `START_STICKY` and `BootReceiver` | Rely on the user to reopen | Resumes monitoring after kills and reboots | Cannot defeat an OEM that refuses to restart the service |

### Figure 4.9: Design principles and where they are enforced

```mermaid
flowchart LR
    subgraph P["Security design principles (SECURITY.md)"]
        P1["1. No INTERNET permission"]
        P2["2. No third-party SDKs"]
        P3["3. Local data only"]
        P4["4. Public APIs only"]
        P5["5. Minimal permissions"]
        P6["6. Non-exported components"]
    end
    subgraph E["Enforcement"]
        E1["Manifest + CI aapt check"]
        E2["Build files + Dependabot"]
        E3["allowBackup false +<br/>data_extraction_rules"]
        E4["Code review +<br/>CONTRIBUTING rule 3"]
        E5["PRIVACY_POLICY justification table"]
        E6["Manifest exported flags"]
    end
    P1 --> E1
    P2 --> E2
    P3 --> E3
    P4 --> E4
    P5 --> E5
    P6 --> E6
```

---

## 4.7 Summary

Sentinel's architecture is a thin pipeline: **two OS callbacks, one decision function, one table, one notification**. Everything else is presentation or a small heuristic. That simplicity limits the attack surface, makes the privacy argument checkable, and keeps the code open to independent review. The next chapter looks inside the decision function.

---

*Previous: [3. Requirements, Installation and Build](Requirements-Installation-and-Build) · Next: [5. Detection Engine](Detection-Engine)*
