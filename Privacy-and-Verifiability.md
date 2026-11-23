# Privacy and Verifiability

**Author:** Ciprian Ștefan Pleșca
**Project:** Sentinel (`privacy-sentinel`) · **Software version described:** 0.1.0 · **Document version:** 1.0 · **Date:** 23 November 2026
**Wiki series:** Page 9 of 10 · *Why the privacy claims hold, how anyone can check them, and where the argument stops*

---

## Abstract

Sentinel's central privacy claim is short: **nothing leaves the device**. This chapter examines that claim as a piece of engineering rather than a slogan. We trace every piece of data from its source to its resting place and show that no path leads to the network. We explain why the absence of the `INTERNET` permission is such a strong and cheap-to-check guarantee, then describe the verification chain available to a user: permission inspection, checksum comparison and a continuous-integration gate that fails the build if the permission ever appears. We then analyse the limits of that chain, because a checksum proves integrity of a download, not honesty of its author, and a missing permission is a strong property but not a complete proof of non-disclosure. We also review the supply chain and the privacy policy. The aim is a claim that a sceptical reader can test in a few minutes.

**Keywords:** privacy by design, data minimization, verifiability, supply chain, checksums, continuous integration, Android permissions.

---

## 9.1 The claim

> *Sentinel collects nothing and sends nothing. Everything stays on your phone.* (Privacy policy)

The claim has four parts, and each is backed by a mechanism rather than a promise.

| Part of the claim | Mechanism that backs it |
|---|---|
| It sends nothing | The manifest has no `INTERNET` permission, so Android denies it network sockets |
| It collects no content | It never opens the camera or microphone and reads no messages, files, contacts or location |
| It stays on the phone | Private storage; excluded from cloud backup and device transfer; no content provider |
| You can verify this | One `aapt` command; a CI gate; open source code |

---

## 9.2 Data-flow analysis

### Figure 9.1: Every data path in the application

```mermaid
flowchart LR
    subgraph IN["Inputs (all from the OS, all metadata)"]
        I1["Camera busy or idle"]
        I2["Recording active or not"]
        I3["Screen interactive?"]
        I4["Audio mode (call?)"]
        I5["Foreground package<br/>(optional)"]
        I6["Installed apps and<br/>permission grants"]
    end
    subgraph PROC["Processing (in memory, in process)"]
        P1["MonitorService<br/>decision"]
        P2["PermissionAuditor"]
    end
    subgraph STORE["Resting places (app-private)"]
        S1[("events.db")]
        S2[("settings")]
    end
    subgraph OUT["Outputs"]
        O1["Log tab"]
        O2["Local notifications"]
        O3["Deep links to system settings"]
    end
    NET(["Network"])
    I1 --> P1
    I2 --> P1
    I3 --> P1
    I4 --> P1
    I5 --> P1
    I6 --> P2
    P1 --> S1
    P1 --> O2
    S1 --> O1
    P2 --> O1
    P2 --> O3
    S2 --> P1
    P1 -. "NO PATH" .-> NET
    S1 -. "NO PATH" .-> NET
    linkStyle 12,13 stroke:#c0392b,stroke-width:3px,stroke-dasharray: 5 5
```

Reading the diagram: every input is *metadata about the device state* (a boolean, a package name, a permission flag). None of it is content. Every output is *local* (a screen, a notification or a system settings screen). The two red edges are the ones that do not exist.

### Data inventory

| Datum | Origin | Stored? | Leaves device? | Notes |
|---|---|---|---|---|
| Camera or microphone start and stop | OS callbacks | Yes | No | Timestamped |
| Screen state at that moment | `PowerManager` | Yes (boolean) | No | |
| Suspicious flag | Computed | Yes (boolean) | No | |
| Probable app (package name) | `UsageStatsManager` | Yes (optional) | No | Only with Usage access |
| Installed-app permission list | `PackageManager` | **No** (recomputed on view) | No | Shown, never stored |
| Audio, video, images | Never read | Never | No | |
| Messages, files, contacts, location | Never read | Never | No | |

### Figure 9.2: Permissions grouped by the data they could touch

```mermaid
pie showData title "Declared permissions by the kind of data they could expose"
    "None (service, boot, notifications)" : 4
    "App-usage history (optional)" : 1
    "Installed-app list" : 1
```

---

## 9.3 Why "no INTERNET permission" is a strong guarantee

On Android, an app that does not declare `INTERNET` is denied network sockets by the operating system. The check happens in the platform, not in the app, so no clever code inside the app can switch it back on without the manifest changing.

Three properties make this guarantee unusually good for a privacy claim:

1. **It is binary.** The permission is either in the manifest or not.
2. **It is public.** Any user can read it from an installed or downloaded APK.
3. **It is conspicuous when it changes.** Adding a server component later would require changing the manifest in a way that anyone reviewing it can see.

### Figure 9.3: The claim as a chain of dependencies

```mermaid
flowchart TD
    C0["CLAIM: nothing leaves the device"]
    C1["The APK has no INTERNET permission"]
    C2["The APK was built from this source"]
    C3["The source never copies data<br/>to another app's component"]
    C4["The platform enforces the<br/>permission"]
    V1["Verify with aapt dump permissions"]
    V2["Verify checksum and read the code"]
    V3["Read the code: no exported<br/>components, no provider, no intents out"]
    V4["Trust Android (outside Sentinel)"]
    C0 --> C1 --> V1
    C0 --> C2 --> V2
    C0 --> C3 --> V3
    C0 --> C4 --> V4
    classDef verifiable fill:#e3f4e1,stroke:#2e8b57,color:#000
    classDef trust fill:#fff4d6,stroke:#b8860b,color:#000
    class V1,V2,V3 verifiable
    class V4 trust
```

### 9.3.1 Where the argument stops

A careful reader should note what the permission argument does **not** prove.

- It blocks *the app's own* network sockets. It is not, by itself, a proof about every other channel. In principle an app could hand data to another app through system mechanisms. In Sentinel's case the code contains no such feature and exports no components, which is why the argument needs the code review in V3 as well as the permission check.
- It says nothing about the **build** that a user downloads. If someone distributes a modified APK, the permission list of *that* APK is what matters, which is exactly why the verification steps below are applied to the file the user actually has.
- It relies on the platform. A compromised OS (adversary A3) is outside the argument.

These limits do not weaken the claim in ordinary use. They tell you **which checks to run**.

---

## 9.4 The verification chain

### 9.4.1 What a user can do

| Step | Command | What it proves |
|---|---|---|
| 1. Compare the checksum | `sha256sum -c SHA256SUMS.txt` (Linux, macOS) or `Get-FileHash app-debug.apk -Algorithm SHA256` (Windows) | The file matches the checksum published with the release |
| 2. Inspect permissions | `aapt dump permissions app-debug.apk` | The APK does **not** list `android.permission.INTERNET` |
| 3. Read the manifest | Open `app/src/main/AndroidManifest.xml` | Only the launcher activity is exported; no provider |
| 4. Build it yourself | `gradle :app:assembleDebug` | You get an APK whose contents you produced |

### Figure 9.4: Verifying a download

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant GH as GitHub Release
    participant PC as User's computer
    participant PH as Phone
    U->>GH: Download app-debug.apk and SHA256SUMS.txt
    GH-->>PC: Both files
    PC->>PC: sha256sum -c SHA256SUMS.txt
    alt checksum mismatch
        PC-->>U: FAILED, do not install
    else checksum matches
        PC->>PC: aapt dump permissions app-debug.apk
        alt INTERNET listed
            PC-->>U: Do not install, report it
        else INTERNET not listed
            PC-->>U: Permission list as expected
            U->>PH: Install the APK
        end
    end
```

### 9.4.2 What the project enforces for you

The build workflow runs on every push to `main`, on every tag starting with `v`, and on every pull request. After assembling the debug APK it dumps the APK's permissions and **fails the build** if `android.permission.INTERNET` appears. A pull request that adds the permission is also rejected by project policy.

### Figure 9.5: The CI pipeline

```mermaid
flowchart TD
    T1(["push to main"]) --> B
    T2(["pull request"]) --> B
    T3(["tag v*"]) --> B
    B["Job: build<br/>JDK 17, Gradle 8.9<br/>assembleDebug"] --> G{"aapt dump permissions<br/>contains INTERNET?"}
    G -- "Yes" --> F(["BUILD FAILS<br/>error annotation"])
    G -- "No" --> U["Upload artifact<br/>sentinel-debug-apk"]
    U --> Q{"Is it a v* tag?"}
    Q -- "No" --> E(["End"])
    Q -- "Yes" --> R["Job: release<br/>sha256sum *.apk > SHA256SUMS.txt"]
    R --> P["Publish GitHub Release:<br/>APK + SHA256SUMS.txt"]
    classDef bad fill:#fde2e2,stroke:#c0392b,color:#000
    classDef gate fill:#fff4d6,stroke:#b8860b,color:#000
    class F bad
    class G gate
```

### 9.4.3 Limits of the chain

| Limit | Explanation |
|---|---|
| **A checksum proves integrity, not authorship** | `SHA256SUMS.txt` is published next to the APK. If both were replaced, the check would still pass. A cryptographic signature from a known key, or a checksum obtained over a separate trusted channel, would add authorship |
| **The release asset is a debug build** | In 0.1.0 the CI release job attaches the debug APK it built. A properly signed release APK is a manual step in the README. Anyone needing long-term update continuity should know this |
| **The CI check runs on the debug APK** | The release build type changes shrinking settings but not permissions; a check on the release APK would cover that path explicitly |
| **Reproducibility is a goal, not a claim** | The build disables dependency metadata in the APK to help reproducible builds, and reproducible builds are on the roadmap. No reproducibility is claimed today |

These are not criticisms of the design. They are a map of what to improve if Sentinel's distribution grows, and they are consistent with the project's habit of stating limits.

---

## 9.5 Supply chain

### Figure 9.6: What the build trusts

```mermaid
flowchart LR
    subgraph SRC["Source (this repository)"]
        K["Kotlin code, 9 files"]
        M["Manifest and resources"]
    end
    subgraph DEP["Dependencies (all Apache License 2.0)"]
        D1["Kotlin stdlib and plugin"]
        D2["AndroidX Core, Activity, Lifecycle"]
        D3["Jetpack Compose (UI, Foundation, Runtime, Material 3)"]
        D4["Android Gradle Plugin"]
    end
    subgraph REPOS["Repositories allowed by settings.gradle.kts"]
        R1["google()"]
        R2["mavenCentral()"]
    end
    subgraph WATCH["Automated watchers"]
        W1["Dependabot: Gradle, weekly"]
        W2["Dependabot: GitHub Actions, weekly"]
        W3["CodeQL: push, pull request, Mondays 04:17 UTC"]
    end
    DEP --> R1
    DEP --> R2
    W1 -. "watches" .-> DEP
    W2 -. "watches" .-> CI["GitHub Actions workflows"]
    W3 -. "scans" .-> SRC
    SRC --> APK["APK"]
    DEP --> APK
    CI --> APK
```

| Control | Detail |
|---|---|
| Dependency scope | AndroidX, Jetpack Compose and Kotlin components only |
| Repository restriction | `FAIL_ON_PROJECT_REPOS`: only `google()` and `mavenCentral()` are allowed |
| Dependabot | Gradle and GitHub Actions, weekly (the Compose BOM is deliberately excluded from automatic updates) |
| CodeQL | Java/Kotlin analysis on push to `main`, on pull requests to `main`, and on a weekly schedule |
| Notices | `THIRD_PARTY_NOTICES.md` lists each component and its license |
| Workflow permissions | Workflow default is `contents: read`; only the release job is granted `contents: write` |

---

## 9.6 Privacy by design: principles and evidence

### Figure 9.7: Principles mapped to evidence

```mermaid
mindmap
  root((Privacy by design))
    Minimize
      Metadata only
      No sensor content
      5000 event cap
    Localize
      Private storage
      No backup
      No device transfer
    Be transparent
      Open source MIT
      Public APIs only
      Limits shown in the UI
    Be verifiable
      aapt permission check
      CI gate
      SHA256 checksums
    Restrict
      One exported component
      Optional usage access
      No SDKs, no ads, no analytics
```

| Principle | Evidence in the project |
|---|---|
| Collect the minimum | The log holds seven small fields; nothing is read from the sensors |
| Keep it local | App-private storage; backup and transfer excluded |
| Make it checkable | Permission inspection, CI gate, checksums, open code |
| Make permissions earn their place | Each permission is justified in the privacy policy; the riskiest is optional |
| Give the user control | **Clear log** at any time; uninstalling removes everything; monitoring is off by default |
| Be honest about limits | The Settings screen, README, whitepaper and threat model all say what Sentinel cannot do |

---

## 9.7 The privacy policy in brief

| Topic | Statement |
|---|---|
| Data handled | A local event log: when the sensor started or stopped, screen state, suspicious flag and optionally a package name |
| Storage | App-private SQLite database and a small settings file; excluded from backups and transfers; at most 5,000 events |
| Leaves the device | Nothing; no analytics, ads, crash reporting or third-party services |
| Never does | Record audio, video or images; read messages, files, contacts or location; open the sensors itself |
| Children | Not directed at children; collects no personal data from anyone |
| Changes | Published in the repository and noted in the changelog |

---

## 9.8 Summary

Sentinel's privacy claim is strong because it is **cheap to test**: one command shows that the APK cannot use the network, one more compares the checksum, and the code is short enough to read. The claim is not magic. It depends on the APK you hold being built from the source you read, and on a platform you do not control. The practical advice that follows from this chapter is simple: verify the file you actually installed, prefer a build you made yourself if the stakes are high, and treat any future change to the manifest as the single most important line in a code review.

---

*Previous: [8. Threat Model and Security Analysis](Threat-Model-and-Security-Analysis) · Next: [10. Evaluation, Limitations and Roadmap](Evaluation-Limitations-and-Roadmap)*
