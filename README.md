# ISI MIC builds

APK packages for ISI MIC (`com.isimic.app`). Source, tests and the Omnexora Synapse
orchestration layer live in [legionx916-del/isi-mic](https://github.com/legionx916-del/isi-mic).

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
