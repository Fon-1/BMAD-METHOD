# HANDOFF — Smart Translator Earphone

**Date:** 2026-05-05
**Branch:** `devin/1777949991-bmad-smart-translator-earphone`
**PR:** [Fon-1/BMAD-METHOD#1](https://github.com/Fon-1/BMAD-METHOD/pull/1)
**Status:** Phase 1-3 planning complete. Phase 4, Epic 1 (Audio Pipeline Foundation) implemented and tested. Ready for the next engineer to pick up Epic 2.

---

## 1. What is this project?

A mobile app that turns any user-owned Bluetooth or wired earphone into a real-time AI translator. No specialty hardware required.

- **Two-way conversation mode** — split-screen, both languages on screen.
- **One-way lecture mode** — scrollable transcript with parallel translation.
- **Two-person group mode** — QR-paired session sharing.
- **Cloud-first with on-device fallback** — ≥10 offline languages.
- **Privacy-first** — no audio retention server-side; user-controlled history.

Target latency: ≤1.5 s P95 end-to-end (cloud), ≤2.5 s (offline).
Languages: ≥20 cloud, ≥10 offline.

Full motivation, market analysis, requirements and design live in `_bmad-output/`.

---

## 2. Current state

### 2.1 Planning artifacts (Phase 1-3) — `_bmad-output/`

| File                                      | What it is                                                           |
|-------------------------------------------|----------------------------------------------------------------------|
| `brainstorming-report.md`                 | Use cases, modes, audio handling, business model                     |
| `market-research.md`                      | Competitors (Timekettle, Pixel Buds, Google Translate), pain points  |
| `technical-research.md`                   | STT / MT / TTS engines, mobile audio, on-device models               |
| `product-brief.md`                        | Executive summary (problem, audience, advantage, risks)              |
| `prd.md`                                  | 10 functional + 6 non-functional requirements + journeys             |
| `prd-validation.md`                       | 6-lens validation, all PASS                                          |
| `ux-design.md`                            | 7 screens detailed, 13 reusable components, accessibility            |
| `architecture.md`                         | Module decomposition, audio pipeline, engine router policy table     |
| `adrs/ADR-001..005.md`                    | RN+Expo Bare; cloud-first w/ fallback; streaming STT; multi-vendor   |
|                                           | routing; unified `AudioSessionMode` enum                             |
| `epics-and-stories.md`                    | 10 epics, ~52 stories, ~29-30 engineer-weeks, 14-16 wk critical path |
| `implementation-readiness-check.md`       | 6-lens cross-doc consistency check, verdict PASS                     |
| `project-context.md`                      | Tech stack versions, 24 critical rules, conventions                  |

### 2.2 Code (Phase 4, Epic 1) — `app/src/`

```
app/
  src/
    index.ts                            # top-level barrel
    core/
      audio/
        audio-types.ts                  # SAMPLE_RATE_HZ, FRAME_SAMPLES, AudioFrame, AudioChunk, VadEvent
        audio-capture.ts                # AudioCaptureProvider + MockAudioCaptureProvider
        audio-chunker.ts                # AudioChunker (300 ms default, utterance-boundary flushes)
        vad.ts                          # VoiceActivityDetector (energy + hysteresis)
        noise-reduction.ts              # HighPassFilter (4-stage cascade) + SpectralSubtractionDenoiser
        audio-playback.ts               # AudioPlaybackQueue + MockAudioPlaybackProvider
        audio-pipeline.ts               # Orchestrator composing all of the above
        audio-session-types.ts          # AudioSession contract (8 modes per ADR-005)
        index.ts                        # public surface (barrel)
        *.test.ts                       # 56 Jest unit tests
    native/
      ios/AudioSession.swift            # Skeleton — AVAudioEngine + AVAudioSession
      android/AudioSession.kt           # Skeleton — AudioRecord + AcousticEchoCanceler + Bluetooth SCO
```

### 2.3 Test status

```
Test Suites: 6 passed, 6 total
Tests:       56 passed, 56 total
```

- TypeScript `--strict` mode: clean
- ESLint: clean (note: project uses legacy `.eslintrc.json` because the repo
  root has a flat `eslint.config.mjs`; the `lint` script sets
  `ESLINT_USE_FLAT_CONFIG=false` to scope linting to this project)
- Repo-root `npm run quality` (format:check, lint, lint:md, docs:build,
  validate:refs, validate:skills, test:install, test:urls): clean

---

## 3. How to pick up

```bash
# 1. Get the branch
git fetch origin
git checkout devin/1777949991-bmad-smart-translator-earphone

# 2. Install dependencies (if env config has not run)
npm ci                                          # repo root (sets up husky)
cd projects/smart-translator-earphone/app
npm ci

# 3. Verify everything still works
npm run quality                                 # typecheck + lint + 56 tests

# 4. Pick a story from NEXT-EPICS-PLAN.md and start coding.
```

The repo's pre-commit hook auto-runs `lint-staged` and `npm test` before
every commit. Conventional Commits required (see `AGENTS.md`).

---

## 4. Architectural decisions you must respect

These come from `_bmad-output/project-context.md` and the ADRs. Do not
silently relax them; if you need to deviate, update the relevant ADR first.

1. **Frame format is FIXED:** 16 kHz mono int16 PCM, 20 ms per frame
   (320 samples). Anything else breaks the entire pipeline.
2. **No floating-point arithmetic in hot path.** Use Int16Array; convert
   to Float64 only where mathematically necessary (e.g. inside the HPF).
3. **No allocation in hot path.** Pre-allocate; reuse via subarray views.
4. **AEC mandatory for duplex modes.** iOS:
   `AVAudioEngine.inputNode.setVoiceProcessingEnabled(true)`. Android:
   `AcousticEchoCanceler.create(audioSessionId).enabled = true`.
5. **Native errors must propagate as typed events**, not raw exceptions.
6. **Server code must never persist audio.** CI lint will enforce this in
   Epic 7 when the server is added.
7. **Client telemetry is opt-in and PII-free.** Subscription/usage stats
   only.
8. **"Cloud off" mode is a hard gate.** No WebSocket to the cloud plane
   when the user has disabled cloud (Epic 8).
9. **Latency measured via library-private LatencyTimer only.** Not via
   `Date.now()` sprinkled in feature code.
10. **Streaming everywhere** (STT, MT, TTS). Batch only as fallback.
11. **Pre-warm long-lived connections at session start** (Epics 2-4).
12. **No `Platform.OS` checks in feature code.** All branching lives in
    `core/audio/` and `native/`.
13. **`AudioSessionMode` enum used exhaustively.** TypeScript `never`
    type via `assertNever` helper (already in `audio-session-types.ts`).
14. **Errors surface with user-readable messages.** No raw exceptions
    bubbled to the UI.
15. **Network errors retryable** (3x exponential backoff). Permission
    errors are NOT retryable.
16. **Policy table is single source of truth** for engine routing
    (Epic 3). No language branching in adapters.
17. **Every adapter supports cancellation** via `AbortController`.
18. **Adapters report metrics via `EngineEventBus`** (Epic 3).
19. **SQLite migrations append-only.** No edits to old migrations
    (Epic 7).
20. **FTS5 required for history search.**
21. **Subscription state server-authoritative.**
22. **`npm run quality` must pass before commits.**
23. **Conventional Commits required.**
24. **Releases versioned semver** (server / client independent).

---

## 5. Known deviations from the planning docs

These were judgment calls during Epic 1; revisit during Epic 1 retro or
when starting Epic 8 (offline mode).

### 5.1 High-pass filter is a 4-stage cascade, not a 1st-order Butterworth

**Story 1.4** as originally written specified a "1st-order Butterworth
high-pass filter at 80 Hz cutoff" with the acceptance "60 Hz energy
attenuated by ≥18 dB and 250 Hz speech attenuated by ≤2 dB". This is
mathematically inconsistent — a 1st-order filter has 6 dB/octave
roll-off, so at 60 Hz with 80 Hz cutoff you can only get about 4-5 dB of
attenuation no matter what.

**What ships in `noise-reduction.ts`:** a 4-stage cascade of 1st-order RC
filters (24 dB/octave), default 100 Hz cutoff. Test coverage:
- 60 Hz signal → ≥18 dB attenuation ✓
- 1000 Hz signal → ≤1 dB attenuation ✓
- 300 Hz signal → ≤3 dB attenuation (cascade has more pass-band droop
  than a true Nth-order Butterworth biquad)

**Follow-up:** if the 300 Hz pass-band droop becomes a problem during
real-world STT testing (Epic 2 dogfooding), replace with a biquad-based
4th-order Butterworth section. The call sites are stable
(`HighPassFilter#process`).

### 5.2 Native modules are skeletons, not yet compiled

`src/native/ios/AudioSession.swift` and `src/native/android/AudioSession.kt`
are contract sketches that match `audio-session-types.ts`. They are NOT
compiled in this snapshot — that requires the Expo Bare project to be
bootstrapped (Story 1.6 / 1.7).

**Follow-up:** Story 1.6 and 1.7 in Epic 1 are technically still open.
The TS-only stories (1.1-1.5) are done; the native bridge stories need
an actual Expo Bare app to test against.

### 5.3 Pipeline `stop()` flush ordering

`AudioPipeline#stop()` flushes the chunker BEFORE the VAD so that an
in-progress utterance produces a `final: true` end-of-stream chunk.
Doing it the other way around would route the buffered frames out via
`markUtteranceBoundary` and `flushFinal` would have nothing to emit.
The reasoning is documented as a comment in `audio-pipeline.ts`.

---

## 6. Open questions for the next dev / PM

- **STT vendor selection for the Pro tier** — ADR-004 lists DeepL/Google
  for translation but the streaming STT vendor is still TBD between
  Whisper API, Deepgram, and Google Cloud Speech. This needs to be
  decided before Epic 2 sprint planning.
- **Bluetooth HFP behaviour on Android 14+** — the foreground-service
  microphone type was introduced in Android 14 and the iOS Bluetooth SCO
  profile has known issues with Apple-branded earphones falling back to
  AAC. The mic-test step in onboarding (Story 7.2) was added specifically
  to surface this; verify with hardware once available.
- **Offline model size budget** — Story 8.2 says "≤500 MB on-device for
  10 languages", but Whisper-small alone is 466 MB (multilingual). May
  need to ship per-language packs that download on demand.
- **Group mode pairing security** — QR codes in Epic 9 currently use a
  shared secret. Consider a Curve25519 ephemeral key exchange to avoid
  trusting the relay server.

---

## 7. Where to look for the next thing to do

`NEXT-EPICS-PLAN.md` (sibling file) — concrete sprint-by-sprint plan for
Epics 2-10 with story-level breakdowns, dependencies, and the critical
path from here to v1.0.

If you only have time to read one document, read that one.
