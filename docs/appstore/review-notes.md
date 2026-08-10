# App Review information — v1.0

Paste the block below into the "Notes" box in App Store Connect (~1,600 of the
4,000-char limit). No demo account (the app has no accounts) and no attachment —
the demo-video idea was dropped 2026-08-09: no feature requires the optional
wearable, so guideline 2.1's hardware-video expectation doesn't apply. The
notes' load-bearing job is the 2.5.4 background-modes justification.

---

Sotto is a meeting notetaker. The user taps Start; the app then listens in the
background, records only while people are actually speaking (on-device voice
activity detection), transcribes each conversation on-device, and saves it as
a Markdown file with generated notes. Recording is a user-initiated session
with background continuation — it runs until the user stops it, and nothing
is ever recorded outside a session the user started.

BACKGROUND MODES (2.5.4): "audio" captures microphone audio only during the
user-started session, for the app's core recording purpose. "bluetooth-central"
supports an optional Bluetooth microphone accessory (the Omi wearable); no
feature requires it, and the app is fully reviewable with the iPhone
microphone alone.

RECORDING VISIBILITY AND CONSENT (2.5.14): while listening, the iOS orange
microphone indicator is always on and a persistent lock-screen Live Activity
shows recording state with a pause/resume button. Phone calls, FaceTime, and
Siri automatically interrupt the microphone. Onboarding requires the user to
accept responsibility for recording-consent laws before the first session;
that page cannot be skipped.

PRIVACY: the default configuration processes everything on-device (Apple
SpeechAnalyzer and Apple Foundation Models). The developer operates no
servers and collects no data — no accounts, no analytics, no tracking.
Optional cloud transcription, summaries, and backup are off by default and
use the user's own API keys or servers, disclosed in Settings.

HOW TO TEST: complete onboarding (accept the recording-responsibility page,
allow microphone), download the speech model when offered, then tap Start —
note the orange indicator and the lock-screen Live Activity. Talk for about
30 seconds, then stay silent for about a minute (45-second silence timeout);
the conversation appears on the home screen with its transcript and notes.

---

## Also on the app record (D14) — done

- Privacy policy URL: `https://maybenotconnor.github.io/sotto/privacy/`
- Support URL: `https://github.com/maybenotconnor/sotto/issues`
- Nutrition labels: "Data Not Collected" (matches the shipped privacy manifest).
