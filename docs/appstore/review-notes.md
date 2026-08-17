# App Review information — v1.0

One merged block for the ASC **App Review Information → Notes** field (4,000-char
limit): the 2.5.4/2.5.14 framing plus the seven answers from the 2026-08-14
Guideline 2.1 information request, deduplicated. The complete Resolution Center
reply (all seven points answered inline, screen recording attached) is at the
bottom. No demo account (no accounts exist). Device OS at submission: iOS 26.6.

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

TESTED ON: iPhone Air, iOS 26.6 (primary physical device — two-plus weeks of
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

## Resolution Center reply (complete — paste with the recording attached)

> Thank you for the review. Responses below, numbered to match your request.
> This information has also been added to the App Review Information → Notes
> field for future submissions, as instructed.
>
> 1. Screen recording: attached. Captured on a physical iPhone running
> iOS 26.6, beginning at first launch. It shows the full typical flow:
> onboarding including the recording-consent page, the microphone and
> notification permission prompts, the one-time on-device speech model
> download, starting a listening session (note the system orange microphone
> indicator and the lock-screen Live Activity with its pause control), a
> conversation being detected, and the resulting on-device transcript and
> generated notes, followed by sharing and deletion. The app has no account
> registration or login, no paid content or subscriptions, and no
> user-generated content shared between users — recordings are private
> local files.
>
> 2. Devices and operating systems tested: iPhone Air running iOS 26.6
> (primary physical device — tested in daily real-world use for over two
> weeks, including the store-signed TestFlight build), plus iPhone 17 Pro
> Max and iPad Pro 13-inch simulators on iOS 26.5. A 380-test automated
> suite runs against every release.
>
> 3. Functions and target audience: Sotto is a meeting notetaker for
> professionals who want notes without taking them by hand. The user taps
> Start before a meeting; on-device voice activity detection records only
> while people are actually speaking, each conversation is transcribed
> on-device, and brief meeting notes are generated on-device. The problem it
> solves: capturing decisions and action items from spoken conversations
> without manual note-taking, while keeping audio private. Recording is
> always user-initiated and runs only until the user stops it.
>
> 4. Setup and access instructions: no login or credentials exist. Complete
> onboarding (accept the recording-responsibility page, allow microphone),
> download the speech model when offered, tap Start, speak for about 30
> seconds, then remain silent for about a minute (45-second silence
> timeout); the conversation appears on the home screen with its transcript
> and notes. Sample files are not needed — any nearby speech produces a
> conversation.
>
> 5. External services: none are required for core functionality, which runs
> entirely on-device using Apple frameworks (SpeechAnalyzer for
> transcription, Foundation Models for notes, and a bundled CoreML
> voice-activity model). The developer operates no servers, and the app has
> no accounts, analytics, or tracking. Optional, off-by-default integrations,
> each configured by the user with their own account or API key: iCloud
> Drive (transcript backup), Deepgram (optional cloud transcription),
> OpenAI / Anthropic / OpenRouter or a user-specified server (optional cloud
> summaries), and WebDAV (optional backup to the user's own server).
>
> 6. Regional differences: none. The app functions identically in all
> regions. On-device transcription language availability follows Apple's
> SpeechAnalyzer locale support on the user's device. Onboarding reminds
> users that recording-consent laws vary by region and requires them to
> accept responsibility for lawful use.
>
> 7. Regulated industries / protected material: not applicable. Sotto
> operates in no regulated industry and contains no third-party protected
> material.

## Also on the app record (D14) — done

- Privacy policy URL: `https://maybenotconnor.github.io/sotto/privacy/`
- Support URL: `https://github.com/maybenotconnor/sotto/issues`
- Nutrition labels: "Data Not Collected" (matches the shipped privacy manifest).
