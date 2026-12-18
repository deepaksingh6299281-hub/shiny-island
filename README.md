# Island — Dynamic Island for Android (`com.island.app`)

A production-quality Android implementation of Apple's Dynamic Island built with **Kotlin**, **Jetpack Compose (Material 3)**, **WindowManager `TYPE_APPLICATION_OVERLAY`**, **Foreground Service**, **MVVM + StateFlow**, **Coroutines**, and **Preferences DataStore**.

---

## Core Behaviour

- **Hidden by default** — Only appears when an active event exists (Incoming/Active Call, Alarm, Timer, Music, or pinned live Cricket match).
- **Strict priority arbitration** (`IslandStateCoordinator`):
  `Incoming Call > Timer Ringing > Alarm Ringing > Active Call > Music > Timer Running > Upcoming Alarm > Live Cricket > Idle`
  Higher priority preempts temporarily and automatically restores the previous event (or hides) once ended.
- **Zero touch interference** — Overlay window is sized strictly to the island (plus glow/overshoot margin), collapses to `0×0` / `View.GONE` when idle, and uses `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL | FLAG_LAYOUT_IN_SCREEN | FLAG_LAYOUT_NO_LIMITS | FLAG_WATCH_OUTSIDE_TOUCH`.
- **Auto camera-cutout alignment** — Reads `DisplayCutout` across Android 10–15 (`LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES`), with X/Y manual offset sliders and a one-tap **Reset to Camera Cutout** button.
- **Immersive / fullscreen suppression** — Automatically hides non-critical pills (Music, Cricket) during fullscreen videos and landscape games.
- **Elastic 60/120 fps motion** — Spring morphing (`dampingRatio ~0.60–0.85`), GPU-only `graphicsLayer` pop-in/out from the camera cutout, delayed content crossfade, and a zero-overhead `Shine Border` whose `SweepGradient` animation stops completely when hidden.

---

## Project Structure

```
Island/
├── app/src/main/java/com/island/app/
│   ├── IslandApp.kt                          # Application, channels, AppContainer DI
│   ├── core/
│   │   ├── data/SettingsRepository.kt        # Preferences DataStore
│   │   ├── model/                            # IslandEvent, IslandSettings, IslandState, PermissionStatus
│   │   ├── state/IslandStateCoordinator.kt   # Pure Kotlin priority state machine
│   │   └── util/                             # CutoutHelper, FullscreenDetector, ColorExtractor, PermissionHelper
│   ├── features/
│   │   ├── music/                            # MusicMonitor + IslandNotificationListener
│   │   ├── calls/                            # CallMonitor (API 31+ TelephonyCallback / legacy) + ContactLookupHelper
│   │   ├── timer/                            # BuiltInTimerManager + ExternalTimerParser
│   │   ├── alarm/                            # AlarmMonitor (getNextAlarmClock + ringing notification actions)
│   │   └── cricket/                          # CricketApiProvider (CricAPI + Demo simulator) + CricketMonitor
│   ├── overlay/
│   │   ├── OverlayLifecycleOwner.kt          # Lifecycle + SavedState + ViewModelStore for Service ComposeView
│   │   ├── IslandOverlayService.kt           # ForegroundService (specialUse) hosting the overlay
│   │   ├── IslandBootReceiver.kt             # BOOT_COMPLETED + MY_PACKAGE_REPLACED + WorkManager watchdog
│   │   └── ui/                               # IslandContainer, ShineBorderModifier, 5 feature views
│   └── ui/
│       ├── MainActivity.kt & MainViewModel.kt
│       ├── onboarding/OnboardingScreen.kt    # Step-by-step permissions + OEM autostart guidance
│       ├── customize/CustomizationScreen.kt  # Live interactive preview + full customization
│       └── dashboard/                        # HomeShellScreen, TimerControlScreen, CricketPickerScreen
└── app/src/test/java/com/island/app/         # Unit tests for coordinator, parser, cricket, formatters
```

---

## Setup & API Key Configuration

1. **Open in Android Studio** (Ladybug 2024.2+ recommended with JDK 17 and Android SDK 35).
2. **Copy `local.properties.example` to `local.properties`** (Android Studio automatically adds `sdk.dir`):
   ```properties
   sdk.dir=/path/to/Android/sdk
   CRICKET_API_KEY=YOUR_CRICKET_API_KEY
   CRICKET_API_BASE_URL=https://api.cricapi.com/v1/
   ```
3. **Cricket API Key**:
   - Sign up for a free/paid API key at [CricAPI](https://www.cricapi.com/) and paste it into `local.properties` as `CRICKET_API_KEY`.
   - If left empty or set to `YOUR_CRICKET_API_KEY`, the app seamlessly uses `MockCricketApiProvider` (realistic simulated live match with `4`, `6`, and `W` celebrations) so you can test the entire cricket feature immediately.
   - To add another provider (RapidAPI, custom proxy), implement `CricketApiProvider` and register it in `CricketApiFactory`.
4. **Build & Run** (CLI requires JDK 17 + Android SDK + Gradle wrapper generated once via Android Studio or `gradle wrapper`):
   ```bash
   ./gradlew assembleDebug
   ./gradlew testDebugUnitTest
   ```

---

## Permissions Explained

| Permission | Required | Purpose |
|---|---|---|
| `SYSTEM_ALERT_WINDOW` | Yes | Draws the Dynamic Island overlay over apps |
| Notification Listener | Yes | Reads active `MediaSession`, Clock timers, and ringing alarms |
| `READ_PHONE_STATE` | Yes | Detects incoming/active/ended calls |
| `ANSWER_PHONE_CALLS` | Yes | Accept / Reject calls via `TelecomManager` |
| `POST_NOTIFICATIONS` (13+) | Yes | Foreground service notification |
| `READ_CONTACTS` | Optional | Caller name and photo lookup |
| `READ_CALL_LOG` | Optional | Unmasked incoming phone number on Android 10+ |
| Ignore Battery Optimization | Optional | Prevents Doze/OEM task killers from stopping the service |

---

## Known Limitations & OEM Notes (Android 10–15)

- **Android 12–15 `TYPE_APPLICATION_OVERLAY` & touches**: Android enforces untrusted-touch opacity limits if an overlay covers too much of the screen; Island keeps its window strictly bounded to the pill (`0×0` when hidden) so apps below remain 100% responsive.
- **Lock screen**: `TYPE_APPLICATION_OVERLAY` cannot draw above secure lock-screen PIN/biometric UI on some Android 13–15 builds; critical alerts (incoming calls, ringing alarms/timers) appear when the OS permits.
- **Caller number**: Without `READ_CALL_LOG`, Android 10+ passes `null` for `EXTRA_INCOMING_NUMBER`; the app falls back gracefully to `"Incoming Call"`.
- **Android 14/15 `TelecomManager.endCall()`**: Deprecated for third-party dialers; works on most OEMs with `ANSWER_PHONE_CALLS` but carrier/OEM restrictions may apply.
- **OEM background killing**:
  - **Xiaomi / HyperOS / MIUI**: Enable *Autostart*, *Display pop-up windows while running in background*, and set Battery to *No restrictions*.
  - **OPPO / Realme / ColorOS**: Enable *Auto-launch* and *Allow background activity*.
  - **Vivo / FuntouchOS**: Enable *Autostart* and *High background power consumption*.
  - **OnePlus / OxygenOS**: Allow *Auto-launch* and *Background activity*.
  - **Samsung / One UI**: Add Island to *Never sleeping apps* under Device Care.
- **Fullscreen detection**: Uses `WindowInsets.Type.statusBars()` visibility via `WindowManager.currentWindowMetrics` on Android 11+. Some custom video players on Android 10 may require manual toggling of *Hide in fullscreen*.
- **Gradle Wrapper**: `gradle-wrapper.properties` is included; Android Studio will fetch/sync Gradle automatically when opening the project.
