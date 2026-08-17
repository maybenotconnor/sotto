# App Review information — v1.0

One merged block for the ASC **App Review Information → Notes** field (4,000-char
limit): the 2.5.4/2.5.14 framing plus the seven answers from the 2026-08-14
Guideline 2.1 information request, deduplicated. The Resolution Center reply
itself stays short (template at the bottom) with the physical-device screen
recording attached. No demo account (no accounts exist). Before pasting,
replace `26.x` with the exact iOS version from Settings → General → About.

---

Sotto is a meeting notetaker for professionals who want notes without taking
them by hand. The user taps Start; the app listens in the background, records
only while people are actually speaking (on-device voice activity detection),
transcribes each conversation on-device, and saves it as a Markdown file with
generated meeting notes. Recording is a user-initiated session with background
continuation — it runs until the user stops it, and nothing is recorded
outside a session the user started. Value: decisions and action items are
captured without manual note-taking, private and offline by default.

SCREEN RECORDING: attached to our reply — captured on a physical iPhone
running the latest iOS, beginning at first launch: onboarding including the
recording-consent page, the microphone and notification permission prompts,
the one-time speech model download, a listening session (orange mic
indicator, lock-screen Live Activity), a detected conversation with its
transcript and notes, then sharing and deletion. The app has no account
registration or login, no paid content or subscriptions, and no
user-generated content shared between users.

TESTED ON: iPhone Air, iOS 26.x (primary physical device — two-plus weeks of
daily real-world use, plus the store-signed TestFlight build); iPhone 17 Pro
Max and iPad Pro 13-inch simulators (iOS 26.5); 380-test automated suite.

SETUP / ACCESS: no login or credentials exist. Complete onboarding (accept
the recording-responsibility page, allow microphone), download the speech
model when offered, tap Start, speak for ~30 seconds, then stay silent about
a minute (45-second silence timeout); the conversation appears on the home
screen with its transcript and notes. No sample files are needed — any
nearby speech produces a conversation.

EXTERNAL SERVICES: none required for core functionality — voice detection
(bundled CoreML model), transcription (Apple SpeechAnalyzer), and notes
(Apple Foundation Models) run entirely on-device; the developer operates no
servers and collects no data (no accounts, analytics, or tracking).
Optional, off by default, each configured by the user with their own account
or API key: iCloud Drive (transcript backup), Deepgram (cloud
transcription), OpenAI / Anthropic / OpenRouter or a user-specified server
(cloud summaries), WebDAV (backup to the user's own server).

BACKGROUND MODES (2.5.4): "audio" captures microphone audio only during the
user-started session, for the app's core recording purpose.
"bluetooth-central" supports an optional Bluetooth microphone accessory (the
Omi wearable); no feature requires it — the app is fully reviewable with the
iPhone microphone alone.

VISIBILITY AND CONSENT (2.5.14): the iOS orange microphone indicator is
always on while listening; a persistent lock-screen Live Activity shows
recording state with a pause/resume button; phone calls, FaceTime, and Siri
automatically interrupt the microphone; onboarding requires accepting
responsibility for recording-consent laws and cannot be skipped.

REGIONAL DIFFERENCES: none — the app functions identically in all regions;
on-device transcription language availability follows Apple's SpeechAnalyzer
locale support. REGULATED INDUSTRY / PROTECTED MATERIAL: not applicable.

---

## Resolution Center reply template (short)

> Thank you for the review. The screen recording (item 1) is attached,
> captured on a physical iPhone running the latest iOS, starting at first
> launch and covering the typical user flow including all permission prompts.
> The remaining requested information (items 2–7: devices tested,
> functionality and audience, setup instructions, external services, regional
> consistency, and regulated-industry status) has been added to the App
> Review Information → Notes field as instructed. In brief: no accounts or
> logins exist; core functionality is entirely on-device with no required
> external services; the app functions identically in all regions; and no
> regulated industry or protected material is involved. Happy to provide
> anything further.

## Also on the app record (D14) — done

- Privacy policy URL: `https://maybenotconnor.github.io/sotto/privacy/`
- Support URL: `https://github.com/maybenotconnor/sotto/issues`
- Nutrition labels: "Data Not Collected" (matches the shipped privacy manifest).
