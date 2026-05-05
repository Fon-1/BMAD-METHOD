# Next-Epics Plan — Smart Translator Earphone

**Status as of 2026-05-05:** Epic 1 (Audio Pipeline Foundation) implemented
in TypeScript, 56 tests passing. Native modules for iOS/Android (Stories
1.6, 1.7) are skeletons only — they need the Expo Bare project to be
bootstrapped before they can be compiled and tested on device.

This document is the **execution plan for Epics 2-10**. It is ordered by
critical-path priority, not by epic number. Each section gives the
concrete next deliverable, the sprint sequence, and the exit criteria
needed to move to the next epic.

The full Given/When/Then acceptance for every story already lives in
`_bmad-output/epics-and-stories.md`. This document is the *index and
schedule* on top of that.

---

## 1. Sprint zero — finish Epic 1 native bridge (1 week)

The Phase 4 work landed the platform-agnostic TS modules. Before any
other epic can ship to a device, the native bridge must be operational.

| Story | Title                                       | Estimate | Notes                                                                                |
|-------|---------------------------------------------|----------|--------------------------------------------------------------------------------------|
| 1.6   | iOS `AudioSessionModule` real implementation | M        | Replace skeleton with real AVAudioEngine tap → JS bridge for 20 ms PCM frames.       |
| 1.7   | Android `AudioSessionModule` real impl      | M        | AudioRecord reader thread + Bluetooth SCO lifecycle + AcousticEchoCanceler integration. |

**Prerequisite for both:** bootstrap an Expo Bare project (`npx create-expo-app --template bare-minimum`) and wire the existing TS modules
into it. Pre-warm the React Native bridge in `App.tsx`.

**Exit criteria:**
- `MicTest` debug screen plays back 1 s of mic capture through the
  earphone in ≤ 80 ms duplex.
- 56 existing unit tests still pass.
- A new `mic-capture-integration.test.ts` exercises the real native
  module via a smoke test (CI on macOS / Android emulator).

---

## 2. Epic 2 — Speech-to-Text Integration (3-4 weeks)

This is the next critical-path epic. Without STT the audio pipeline
produces no transcripts and the rest of the system has nothing to
translate.

### Recommended sprint sequence

**Sprint 1 (1 week) — Cloud STT MVP**

- 2.1 `STTProvider` interface and Deepgram cloud adapter (M)
  - Wire `AudioPipeline.on('chunk')` events into a WebSocket sender.
  - Re-use `audio-types.ts`; do **not** re-encode int16 PCM — Deepgram
    accepts it directly with `encoding=linear16&sample_rate=16000`.
  - Implement `AbortController` cancellation per ADR-004 / project
    rule 17.

**Sprint 2 (1 week) — Multi-vendor + auto-detect**

- 2.2 Google Cloud Speech-to-Text adapter (M)
- 2.4 Automatic language detection (M)
  - Wire detection events to UI (`onLanguageDetected`).
  - Confidence-gating UX per UX §3.2.

**Sprint 3 (1 week) — Engine routing**

- 2.5 Engine router policy & remote config (M)
  - Cloudflare Workers KV fetch with embedded fallback.
  - Per-corridor policy table from ADR-004 §Default policy.
  - **Critical project rule 16:** policy table is the single source of
    truth. No `if (lang === 'ja')` in adapters.

**Sprint 4 (1 week) — On-device fallback**

- 2.3 On-device Whisper adapter (L)
  - Integrate `whisper.rn` or a custom turbo module wrapping
    `whisper.cpp`.
  - Stream-aware via `whisper_full_step`.
  - Lazy-loaded; freed after 5 min idle (project rule 11 inverse).

### Exit criteria for Epic 2

- 1 s of speech → first interim transcript ≤ 500 ms (NFR-1).
- Auto-detect identifies the language with ≥ 90% accuracy on the
  10-language internal fixture set (FR-6).
- Engine router selects the right adapter per language pair without
  hard-coded conditionals.
- `npm run quality` passes; 80%+ coverage on STT adapters.

---

## 3. Epic 3 — Translation Engine (2-3 weeks)

Can run in parallel with Epic 2 once 2.1 (the `STTProvider` interface)
lands. Translation gets text in and emits text out — independent of how
the text was produced.

### Sprint sequence

| Sprint | Stories               | Notes                                                                              |
|--------|-----------------------|------------------------------------------------------------------------------------|
| 1      | 3.1, 3.2              | DeepL + Google MT adapters. Two corridors live (EN↔ES, EN↔ZH).                     |
| 2      | 3.3, 3.5              | GPT-4o-mini Pro-tier adapter with rolling context; partial-transcript pre-emption. |
| 3      | 3.4                   | NLLB-200 distilled 600M on-device adapter (offline-mode foundation).               |

**Critical pre-emption design (Story 3.5):** when STT emits `onPartial`,
MT begins translating the partial; on `onFinal`, MT either reuses or
revises. This is the trick that gets P95 latency down to 1.5 s — without
it, MT only starts after the user stops speaking and the cumulative
latency blows past 2 s.

### Exit criteria

- All 4 adapters pass interface conformance tests.
- Partial-transcript pre-emption verified against fixture: revised
  translation events fire ≤ 200 ms after `onFinal`.
- `EngineEventBus` metrics flowing (project rule 18).

---

## 4. Epic 4 — Text-to-Speech Playback (1-2 weeks)

Can run in parallel with Epics 2-3 since `AudioPlaybackQueue` (already
shipped in Epic 1) is the only dependency.

| Story | Title                                                | Estimate |
|-------|------------------------------------------------------|----------|
| 4.1   | `TTSProvider` interface + ElevenLabs streaming      | M        |
| 4.2   | Azure Neural TTS adapter                             | S        |
| 4.3   | Apple `AVSpeechSynthesizer` / Android `TextToSpeech` | S        |
| 4.4   | TTS voice selection UI                               | S        |

**Implementation note for 4.1:** the existing `AudioPlaybackQueue`
expects 16 kHz int16 PCM. ElevenLabs emits MP3 chunks; you'll need a
native MP3 decoder (iOS `AVAudioFile`, Android `MediaCodec`) feeding
into a resampler that downsamples 24 kHz → 16 kHz. This is the highest
risk implementation detail in Epic 4.

### Exit criteria

- ElevenLabs streaming end-to-end: text in → first audio out ≤ 250 ms.
- Voice picker UI persists per-language selection.
- Offline TTS via platform synthesizer works without network.

---

## 5. Epic 5 — Conversation Mode UI (2 weeks)

Can start once Epic 2.1 (Deepgram adapter) is producing transcripts.
UX §3.1, §3.2, §3.6 are the canonical screen specs.

| Story | Title                                | Estimate |
|-------|--------------------------------------|----------|
| 5.1   | Home screen                          | S        |
| 5.2   | Conversation active session screen   | M        |
| 5.3   | Live transcript component            | M        |
| 5.4   | Engine transparency sheet            | S        |
| 5.5   | Permission flow                      | S        |

**Style:** React Native + Tamagui. Animations via Reanimated 3. No
component library beyond Tamagui — keep the dependency surface small.

### Exit criteria

- Side-by-side dogfooding session: two team members converse in
  English ↔ Spanish for ≥ 5 minutes with no UI freezes.
- Engine transparency sheet shows live latency from `LatencyTimer`
  (project rule 9).

---

## 6. Epic 6 — Lecture Mode UI (1 week)

Smaller than Epic 5 — single-direction listening, scrollable transcript,
parallel translation. Reuse `<TranscriptPair>` from Story 5.3.

| Story | Title                              | Estimate |
|-------|------------------------------------|----------|
| 6.1   | Lecture session screen             | M        |
| 6.2   | Transcript export (TXT, SRT)       | S        |
| 6.3   | Auto-pause on inactivity           | S        |

### Exit criteria

- 30-minute TED talk produces a usable bilingual transcript with no
  memory leaks (RSS stable within ±10 MB after the first 5 min).

---

## 7. Epic 7 — User Management & Settings (2 weeks)

Includes the SQLite history store (FTS5), subscription state machine,
and quick-launch shortcut (FR-10).

| Story | Title                                       | Estimate |
|-------|---------------------------------------------|----------|
| 7.1   | SQLite migrations + FTS5 history table      | M        |
| 7.2   | Onboarding flow (with mic test)             | M        |
| 7.3   | Settings screen (per UX §3.7)               | M        |
| 7.4   | Subscription state machine + RevenueCat     | M        |
| 7.5   | iOS Shortcuts / Android quick-tile          | S        |

**Critical project rule 24** (subscription state server-authoritative):
even though we use RevenueCat for IAP plumbing, the *truth* about a
user's tier lives in our cloud plane (Cloudflare Workers + D1). Do not
gate Pro features on local state alone.

**Critical project rule 19** (SQLite migrations append-only): the very
first migration ships in 7.1. Get the schema right or pay forever.

### Exit criteria

- A new install completes onboarding (including mic test) in ≤ 90 s.
- History search works on a 1000-row dataset with ≤ 50 ms query latency.
- Tier transitions (free → Pro → expired) tested end-to-end against
  a sandbox RevenueCat account.

---

## 8. Epic 8 — Offline Mode (3 weeks)

The hardest engineering work after Epic 1. Can only land after Epics
2.3, 3.4, 4.3 (the three on-device adapters) are stable.

| Story | Title                                          | Estimate |
|-------|------------------------------------------------|----------|
| 8.1   | Offline mode toggle (UX §3.7) + cloud-off gate | S        |
| 8.2   | On-device language pack manager                | L        |
| 8.3   | Whisper-small / NLLB-200 / platform TTS wiring | L        |
| 8.4   | Background download manager                    | M        |

**Critical project rule 8** (cloud-off mode is a hard gate): when the
user toggles cloud off, the WebSocket layer is *not* allowed to attempt
any cloud connection. Add a CI test that asserts no `wss://` URL is
opened with the toggle off.

**Open question (see HANDOFF.md §6):** the original 500 MB budget for 10
languages is not realistic with Whisper-small (466 MB) + NLLB-200 (~600
MB). Either ship per-language packs that download on demand, or move
the offline floor to 5 languages instead of 10. This needs PM/PRD
revision before Story 8.2.

### Exit criteria

- Airplane-mode demo: 60 s of EN ↔ JP conversation works end-to-end with
  no network access.
- ≤ 2.5 s P95 latency on a Pixel 6 (NFR-1 offline).

---

## 9. Epic 9 — Session Sharing / Group Mode (2 weeks)

| Story | Title                                          | Estimate |
|-------|------------------------------------------------|----------|
| 9.1   | QR-code pairing + ephemeral session token      | M        |
| 9.2   | Cloudflare Workers Durable Object relay        | M        |
| 9.3   | Group mode UI                                  | M        |

**Open question (see HANDOFF.md §6):** the ADR specifies a shared-secret
QR code. Consider upgrading to a Curve25519 ephemeral key exchange so
the relay never sees the session secret. This is a privacy hardening
task that may be deferred to Epic 10.

### Exit criteria

- Two devices on different networks pair via QR in ≤ 5 s and exchange
  audio with one-way latency ≤ 800 ms.

---

## 10. Epic 10 — Performance, Privacy, & Polish (2-3 weeks)

The final epic before v1.0. Mostly NFR cleanup.

| Story  | Title                                                      | Estimate |
|--------|------------------------------------------------------------|----------|
| 10.1   | Battery-usage profiling and optimization (NFR-3)            | M        |
| 10.2   | Latency budget audit and reductions (NFR-1)                 | M        |
| 10.3   | "No audio retention" CI lint for server code (NFR-4)        | S        |
| 10.4   | Crash reporting (Sentry) wired with privacy redaction       | S        |
| 10.5   | Privacy policy + in-app data-export tool                    | M        |
| 10.6   | App Store / Play Store assets and metadata                  | M        |

**Critical project rule 6** (server code never persists audio): the CI
lint in 10.3 should grep for any `fs.write` or `s3.putObject` involving
buffers of `int16` or `audio` — this is a reviewable safety net, not a
substitute for code review.

### Exit criteria

- ≤ 15% / hour battery drain on a 2-year-old phone (NFR-3).
- ≤ 0.1% crash-free session rate (NFR-6).
- App Store and Play Store submissions accepted.

---

## 11. Critical path summary

```
Sprint 0 (1w)   Epic 1 native bridges (1.6, 1.7)
                       │
Sprint 1-4 (4w) Epic 2 STT  ──┬── parallel with ──┐
                              │                   │
Sprint 5-7 (3w) Epic 3 MT  ───┘   Epic 4 TTS (2w) ┘
                       │
Sprint 8-9 (2w) Epic 5 Conversation UI
                       │
Sprint 10 (1w)  Epic 6 Lecture UI
                       │
Sprint 11-12    Epic 7 Settings / History / Subscription
                       │
Sprint 13-15    Epic 8 Offline Mode (depends on 2.3, 3.4, 4.3)
                       │
Sprint 16-17    Epic 9 Group Mode
                       │
Sprint 18-20    Epic 10 Polish + ship
```

**Total: ~14-16 weeks of engineering with 2 full-time mobile + 1 full-time
backend developer**, matching the estimate in `epics-and-stories.md`.

---

## 12. What NOT to do (forbidden by project context)

These are repeated from `_bmad-output/project-context.md` because they
will inevitably come up as "shortcuts" during sprint planning:

- ❌ Do NOT introduce Firebase Realtime DB. ADR-002 mandates Cloudflare
  Workers + Durable Objects. Group mode (Epic 9) uses DO; do not pull
  in Firebase as a "quick fix".
- ❌ Do NOT ship voice cloning in v1. Out of scope; revisit after v1.0.
- ❌ Do NOT log raw transcripts in debug builds. Use redaction-aware
  loggers from day one.
- ❌ Do NOT skip the mic test in onboarding (Story 7.2). It exists
  specifically to prevent HFP support confusion on Bluetooth earphones.
- ❌ Do NOT add `Platform.OS` checks in feature code (project rule 12).
  All platform branching lives in `core/audio/` and `native/`.
- ❌ Do NOT use floating-point arithmetic in the audio hot path
  (project rule 2). The HPF in `noise-reduction.ts` is a deliberately
  scoped exception.

---

## 13. How sprint planning should work

When you start a sprint:

1. Read this document's section for the upcoming epic.
2. Read the epic's full Given/When/Then in
   `_bmad-output/epics-and-stories.md`.
3. Refresh the architecture decision context in
   `_bmad-output/architecture.md` and the relevant ADR.
4. Pick stories whose dependencies are met (see §11 above).
5. For each story, commit incrementally with Conventional Commit
   messages (`feat(audio): ...`, `feat(stt): ...`, etc.).
6. Run `npm run quality` before pushing — it mirrors the CI workflow.
7. Open a PR per epic, not per story. Stories are integration units;
   epics are review units.

When the epic is done:

1. Run an Epic Retro (BMAD `ER`): what worked, what didn't, what should
   change in the next epic.
2. Update `project-context.md` if any rule has been revised.
3. Update this document if the critical path has shifted.
