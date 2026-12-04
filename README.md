# ISI MIC builds

APK packages for ISI MIC (`com.isimic.app`). Source, tests and the Omnexora Synapse
orchestration layer live in [legionx916-del/isi-mic](https://github.com/legionx916-del/isi-mic).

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
