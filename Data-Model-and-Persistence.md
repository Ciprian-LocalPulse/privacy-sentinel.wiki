# Data Model and Persistence

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 6 of 10 · *What is stored, where, for how long, and how the interface stays in sync*

---

## Abstract

Everything Sentinel knows is held in one SQLite table and two boolean settings. This chapter specifies that data model: the schema, the meaning of each column, the retention rule that caps the log at 5,000 events, the reactive mechanism that keeps the interface current, the concurrency guarantees, and the rules that keep the data out of cloud backups and device transfers. Because the application is a privacy tool, we also classify each stored field by sensitivity and list what is deliberately **not** stored. The design favours minimalism: no audio, no images, no location, no content of any kind. A record says only *that* something happened, *when*, in *what screen state*, and, optionally, which package was probably in the foreground.

**Keywords:** SQLite, data minimization, retention, StateFlow, backups, schema, concurrency.

---

## 6.1 Overview

### Figure 6.1: The complete persistent state of the application

```mermaid
erDiagram
    EVENTS {
        INTEGER id PK "AUTOINCREMENT, ordering key"
        INTEGER ts "NOT NULL, epoch milliseconds"
        TEXT sensor "NOT NULL, camera or mic"
        TEXT state "NOT NULL, start or stop"
        TEXT app "nullable, package name"
        INTEGER screen_on "NOT NULL, 0 or 1"
        INTEGER suspicious "NOT NULL, 0 or 1"
    }
    SETTINGS {
        BOOLEAN monitoring "default false"
        BOOLEAN alert_all "default false"
    }
    INSTALLED_APP {
        TEXT packageName "resolved at display time"
    }
    EVENTS }o--o| INSTALLED_APP : "refers by package name, not a foreign key"
```

`INSTALLED_APP` is not stored by Sentinel. It is shown to make clear that the `app` column holds a bare package name, and that the human-readable label is looked up when a row is displayed. If the app has been uninstalled since, the interface falls back to showing the package name.

---

## 6.2 The event table

### 6.2.1 Schema

```sql
CREATE TABLE events (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    ts         INTEGER NOT NULL,
    sensor     TEXT    NOT NULL,
    state      TEXT    NOT NULL,
    app        TEXT,
    screen_on  INTEGER NOT NULL,
    suspicious INTEGER NOT NULL
)
```

The database file is `events.db`, schema version **1**. The upgrade handler is empty ("nothing to migrate yet"), so the first schema change will need a real migration.

### 6.2.2 Field semantics

| Column | Kotlin field | Values | Meaning | Sensitivity |
|---|---|---|---|---|
| `id` | `id: Long` | auto-increment | Unique, monotonic; used for ordering and trimming | None |
| `ts` | `timestamp: Long` | epoch ms | Wall-clock time when the event was written | Low: reveals *when* a sensor was used |
| `sensor` | `sensor: String` | `camera`, `mic` | Which sensor | Low |
| `state` | `state: String` | `start`, `stop` | Edge direction | Low |
| `app` | `app: String?` | package name or null | Probable foreground app (start events only, with Usage access) | **Medium**: names an app on the user's phone |
| `screen_on` | `screenOn: Boolean` | 0 / 1 | Whether the screen was interactive at the callback | Low |
| `suspicious` | `suspicious: Boolean` | 0 / 1 | Result of the rule in Chapter 5 | Low |

### 6.2.3 What is never stored

| Not stored | Because |
|---|---|
| Audio, video or images | Sentinel never opens a sensor and never reads sensor data |
| Message, file or contact content | Not read at all |
| Location | Not read at all |
| Identifiers of the user or the device | Not needed for any feature |
| Network data | The app has no network permission |

---

## 6.3 Retention

### 6.3.1 Rule

After every insert, Sentinel deletes all rows that are not among the most recent 5,000:

```sql
DELETE FROM events
WHERE id NOT IN (SELECT id FROM events ORDER BY id DESC LIMIT 5000)
```

Because `id` only grows, "most recent by `id`" and "most recent in time" coincide for normal use. The log therefore behaves like a ring buffer: the oldest event is evicted when the 5,001st arrives.

The user interface reads at most **500** rows (`recent(limit = 500)`), newest first, even though up to 5,000 are kept.

### Figure 6.2: Retention behaviour (deterministic, derived from the constants)

```mermaid
xychart-beta
    title "Rows kept and rows shown as events accumulate"
    x-axis "Events inserted so far" ["0", "500", "1000", "2000", "3000", "4000", "5000", "6000", "8000", "10000"]
    y-axis "Rows" 0 --> 10000
    line [0, 500, 1000, 2000, 3000, 4000, 5000, 5000, 5000, 5000]
    line [0, 500, 500, 500, 500, 500, 500, 500, 500, 500]
```

*Upper line: rows stored (cap 5,000). Lower line: rows loaded by the Log tab (cap 500).*

### 6.3.2 Lifecycle of a record

### Figure 6.3: From capture to deletion

```mermaid
stateDiagram-v2
    [*] --> Captured: callback fires, context read
    Captured --> Persisted: insert into events
    Persisted --> Visible: within newest 500, shown in Log tab
    Persisted --> Stored_only: older than 500, kept but not shown
    Visible --> Stored_only: newer events push it down
    Stored_only --> Evicted: beyond newest 5000, trimmed on insert
    Visible --> Cleared: user taps Clear log
    Stored_only --> Cleared: user taps Clear log
    Persisted --> Removed: app uninstalled
    Evicted --> [*]
    Cleared --> [*]
    Removed --> [*]
```

There are exactly three ways data leaves the table: automatic eviction, **Clear log**, and uninstalling the app.

---

## 6.4 Settings

Two booleans live in a private `SharedPreferences` file named `settings`.

| Key | Default | Set by | Read by |
|---|---|---|---|
| `monitoring` | `false` | Monitoring switch in the main screen | `BootReceiver` (decides whether to restart after reboot) |
| `alert_all` | `false` | "Alert on every use" switch | `MonitorService.record()` (decides whether non-suspicious starts alert) |

The settings are written with `apply()` (asynchronous). They contain no personal data.

---

## 6.5 Keeping the interface in sync

The log screen does not poll. A process-wide counter tells it when to reload.

### Figure 6.4: Reactive refresh

```mermaid
sequenceDiagram
    autonumber
    participant SV as MonitorService (io thread)
    participant ES as EventStore
    participant SF as changes (StateFlow of Int)
    participant LT as LogTab (Compose)
    participant IO as Dispatchers.IO
    SV->>ES: insert(...)
    ES->>ES: INSERT then trim to 5000
    ES->>SF: update { it + 1 }
    SF-->>LT: collectAsState emits new version
    LT->>LT: LaunchedEffect(version) restarts
    LT->>IO: withContext(IO) { recent() }
    IO-->>LT: List of SensorEvent (up to 500)
    LT->>LT: Recompose LazyColumn
    Note over LT: Clear log follows the same path:<br/>clear() also increments the counter.
```

The counter is a `MutableStateFlow<Int>` in the `EventStore` companion object. The service and the activity live in the same process, so both see the same instance.

---

## 6.6 Concurrency

| Concern | Mechanism |
|---|---|
| Single database instance | `EventStore.get()` uses double-checked locking with a `@Volatile` instance |
| Serialized access | `insert`, `recent` and `clear` are `@Synchronized` |
| Write ordering | The service uses a **single-thread** executor, so inserts happen in callback order |
| UI reads | Done on `Dispatchers.IO`, never on the main thread |
| Notification counter | `Notifier.alert` is `@Synchronized`; ids cycle through 100 to 149 |

### Figure 6.5: Who touches the database

```mermaid
flowchart LR
    W["MonitorService<br/>executor thread"] -- "insert()" --> ES[("EventStore<br/>@Synchronized")]
    R["LogTab<br/>Dispatchers.IO"] -- "recent()" --> ES
    C["LogTab<br/>Clear log"] -- "clear()" --> ES
    ES --> DB[("events.db")]
```

---

## 6.7 Isolation from backups and transfer

Three independent settings keep the data on the device.

| Setting | Effect |
|---|---|
| `android:allowBackup="false"` in the manifest | Opts out of the legacy backup mechanism |
| `data_extraction_rules.xml`, `<cloud-backup>` | Excludes shared preferences and databases from cloud backup |
| `data_extraction_rules.xml`, `<device-transfer>` | Excludes shared preferences and databases from device-to-device transfer |

### Figure 6.6: Boundaries around the data

```mermaid
flowchart TB
    subgraph PHONE["Device"]
        subgraph SB["Sentinel app-private storage"]
            D[("events.db")]
            S[("settings")]
        end
        OA["Other apps"]
    end
    CB["Cloud backup"]
    DT["New phone<br/>(device transfer)"]
    NET["Network"]
    OA -. "no access<br/>(Android sandbox, no provider)" .-> SB
    SB -. "excluded" .-> CB
    SB -. "excluded" .-> DT
    SB -. "no INTERNET permission" .-> NET
    classDef blocked stroke:#c0392b,stroke-dasharray: 5 5
    class CB,DT,NET blocked
```

---

## 6.8 Limitations and design notes

| Topic | Observation |
|---|---|
| **Clock dependence** | `ts` is the device's wall-clock time. If the clock is changed, timestamps can look out of order even though `id` order is correct. |
| **Not tamper-proof** | The log is not protected against the device owner or a privileged attacker. This is an explicit non-goal. |
| **Trim cost** | The trim statement runs after every insert and is linear in the table size, which is bounded at 5,000 rows. At the rate sensor events occur this is negligible, but it is not free. |
| **No indexes beyond the primary key** | Adequate for "newest 500 by id"; a future filter by sensor or by date would need one. |
| **Schema migration** | Version 1 only. The `onUpgrade` handler is empty. |
| **No export** | A user-initiated CSV or JSON export is on the roadmap. Today the only way to read the log is the Log tab. |
| **Package name in clear text** | The `app` column reveals which app was in the foreground. This stays on the device, but anyone with unlocked access to the app can see it. |

---

## 6.9 Summary

Sentinel's persistent state is small enough to hold in your head: **one table, seven columns, two booleans, a 5,000-row ring buffer**. It is isolated from backups and from other apps, it is refreshed by a single counter, and it contains no content from any sensor. The next chapter shows how this data is presented to the user, and how to act on it.

---

*Previous: [5. Detection Engine](Detection-Engine) · Next: [7. User Interface and Usage Guide](User-Interface-and-Usage-Guide)*
