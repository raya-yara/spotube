# Milestone 0: baseline

Status on 7 December 2026: **build and automated tests done; phone test pending.**

- Starting point: upstream 6.2.0, commit `8fbb86ea4`, tag `baseline-upstream-6.2.0`.
- Application code is unmodified. Changes so far: `.github/workflows/android-ci.yml`, `.gitignore` and this file.

## Automated results

| Run | Debug APK | Kotlin tests | Rust tests |
|---|---|---|---|
| [1](https://github.com/raya-yara/spotube/actions/runs/47840440702) | Built | 490 passed, 26 failed | 11 passed, 1 ignored |
| [2](https://github.com/raya-yara/spotube/actions/runs/47842884266) | Built | 516 passed | 11 passed, 1 ignored |

Run 1 failures: every `AudioPlayerTest` case needs five audio files that the repository does not contain. Fix: the workflow generates tones and provides VLC and a virtual sound output.

Limits of these results:

- Some tests need an environment variable (real Jam server, VLC crossfade, PulseAudio volume, theme benchmark). Without it they return early and still count as passed.
- They cover shared code and the desktop player. **None covers the Android player, notification or media session.**

## APK under test (run 1)

| Item | Value |
|---|---|
| Application ID | `org.spotube.spotube` |
| Version | 6.2.0 (49) |
| Android | 9 or later; target API 37 |
| Size | 382 MB. The debug Rust library for four processor types makes up 283 MB of it |
| Signature | Valid (v2), Android debug key. Not for distribution |
| SHA-256 | `450b48426b4183ab315939c3785dcb4d0bc3d77f01e07f976bc7fe533daa8993` |

Each CI run may sign with a new debug key. If so, a later debug APK cannot install over this one without uninstalling it first.

## Moto G85 test

Use music files you own, already stored on the phone. The local library needs no plugin. Skip the plugin steps in onboarding.

| # | Test | Expected | Actual | Pass/fail |
|---|---|---|---|---|
| 1 | Install and open | Reaches the welcome screen | | |
| 2 | Library, local tracks, allow access | Your music is listed | | |
| 3 | Play, pause, seek, next, previous | Each responds correctly | | |
| 4 | Shuffle, repeat one, repeat all | Order and repeat are right | | |
| 5 | Lock the screen for 10 minutes | Music continues | | |
| 6 | Pause and play from lock screen and notification | Both work | | |
| 7 | Rotate the phone | No crash (upstream issue 3228 reports one) | | |
| 8 | Play music here, start a video in another app (music should pause), then press Play for this app on the lock screen or notification | The video pauses; both do not play together (suspected audio focus fault) | | |
| 9 | Receive a call while playing | Pauses, then resumes | | |
| 10 | Bluetooth or headset buttons; disconnect while playing | Buttons work; music pauses on disconnect | | |
| 11 | Close and reopen | Queue returns; position in the track is expected to restart | | |
| 12 | Swipe the app away while playing | Music stops (upstream's design) | | |
