# 🔭 NetScope

> **The Proxyman for Android.** On-device HTTP inspector for debug builds — no proxy, no SSL pinning bypass, no certificate install. Plug-and-play with OkHttp.

[![Maven Central](https://img.shields.io/maven-central/v/io.github.droidnest/netscope-core?label=Maven%20Central&color=00C8F0)](https://central.sonatype.com/search?q=io.github.droidnest)
[![API](https://img.shields.io/badge/minSdk-23-brightgreen)](https://developer.android.com/about/versions/marshmallow)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF)](https://kotlinlang.org)

---

## Screenshots

| Requests | Overview | Response | Stats | Settings |
|---|---|---|---|---|
| <img src="docs/screenshots/list.png" width="180" alt="Request list with search, filter chips and stats bar"> | <img src="docs/screenshots/detail-overview.png" width="180" alt="Transaction detail, Overview tab"> | <img src="docs/screenshots/detail-response.png" width="180" alt="Response tab with headers and highlighted JSON body"> | <img src="docs/screenshots/stats.png" width="180" alt="Stats tab with latency percentiles and status distribution"> | <img src="docs/screenshots/settings.png" width="180" alt="Settings screen"> |

---

## What's inside

| Module | Role | Include in |
|---|---|---|
| `netscope-core` | OkHttp interceptor, Room DB, domain models | debug |
| `netscope-ui` | Compose UI — list, detail, stats, mock rules, settings screens | debug |
| `netscope-export` | cURL, HAR and summary export, clipboard and share sheet | debug (comes with `netscope-ui`) |
| `netscope-notification` | Persistent status-bar notification with live stats | debug (optional) |
| `netscope-no-op` | Zero-overhead release stub — same API, no-ops | release |

---

## Installation

### 1. Add the dependencies

**`libs.versions.toml`**
```toml
[versions]
netscope = "0.9.0"

[libraries]
netscope-core         = { group = "io.github.droidnest", name = "netscope-core",         version.ref = "netscope" }
netscope-ui           = { group = "io.github.droidnest", name = "netscope-ui",           version.ref = "netscope" }
netscope-notification = { group = "io.github.droidnest", name = "netscope-notification", version.ref = "netscope" }
netscope-no-op        = { group = "io.github.droidnest", name = "netscope-no-op",        version.ref = "netscope" }
```

**`app/build.gradle.kts`**
```kotlin
dependencies {
    // Debug: full inspector
    debugImplementation(libs.netscope.core)
    debugImplementation(libs.netscope.ui)
    debugImplementation(libs.netscope.notification)  // optional

    // Release: same API, does nothing, no Room, Compose or OkHttp pulled in
    releaseImplementation(libs.netscope.no.op)
}
```

### 2. Wire the interceptor

```kotlin
// NetworkModule.kt  (or wherever you build your OkHttpClient)
val client = OkHttpClient.Builder()
    .addInterceptor(
        NetScope.interceptor(context) {
            maxTransactions(500)          // prune oldest once limit is reached
            redactHeaders("Authorization", "X-Api-Key")  // replaced with ██████
            maxBodySize(250_000)          // bytes; bodies are truncated beyond this
            alwaysReadResponseBody(true)  // also capture non-text content types
        }
    )
    // Optional: applies the mock rules. Must come after NetScope.interceptor() so mocked calls are recorded
    .addInterceptor(NetScope.mockInterceptor())
    // Optional: captures DNS / TCP connect / TLS / TTFB per request
    .eventListenerFactory(NetScope.timingListenerFactory())
    .build()
```

### 3. Optional — persistent notification

```kotlin
// Application.onCreate()  (after building OkHttpClient)
NetScopeNotificationManager.init(
    context,
    launchActivity = NetScopeActivity::class.java,
)
```

### 4. Optional — shake-to-open

```kotlin
// Activity.onCreate()
val shakeDetector = NetScopeShakeDetector(this) {
    runOnUiThread { NetScopeActivity.launch(this) }
}
NetScope.registerShakeDetector(shakeDetector)
NetScope.setShakeEnabled(NetScopePreferences(this).shakeToOpen)

override fun onResume() { super.onResume(); shakeDetector.start() }
override fun onPause()  { super.onPause();  shakeDetector.stop()  }
```

### 5. Open the UI manually

```kotlin
NetScopeActivity.launch(context)
```

---

## Features

Defaults: 500 transactions, 250 KB bodies, and `Authorization`, `Cookie` and `Set-Cookie` redacted. Values saved
in the in-app Settings screen override the builder from the next launch.

### Navigation
- ✅ **Bottom navigation bar** — Requests · Mock · Stats · Settings; slides in/out per route
- ✅ **Back to your app** — the back arrow on every main screen closes NetScope

### Analytics (Stats tab)
- ✅ Summary row — total, success %, error count, avg duration
- ✅ p50 / p95 / avg latency with adaptive color coding
- ✅ Status class stacked bar + per-class breakdown table (2xx / 3xx / 4xx / 5xx / Error)
- ✅ HTTP method distribution — proportional bars, count, percentage
- ✅ Response time histogram of completed requests — < 100ms / 100–300ms / 300ms–1s / > 1s buckets
- ✅ Follows the list's search and filters
- ✅ Top 5 slowest requests — tappable, ranked with duration badge
- ✅ Top 5 hosts by request count with mini inline bar

### Capture
- ✅ Every OkHttp request and response — method, URL, headers, body, status code
- ✅ Bodies captured as your app reads them — streaming responses (`text/event-stream`) are never held back
- ✅ One-shot and duplex request bodies left untouched
- ✅ Gzip-encoded responses decoded automatically
- ✅ Network phase timing: DNS · TCP connect · TLS handshake · TTFB
- ✅ Configurable body size limit (truncates, never crashes); stored bodies capped at 800 KB
- ✅ Configurable max transaction count (oldest pruned automatically)

### UI — Transaction list
- ✅ Real-time Flow-driven list — new requests appear instantly
- ✅ Full-text search across URL, method, status code, headers and bodies — runs in SQLite, debounced
- ✅ Filter chips — by HTTP method (GET / POST / PUT / PATCH / DELETE) and status class (2xx / 3xx / 4xx / 5xx / ERR)
- ✅ Sort by time (newest first), duration (slowest first), or size (largest first)
- ✅ Stats bar — total (cyan) · errors (amber) · avg time (green) · size (purple)
- ✅ Scroll position indicator and a back-to-top pill that counts requests that arrived meanwhile
- ✅ Stays smooth under heavy traffic — the list reads no bodies and updates at most four times a second
- ✅ Animated item transitions and filter chip fade-in/out
- ✅ **Export all transactions as HAR** — share sheet integration

### UI — Transaction detail
- ✅ Four tabs: **Overview** · **Request** · **Response** · **Timing**
- ✅ Live — a pending request fills in as soon as its response and timing are saved
- ✅ Overview: request/response card sections + 3 mini stat cards (Duration · Size · Protocol) + Copy as cURL row
- ✅ Timing: Summary card (Started · Completed · Total) + phase bars (DNS=purple, TCP=cyan, TLS=pink, TTFB=amber) + stacked timeline bar + legend
- ✅ Directional slide animation between tabs
- ✅ JSON and XML syntax highlighting, formatted off the main thread and drawn lazily, line by line
- ✅ **Find in request and response** — search headers and body, every match highlighted, jump between them with a counter
- ✅ One-tap copy on any field (URL, headers, body, cURL command)
- ✅ Copy all · Share full summary · **Share as HAR** actions
- ✅ Snackbar confirmation on every copy
- ✅ Large exports are shared as a file, and oversized clipboard text is cut with a note instead of crashing

### Settings (all applied instantly at runtime)
- ✅ **Theme** — Light / Dark / Follow system (light is default), WCAG AA contrast in both
- ✅ **Max transaction count** — 100 / 250 / 500 / 1 000 / 2 000 / 5 000
- ✅ **Body size limit** — 50 KB / 100 KB / 250 KB / 500 KB / 1 MB
- ✅ **Always read response body** — force-read even non-text content types
- ✅ **Header redaction rules** — add / remove headers redacted with ██████
- ✅ **Shake-to-open** — enable / disable the gesture at runtime (three jolts within a second, so a bump doesn't open it)
- ✅ **Notification style** — Off / Minimal (count only) / Detailed (count + errors + last code)
- ✅ **Clear all transactions** — confirmation dialog

### Privacy
- ✅ All data stays on-device in a local Room database
- ✅ Redacted headers never appear in logs, exports, or any network call
- ✅ The no-op release artifact stores nothing and makes zero network calls

---

## Architecture

```
OkHttp Request
    │
    ▼
NetScopeInterceptor          ← captures request, writes PENDING row
    │
    ▼
NetScopeTimingListenerFactory ← optional: DNS/TCP/TLS/TTFB phases
    │
    ▼
TransactionRepositoryImpl    ← Room DAO, Flow<List<NetTransaction>>
    │
    ▼
FilterTransactionsUseCase    ← search + filter + sort
    │
    ▼
TransactionsViewModel        ← one StateFlow<UiState<T>>, onIntent(intent)
    │
    ▼
Compose UI                   ← TransactionListScreen / StatsScreen
```

### Layers

| Layer | Module and package | Holds |
|---|---|---|
| Domain | `netscope-core`: `domain/repository`, `domain/usecase/<area>`, `model` | Repository interfaces, one use case per file, models |
| Data | `netscope-core`: `data/db`, `data/local`, `data/mapper`, `data/repository` | Room, SharedPreferences, repository implementations |
| UI | `netscope-ui`: one package per flow | ViewModels, intents, screen states, Compose screens |

The UI depends on use cases, never on a repository implementation. There is no DI framework: the `NetScope`
object holds the repositories, and each ViewModel's `Factory` builds the use cases from them.

### UI flows

Each flow has one ViewModel that exposes `uiState` and takes `onIntent(intent)`. Screens receive those two and
never see the ViewModel, and navigation and open dialogs are part of the state.

| Flow | Package | Screens | Scope |
|---|---|---|---|
| Transactions | `ui.transactions` | List, Stats | Navigation graph, because Stats shows the figures of the filtered list |
| Detail | `ui.detail` | Transaction detail | Destination |
| Settings | `ui.settings` | Settings | Destination |
| Mock rules | `ui.mockrules` | Rule list | Destination |
| Mock editor | `ui.mockeditor` | Rule editor | Destination |

### Module dependency graph

```
        [netscope-ui] ───────────► [netscope-export]
             │ api                        │
             ▼                            │
      [netscope-core] ◄───────────────────┘
             ▲
             │ api
    [netscope-notification]

    [netscope-no-op]  ← replaces the modules above in release builds
```

---

## Changelog

The latest release is 0.9.0. Every version and its API changes are in [CHANGELOG.md](CHANGELOG.md).

---

## Roadmap

| Version | Planned |
|---|---|
| **v0.10.0** | Network graph, export to Postman collection |
| **v1.0.0** | Ktor plugin, desktop companion app |

---

## Requirements

| | |
|---|---|
| Min SDK | 23 (Android 6.0) |
| Compile SDK | 35+ |
| OkHttp | 4.x or 5.x (`compileOnly` — your version is used) |
| Kotlin | 2.0+ (the modules are compiled for Kotlin 2.0) |
| Jetpack Compose | BOM 2024.12.01 or newer (tested on Compose 1.7 to 1.12) |
| Room | 2.7.0, bundled by `netscope-core` (Gradle resolves to your version if it is newer) |

---

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for the setup, branching and
architecture rules. The `:sample` app makes real requests and wires every optional feature:

```bash
./gradlew :sample:installDebug
```

---

## License

```
Copyright 2024 droidnest (https://github.com/droidnest)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
