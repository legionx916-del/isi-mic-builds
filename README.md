## 0.28.2 (versionCode 31) — release reliability foundation

| File | Size | SHA-256 |
|---|---|---|
| `0.28.2/isimic-0.28.2.apk.zip` | 16,123,184 bytes | `529a3d7816ca5a1335175655a3dcda32b0f71053f6fb417913dc997f0e5c9dfd` |
| `0.28.2/isimic-0.28.2-debug.apk` | 16,598,501 bytes | `6de9092adf5f8e6f5a77f817cda82471308bb79117296dc20ef29d7f0cffb105` |

Startup failures are now caught before publication and device crashes are diagnosable without
Android Studio.

- **Startup smoke test** (Robolectric): builds the real `IsiMicApp`, `AppContainer`, every store,
  `AppState`, and both `MainActivity` and `HomeActivity` to RESUMED with rendered content.
  Proven against the real bug: reintroducing the 0.28.0 line fails 3 tests.
- **Local crash capture**: version, build, Android, device, exception, thread, initialization stage
  and scrubbed stack trace, bounded to 10 records in `filesDir/diagnostics/crashes.json`, written
  through the existing atomic `JsonFile`. Credential-shaped text is redacted before writing.
- **Setup → Diagnostics**: view, share, copy and clear; sharing uses the existing FileProvider and
  happens only when the user taps.
- **Release gate**: `scripts/release-gate.sh` runs tests, verifies package identity and signer,
  installs, launches, and fails if the process dies or logs a fatal exception. Without a device it
  exits 4 and prints RELEASE NOT VERIFIED. CI (`.github/workflows/release-gate.yml`) adds an
  emulator launch job and runs the on-device startup tests.

123 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`, signer
`cb3cb1cd…71b905` (unchanged). Installs over 0.28.1 and keeps layouts, connections and settings.

**Device launch not verified from the build environment**: no phone or emulator was attached. The
local gate run stopped at the device step by design. See
`docs/RELEASE_RELIABILITY_0.28.2.md` in the source repository.

## 0.28.1 (versionCode 30) — launch crash fixed

| File | Size | SHA-256 |
|---|---|---|
| `0.28.1/isimic-0.28.1.apk.zip` | 16,110,606 bytes | `8fc0ca840e77439b72300092e13a09eb30f699c9e9644b01de42f9deb4f5255b` |
| `0.28.1/isimic-0.28.1-debug.apk` | 16,585,393 bytes | `406642fbdd5f03d750754ac265887fe1e5e5d4869d5606c4c8c89f9aa4b7ba4e` |

The 0.28.0 build closed as soon as it opened. `ui/AppState.kt` restored saved AI connections
from an `init` block that runs before the `savedConnections` property delegate is constructed,
so constructing `AppState` threw a `NullPointerException` on every launch. The restore now runs
from the later init block, after every piece of connection state exists; nothing else changed.

101 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (unchanged). Saved connections, grid, layout and preferences are kept.

# ISI MIC builds

APK packages for ISI MIC (`com.isimic.app`). Source, tests and the Omnexora Synapse
orchestration layer live in [legionx916-del/isi-mic](https://github.com/legionx916-del/isi-mic).

## 0.28.0 (versionCode 29) — persistent AI connection completion

| File | Size | SHA-256 |
|---|---|---|
| `0.28.0/isimic-0.28.0.apk.zip` | 16,110,562 bytes | `30d7c2f8ec4360c063246dc77d4d4703ff318a95cb8226b72cf6799fde7fa488` |
| `0.28.0/isimic-0.28.0-debug.apk` | 16,585,381 bytes | see repo |

101 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (unchanged). Builds on 0.27.0 without removing anything.

### One manager, extended in place

`bridge/PersistentConnections.kt` remains the only connection registry. No second manager was
added. It now carries the nine lifecycle states (`DISCOVERED`, `ONBOARDING`,
`AUTHORIZATION_REQUIRED`, `CONNECTED`, `RESTORING`, `AVAILABLE`, `TEMPORARILY_UNAVAILABLE`,
`REAUTHORIZATION_REQUIRED`, `DISCONNECTED`), the integration kind (`bridge voice session`,
`screen handoff`, `text only`, `no audio integration`), a per-connection `userDisconnected`
flag, and `lastVerifiedAt`.

`refreshConnections()` runs from `AppState.init` on every launch: it persists `RESTORING` for
authorized apps, then evaluates each one on its own — installed, authorized, microphone
permission, bridge reachable — and saves the result. If the process dies mid-restore the next
launch sees `RESTORING` and restores again instead of assuming success.

`connectOnce` records `DISCOVERED → ONBOARDING → CONNECTED`. `Reconnect` (now labelled
Reauthorize / Reconnect / Recheck by state) calls `restoreOne`, which changes exactly one entry.
`Disconnect` keeps the authorization and sets `DISCONNECTED`; `Remove` deletes one entry only.
Old saved state names (`RECONNECTING`, `UNAVAILABLE`, `AUTHORIZATION_EXPIRED`,
`PERMISSION_REQUIRED`) still load through `ConnectionState.fromStored`.

### Voice stays a per-conference fact

`ConnectionRules.mayClaimLiveVoice(kind, verifiedThisSession, framesThisSession)` is the only
path to a voice claim: the integration must carry voice, be verified in this conference, and have
frames behind it. `participationLabel` names everything else honestly — `text only`,
`screen handoff only`, `voice not verified this session`. No saved connection is ever shown as
listening.

### Grid

Page one is now the drawn two rows of four; overflow flows to page two in order, and the dock,
folders and widgets are preserved (`LauncherLayout.packedTwoRows`, applied once on load).

### What could not be verified

No phone, emulator or KVM here, and no provider key or bridge agent, so the A–G persistence
scenarios (reopen, second conference, reboot, app disabled, permission revoked, one participant
disconnected, remaining participants restored) were **not executed on a device**, and no real
two-way audio was observed. Only the rule-level unit tests above ran.

## 0.27.0 (versionCode 27) — the five AIs sit in the top voice row

| File | Size | SHA-256 |
|---|---|---|
| `0.27.0/isimic-0.27.0.apk.zip` | 16,104,597 bytes | `f1bb7fc8e5afb3897d9b33d6c894ace3217579a44891974c5dfdaf497bb20c0c` |
| `0.27.0/isimic-0.27.0-debug.apk` | 16,838,587 bytes | see repo |

89 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (unchanged).

### Matches the blueprint's top bar

The row flanking **Speak** is now the leadership AIs themselves — **ChatGPT, Claude, Gemini, Grok,
Copilot** — instead of whatever app happened to be in the room. Two sit left of Speak and three
right, each with its real app icon (or its monogram when the app is not installed), the gold
top-division ring, and a green dot when it is installed. Tapping one opens that AI directly.

Because those five are now at the top, the duplicate "TOP AI DIVISION · LEADERSHIP" row that used
to sit above the bottom strip is gone from the home screen; the division itself is unchanged and
still listed in Directory. The bottom production strip (Emergent, GitHub, Base44, Freebuff,
AI Studio) is untouched.

The search pill's G is green and its right-hand camera icon is now a lens, as drawn.

## 0.26.0 (versionCode 26) — connect once, restored automatically

| File | Size | SHA-256 |
|---|---|---|
| `0.26.0/isimic-0.26.0.apk.zip` | 16,097,942 bytes | `e0e3b85ebe4d93d4d532056a5ee81cd7a603eee60a42bf8b81b70c8bcdd813bc` |
| `0.26.0/isimic-0.26.0-debug.apk` | 16,573,297 bytes | see repo |

89 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (unchanged).

### Persistent AI connections

New `bridge/PersistentConnections.kt` keeps `ai_connections.json` in the app's private files:
package, label, integration type, whether its voice can be carried, authorization flag, last
successful connection and current state. It stores **no password, cookie or token from another
app** — only what ISI is allowed to know.

- **Connect once** on any detected app saves the authorization. Joining an app in the room saves it
  too, so ordinary use never asks again.
- **On every launch** `refreshConnections()` recomputes each saved app: still installed?
  authorization still granted? microphone permission still held? bridge transport configured?
  The result is `connected`, `reconnecting`, `temporarily unavailable`, `authorization expired` or
  `permission required`.
- **A revoked microphone permission no longer resets your AI list**: it shows
  `permission required` for the affected entries and leaves the others alone.
- **Controls**: Reconnect, Disconnect (keeps the save), Remove (forgets it). Disconnecting one app
  never touches another.
- **A saved connection is not a live session.** The card says so, and the room still requires
  frames in both directions before it reports `TWO_WAY_VOICE_VERIFIED`, so an interrupted stream
  is never presented as still running.

### What is still true

Android can revoke permissions or sign a user out of another app at any time; when that happens
the entry moves to `authorization expired` and only that app needs attention. No API key is
required for any of this.

## 0.25.0 (versionCode 25) — no API key required for app-based live talk

| File | Size | SHA-256 |
|---|---|---|
| `0.25.0/isimic-0.25.0.apk.zip` | 16,085,123 bytes | `56a2caf34ced0ccb53113bbd673af5dffc8b5592906e6cf0b473832f681b39b6` |
| `0.25.0/isimic-0.25.0-debug.apk` | 16,561,009 bytes | see repo |

83 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (unchanged).

### API keys are optional again

0.24.0 made the microphone open the audio room only when a credentialed API seat existed. That is
reversed. `MicRouter` now opens Live Talk when **any** of these is true:

1. a bridge address is set (installed AI app, signed in as you — **no key**),
2. installed AI apps were detected on the phone — Live Talk opens for them and says how to carry
   their audio without a credential,
3. an optional direct-API seat has a key.

Text dictation is now the last resort, only on a phone with no AI app, no bridge and no key, and
its message points at those key-free options instead of asking for a key. The text room's refusal
message was reworded the same way, and the Directory copy now calls API seats optional.

### The distinction that is not papered over

Dropping keys does not give ISI another app's microphone or speaker. An installed app participates
through the bridge agent (the address it prints), and its card stays `LIMITED_COMPATIBILITY` until
frames have crossed both ways. If you tap the microphone with apps installed but no bridge running,
Live Talk opens and tells you to start the agent — it does not pretend the app joined.

### Checks

Unit tests cover all four routing cases (bridge, installed apps, optional key, nothing at all).
No device or bridge was available here, so no real two-way audio was observed in this workspace.

## 0.24.0 (versionCode 24) — the microphone opens the audio room

| File | Size | SHA-256 |
|---|---|---|
| `0.24.0/isimic-0.24.0.apk.zip` | 16,084,827 bytes | `a502bc3b8e35e98e3ebc977ce3b077cfa80f2186b08aacce3b2a9d5a78d8ac87` |
| `0.24.0/isimic-0.24.0-debug.apk` | 16,561,061 bytes | see repo |

82 unit tests, 0 failures; `:app:assembleDebug` succeeded; package `com.isimic.app`,
signer `cb3cb1cd…71b905` (same key as every earlier build).

### The route is now audio first

Before: microphone → speech recognition → text prompt → text answer → TTS.

Now, whenever at least one realtime voice seat has a stored credential:

```
microphone → AudioRecord PCM → RealtimeMeeting per-seat adapter
           → remote AI audio → AudioBus mix-minus fan-out → AudioTrack
```

`RealtimeMeeting.join()` is what the microphone button calls. It captures with `AudioRecord`,
opens each vendor's realtime voice socket, plays their audio through its own `AudioTrack`, and
fans every voice into every other seat's input on one 20 ms room clock. The meeting screen replaces
the composer, so nothing is dictated and no other app opens.

Speech recognition survives only as the fallback, and it now says so in the notice:
"Text dictation: no realtime voice seat has a credential…". It is never labelled live voice.

### Still true, and still not faked

- A seat is `TWO_WAY_VOICE_VERIFIED` only when frames have crossed in both directions; an open
  socket shows `SESSION_ESTABLISHED`.
- Installed apps that expose no voice interface stay `LIMITED_COMPATIBILITY`; Android gives no way
  to inject audio into another app's call.
- No device or key here, so the acceptance test (real inbound AI audio) has not been run. The
  routing, capture, mixing and playback code is the existing, unchanged engine; what changed is
  which path the button takes and how it is described.

## 0.23.0 (versionCode 23) — verified voice status, no text posing as voice

| File | Size | SHA-256 |
|---|---|---|
| `0.23.0/isimic-0.23.0.apk.zip` | 16,084,492 bytes | `6ff3fbf2f43c58bd8f95966ffee48d80853a75126332615d051d5a620821c1c0` |
| `0.23.0/isimic-0.23.0-debug.apk` | 16,559,761 bytes | see repo |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 79 unit tests passing, 0 failures.
Same package `com.isimic.app` and the same signing key as every earlier build.

### What changed

- **Only proven two-way audio is called live voice.** Every participant now carries one of
  `INSTALLED`, `LAUNCHED`, `SESSION_ESTABLISHED`, `AUDIO_RECEIVING`, `AUDIO_TRANSMITTING`,
  `TWO_WAY_VOICE_VERIFIED`, `LIMITED_COMPATIBILITY`, `BLOCKED`. The status is computed from the
  room bus's own frame counters — frames the seat received from the room and frames of its voice
  the bus distributed back — never from a socket being open or from a text reply arriving.
- **The room shows the evidence.** Each participant card prints what was proven ("live voice",
  "one-way audio only", "session open, no audio yet") and its frame counts, and the summary counts
  "two-way voice seats" separately from "sessions open".
- **The microphone's foreground-service label no longer says "live voice"** while the room is a
  text exchange; it says "microphone".
- The speech-to-speech meeting itself is unchanged: one room clock, one mix-minus stream per seat,
  native realtime sockets where the vendor offers them.

### What it does not claim

An installed app with no voice interface cannot become a two-way participant, and the build does
not pretend otherwise. Verification needs a real session: at least one stored provider key and a
joined meeting. No device, no key, no frames means no `TWO_WAY_VOICE_VERIFIED` — by design.

## 0.22.0 (versionCode 22) — no app switching, continuous voice

| File | Size | SHA-256 |
|---|---|---|
| `0.22.0/isimic-0.22.0.apk.zip` | 16,079,425 bytes | `3f72cdc072b217144d16cd10316c3419bc982263e4058ac54c85a57150eafb7c` |
| `0.22.0/isimic-0.22.0-debug.apk` | 16,554,537 bytes | `291386fbd4f947a16875befd8866b39b5bcd6c5400136dc3ca124b1c4d91534a` |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 71 unit tests passing, 0 failures.
Same package `com.isimic.app` and the same signing key as 0.15.0–0.20.0.

### What changed

- **The room never opens another app.** Participants are API seats only. The screen bridge is no
  longer wired into the conference at all, so a turn cannot launch another AI app, type into it, or
  leave you backspacing out of it. Auto-join is off, so opening a chat app does not add it either.
- **Screen handoff is off by default.** The Live Voice Quick Connect card has an explicit
  "Screen handoff (opens the app)" switch, off. While it is off, tapping LIVE VOICE opens nothing
  and says so. Nothing in the room ever flips it.
- **Speak is one continuous loop.** Tap the microphone once: ISI listens, runs the panel, speaks the
  answer, then reopens the microphone by itself. There is no pause and no second tap between turns.
  Tap the microphone again to stop. Hands-free listening can be turned off under Options.
- The earlier 180-second wait for a hand-bridged app is gone; the room uses the normal timeout.
- Everything else is preserved: layout, widgets, badges, launcher role, two divisions, Omnexora.

### What it needs

The AI seats answer over their own API connections, so at least one key must be stored in Setup
(OpenAI, Anthropic, Gemini, xAI, or a local OpenAI-compatible server). Without a key the room says
so instead of opening an app.

**Android cannot give one app another app's chat window in the background.** There is no supported
API for reading or typing into a third-party AI app while ISI stays in front. That is why the room
uses API seats for hands-free voice.

### Install

1. Download `0.22.0/isimic-0.22.0.apk.zip` and unzip it, or download the APK directly.
2. Tap the APK, allow install from this source if Android asks, then Install.
3. Add at least one provider key in Setup, then open Live and tap the microphone once.

## 0.20.0 (versionCode 21) — Android launcher upgrade

| File | Size | SHA-256 |
|---|---|---|
| `0.20.0/isimic-0.20.0.apk.zip` | 16,077,683 bytes | `518532d371d9c73c62ca19457c3ecda0c3143b11acf14687e285cd6f5d0a69a0` |
| `0.20.0/isimic-0.20.0-debug.apk` | 16,552,405 bytes | `cbf993d47fcc3188f930a21b4358fe24d20cd63e9d4c81b77e4e20e8789aa2e6` |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 71 unit tests passing, 0 failures.
Same package `com.isimic.app`, minSdk 26, targetSdk 34 and the same signing key as 0.15.0–0.19.0.

### What is in 0.20.0 — launcher upgrade on the existing app

- **Every Android profile:** the launcher now discovers launchable activities through
  `LauncherApps` from the personal profile and every work/secondary profile Android exposes, and
  launches on the profile that owns the icon. The drawer shows profile chips only when the phone
  actually has more than one.
- **Deep shortcuts:** long-pressing an app (home or drawer) lists the shortcuts that app publishes
  through `ShortcutManager`, with its real icon, and launches them through `LauncherApps`.
- **Contact search:** the launcher search now finds contacts by name or number (only with the
  contacts permission granted) and offers Call and Text.
- **Live discovery:** installs, removals, updates and profile changes refresh the grid immediately
  through `LauncherApps.Callback`, instead of waiting for a restart.
- Unchanged and preserved: the saved layout (pages, folders, dock, widget ids, grid, wallpaper),
  notification badges, the ISI Live Voice header, the two AI divisions, Omnexora, and the Home role
  request from 0.19.0 and earlier.

### What this build cannot do, stated plainly

- It cannot read another launcher's private layout: Android exposes no API for copying folders and
  widget positions out of a third-party launcher. Your ISI layout is preserved across upgrades;
  a fresh install starts from the seeded arrangement and your installed apps.
- It targets API 34 because only the Android 34 platform is installed in this build environment;
  API 37 cannot be compiled here.
- It was built and unit-tested, not installed on a device here. Live profile, shortcut, contact and
  widget behaviour still needs a real phone to confirm.

### Install

1. Download `0.20.0/isimic-0.20.0.apk.zip` and unzip it, or download the APK directly.
2. Tap the APK, allow install from this source if Android asks, then Install.
3. Press Home and choose ISI MIC; the launcher asks Android for the Home role when it does not hold it.

## 0.19.0 (versionCode 20)

| File | Size | SHA-256 |
|---|---|---|
| `0.19.0/isimic-0.19.0.apk.zip` | 16,061,729 bytes | `fd70808772b4e2404e97f9e7ab1eb93df67a46baa82c18e63f93cc3a743a2d94` |
| `0.19.0/isimic-0.19.0-debug.apk` | 16,825,245 bytes | `cfa9731102e5459329e948fab3cd9f89f785879f550096e995b849a9af1c38d8` |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 71 unit tests passing, 0 failures.
Same package `com.isimic.app`, minSdk 26, targetSdk 34 and the same signing key as 0.15.0–0.18.0,
so it installs over the previous build.

### What is in 0.19.0 — one message, the whole panel

- The app now opens on the room with a single composer. Type or dictate your request and press
  **Send to ISI**; the relay runs by itself.
- ISI asks AI #1 (the anchor) first. Your request and that answer go to every other participant.
  AI #2's reply is relayed back to AI #1 through ISI, and AI #3, AI #4… get the same baseline.
- ISI then cross-reviews every remaining pair in both directions, delta-only, in the fixed order
  3↔4, 1↔2, 1↔4, 2↔3, 1↔3, 2↔4 for four slots. Any other panel size generates its pairs
  automatically, so a fifth participant needs no code change.
- The anchor merges the positions into one answer that is shown and, if enabled, spoken. Each hop
  is one real provider call recorded as a message envelope with its round, pair id, delta flag,
  parent envelope and telemetry; a seat that does not answer is reported as degraded, never faked.
- The controls that used to fill the screen — rounds, parallel round, chair check, speak replies,
  participant selection and the voice meeting — are still there under **Options**.
- Omnexora and the two AI divisions are unchanged from 0.18.0.

### Install

1. Download `0.19.0/isimic-0.19.0.apk.zip` and unzip it, or download the APK directly.
2. Tap the APK, allow install from this source if Android asks, then Install.

## 0.18.0 (versionCode 19)

| File | Size | SHA-256 |
|---|---|---|
| `0.18.0/isimic-0.18.0.apk.zip` | 16,056,579 bytes | `fd79d0e0b43d8f525726a34f92bdc241a1c57baa1d277ba1d12be1ad1e16792b` |
| `0.18.0/isimic-0.18.0-debug.apk` | 16,653,768 bytes | `fd3d0d6da2d0b0edecef80053542861760a43c5b56b300e8f565c88695e74396` |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 71 unit tests passing, 0 failures.
minSdk 26, targetSdk 34, signed with the same debug key as 0.15.0 to 0.17.0, so it installs
over them without uninstalling.

### Install

1. Download `0.18.0/isimic-0.18.0.apk.zip` and unzip it, or download the APK directly.
2. Tap the APK, allow install from this source if Android asks, then Install.
3. Android may warn that the file came from a browser; that is the normal sideload warning.

### What is in 0.18.0

- Two separate AI divisions, in separate registries with separate capability models:
  - **Top AI Division (leadership):** ChatGPT (chair), Claude (architecture), Gemini (platform
    research), Grok (critique), Copilot (no wired API, listed as unavailable). It plans, researches,
    architects, writes the one production prompt, evaluates returned work and writes corrections.
  - **Bottom AI Division (production):** Google AI Studio, FLOOT, Freebuff, Base44, Replit,
    Emergent and GitHub, each showing only the capabilities it really supports and whether its
    intake and delivery are programmatic or hand-carried.
- The pipeline now starts with a Top AI conference: a request produces a conference brief, the
  wired seats answer through their own provider API, and only an explicit `VERDICT: APPROVED`
  line opens the architecture stage. Engineering next is refused until that approval exists.
- Production prompt versioning: the approved prompt is `v1.0`; each correction cycle writes
  `v1.1`, `v1.2` … with the Top AI's stated corrections carried into the revision assignment.
  Earlier prompts and assignments are never edited.
- Verification now also requires a recorded Top AI evaluation of the returned work, and the
  release manifest records every conference verdict.
- A Top AI with no wired API can still attend by hand: share the brief, paste the answer back,
  and it is recorded (unparsed answers never count as approval).
- Launcher home shows a labelled Top AI Division row above the labelled production studio row;
  the AI directory and Omnexora screen use the same split.
- Everything from 0.17.0 remains: whole-project preservation, same APK identity, same signing key,
  existing screens, conference, Live Chat bridge, messaging, environment audit, lab and keyboard.

### Limits

- Built and unit-tested here; it has not been run on a physical Android device in this environment,
  so the new conference UI, share sheets and file attach are unchecked on hardware.
- No AI credential ships with the build. Until a provider key is stored, the Top AI Division shows
  "credential needed" and the conference refuses rather than simulating a review.

## 0.17.0 (versionCode 18)

| File | Size | SHA-256 |
|---|---|---|
| `0.17.0/isimic-0.17.0.apk.zip` | 15,986,845 bytes | `242ea7a197af183943debd9dfacca1d0d995e7a20cc409bc44e311d1dd8d897d` |
| `0.17.0/isimic-0.17.0-debug.apk` | 16,532,896 bytes | `efaa6632c3791cb52eeb187760a7810907d6476c86a1da4536372c241c58852b` |

Built with `:app:testDebugUnitTest :app:assembleDebug`; 58 unit tests passing.
minSdk 26, targetSdk 34, signed with the same debug key as 0.15.0 and 0.16.0, so it
installs over them without uninstalling.

### Install

1. Download `0.17.0/isimic-0.17.0.apk.zip` and unzip it, or download the APK directly.
2. Tap the APK, allow install from this source if Android asks, then Install.
3. Android may warn that the file came from a browser; that is the normal sideload warning.

### What is in 0.17.0

- Omnexora production control center: one master specification per request, per-studio
  assignments derived from it, a SHA-256 artifact exchange, cross-studio conflict refusal,
  correction revisions, verification that re-hashes returned files, and a release gate that
  only the user can authorize.
- Everything from 0.16.0 remains: live conference, Live Chat bridge, natural-language
  messaging, environment audit with PDF report, studios, workspace, lab, keyboard.
