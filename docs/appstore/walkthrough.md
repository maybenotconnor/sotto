# App Store submission walkthrough

Operator's guide for the human-gated flight-check items in
[#21](https://github.com/maybenotconnor/sotto/issues/21). Phases are ordered so
that no later work gets invalidated by an earlier failure. Items marked
**[delegable]** can be handed to a Claude session instead.

Companion docs: [`listing.md`](listing.md) (store copy),
[`review-notes.md`](review-notes.md) (App Review notes + D14 URLs).

---

## Phase 0 — USPTO TESS search (D13 remainder) — ~15 min, do first

The only step whose outcome could still force a rename; nothing else starts
until it's clean.

1. Go to <https://tmsearch.uspto.gov> and search `sotto`.
2. Filter to **Live** marks; scan for **International Class 009** (downloadable
   software) and **042** (SaaS). Dead/abandoned marks don't matter.
3. Danger pattern: a live 009/042 mark whose goods/services cover *audio
   recording, transcription, dictation, or note-taking software*. "Sotto"
   restaurants/wine/fashion coexist fine — trademark rights are per-category.
4. Residual risk even if TESS is clean: sotto.to (macOS local dictation app)
   may hold common-law rights in the adjacent space.
5. Log the outcome on #21. A conflicting live mark → stop, rename (all copy is
   find-and-replace ready).

## Phase 1 — Developer portal + signing (B5) — ~20 min

1. **Membership:** <https://developer.apple.com/account> → team **XV3864F3BP**
   shows an active **paid** Apple Developer Program membership, role Account
   Holder/Admin. (Free team → enroll first, $99/yr.)
2. **iCloud container:** Account → Certificates, Identifiers & Profiles →
   **Identifiers** → filter (top right) → **iCloud Containers** → **+** →
   `iCloud.app.decanlys.sotto`.
3. **App IDs:** confirm `app.decanlys.sotto` exists (weeks of device builds
   auto-registered it). Open it → Capabilities → tick **iCloud**, assign the
   container → Save.
   - The widget ID `app.decanlys.sotto.SottoWidgets` **need not be created by
     hand** — building the **Sotto** scheme to a device once registers it
     (signing happens before launch, so it registers even if the run errors).
     It may appear under an auto-generated "XC…" name; that's normal.
   - Manual fallback (only on a "Failed to register bundle identifier" error):
     Identifiers → **+** → App IDs → type **App** → Explicit bundle ID exactly
     `app.decanlys.sotto.SottoWidgets` → **tick no capabilities** (the widget
     has no entitlements file; any capability here would mismatch) → Register.
   - Never *run* the auto-created SottoWidgets scheme: the bundle contains only
     a Live Activity, so Xcode's "show widget" launch step always fails with
     `deviceprocesscontrolservice Code=8`. Harmless, but not a real signal.
4. **Signing is already automatic** — `CODE_SIGN_STYLE: Automatic` lives in
   `project.yml` (survives `xcodegen generate`; a UI-ticked checkbox would
   not). To verify in Xcode: open `Sotto.xcodeproj` → Project navigator
   (Cmd+1) → click the top blue **Sotto** icon → under **TARGETS** pick
   **Sotto** → **Signing & Capabilities** tab. Expect: ☑ Automatically manage
   signing, Team set, "Xcode Managed Profile", an iCloud box with the
   container. Repeat for **SottoWidgets** (no capability boxes there — that's
   correct). Prerequisite: Xcode → Settings → **Accounts** has the Apple ID
   with this team. Red error text in this pane → stop and investigate.

## Phase 2 — App Store Connect record (D14) — ~30 min

1. <https://appstoreconnect.apple.com> → **My Apps** → **+** → **New App**.
2. Platform **iOS** · Name **`Sotto — Offline Auto Notetaker`** (fallback if
   taken: "Sotto — Offline Meeting Notes") · Primary language English (U.S.) ·
   Bundle ID **app.decanlys.sotto** · SKU `sotto-ios-1` · Full Access.
3. Sidebar → **App Information**: Subtitle `Notes that start themselves` ·
   category Productivity (secondary Business) · age rating questionnaire →
   all No → 4+.
4. Sidebar → **Pricing and Availability**: price + territories.
5. Sidebar → **App Privacy**: policy URL
   `https://maybenotconnor.github.io/sotto/privacy/` → data collection
   questionnaire → **no data collected** ("Data Not Collected" label; matches
   the shipped privacy manifest).
6. **Version page** — left sidebar, under the **iOS App** heading, the entry
   **"1.0 Prepare for Submission"** (yellow dot). One long scrolling form:
   screenshots at top → Promotional Text / Description / Keywords / Support
   URL (paste from `listing.md`; support URL is the repo issues page) → Build
   (empty until Phase 7) → App Review Information → Version Release. No
   "What's New" field on a 1.0.
7. **App Review Information** (bottom of the version page): paste the
   `review-notes.md` block · Sign-in required: **No** · contact details ·
   demo video link once Phase 5 produces it.
8. ⚠️ Sidebar pages are app-wide; the version page is per-release. Nothing
   saves until **Save** (top right) on each page.

## Phase 3 — Archive + validate (B4) — ~15 min

1. Xcode: scheme **Sotto**, destination **Any iOS Device (arm64)** (Archive is
   greyed out on simulator destinations).
2. **Product → Archive** → Organizer → **Validate App** → App Store Connect →
   automatic signing.
3. This validates three shipped bets at once: the Icon Composer `.icon`
   rendering the 1024 marketing icon, distribution signing with the iCloud
   entitlement, and the privacy manifest. Any error → capture verbatim.

## Phase 4 — Device passes (C8–C12) — interleave with daily use

- **C8 — [`2026-07-06-m12-hardware-verification.md`](../superpowers/plans/2026-07-06-m12-hardware-verification.md)
  top to bottom, ticking boxes in the file.** Spike **S1 first** (background
  mic activation after force-kill; no Omi needed) — if iOS refuses, the
  auto-fallback becomes a notification flow, a pre-ship code change. Then:
  basic pairing (name via service UUID, codec 20), failover timings
  (walk-away ≈6 s + notification; walk-back ≈15 s; radio blip → no split),
  low-battery notification, overnight soak, force-kill relaunch, the seven
  transport-race confirmations. Completing this closes #12.
- **C9 — interruption drill:** incoming call, FaceTime, Siri, lock — each
  pauses capture; Live Activity tap resumes.
- **C10 — battery:** after a representative day, Settings → Battery →
  screenshot Sotto's share into #21. No marketing battery claims before this.
- **C11 — real-world VAD:** pocket day, table meeting, noisy café —
  conversations split sensibly, openings not clipped.
- **C12 — long-meeting summary (#14):** 1–2 h session; cloud provider
  produces notes; note the on-device behavior on the same transcript.

## Phase 5 — Screenshots + demo video (D15/D16)

1. **Screenshots** on simulators **iPhone 17 Pro Max** (6.9″) and **iPad Pro
   13″**; Cmd+S in Simulator saves a PNG. One set per size. Only the first
   three shots show in search — follow the shot-list order in `listing.md`.
   **[delegable]**: seeding the sim with a realistic day of conversations.
2. **Demo video — film during C8:** screen-record the phone while a second
   camera shows the pendant: pairing, speaking near it, walk-away failover
   notification, lock-screen Live Activity. Rough is fine. Upload unlisted →
   link into `review-notes.md` and the ASC review field.

## Phase 6 — Full test suite (B6) — **[delegable: "run the suite"]**

Manual version: `xcodebuild build-for-testing -project Sotto.xcodeproj -scheme
Sotto -destination 'platform=iOS Simulator,name=iPhone Air'` once, then
`test-without-building` in chunks of ~17 `-only-testing:SottoTests/<Suite>`
flags. Single full runs exceed tool timeouts; a killed run wedges the
simulator — reboot it before trusting results.

## Phase 7 — TestFlight (D17) → Submit

1. Organizer → archive → **Distribute App → App Store Connect → Upload**.
   Processing ~15–30 min; export compliance auto-answered by the plist key.
2. ASC → **TestFlight** tab → Internal Testing group → add yourself → install
   via TestFlight. First store-signed build: verify the full loop, production
   iCloud sync, Live Activity.
3. Optional: an **External** group triggers Beta App Review — a cheap first
   read on the 2.5.4 posture before the real submission (the spec's M7 probe).
4. Version page → select build → **Add for Review → Submit**. Typical
   turnaround 24–48 h. A 2.5.4 rejection → respond in the Resolution Center
   with the review-notes framing (user-initiated session, always-visible
   indicators) rather than resubmitting blind.
