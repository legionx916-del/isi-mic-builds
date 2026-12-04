# ISI MIC builds

APK packages for ISI MIC (`com.isimic.app`). Source, tests and the Omnexora Synapse
orchestration layer live in [legionx916-del/isi-mic](https://github.com/legionx916-del/isi-mic).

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
