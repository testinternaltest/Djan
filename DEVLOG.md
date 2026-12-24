# DJAN development log

## 005.1 — partial, 2026-12-23
Commit 90940fb5180b92a4673e4ceb724787de77b3c0f1. Locked track/tempo/loop controls during count-in and recording; automatic finish at loop boundary; prevent out-of-range notes wrapping; STOP finishes recording. JavaScript parses. Executed existing YIN on five synthetic sine waves at 48 kHz, 4096 samples, amplitude 0.2: [{"f":82.41,"errorCents":0},{"f":110,"errorCents":0},{"f":220,"errorCents":0},{"f":440,"errorCents":0.1},{"f":880,"errorCents":0.1}]. This is a baseline, not evidence of improvement. Browser timing, real microphone, audio comparison and note segmentation remain unverified. No personal audio published. Next: complete 005.1 real-audio comparison and timing tests before acceptance.

## 005.2a — partial
Commit d290266a90c373e85b955768dd4941f3287a63b4. User authorized deferring microphone and sync QA for 005.1. Added optional Direct/Assist selector; Assist preserves detected hits and adds kick on beats 1/3 and bass onsets, snare on 2/4, eighth-note hats. Six executed synthetic assertions passed: original hit preserved, bass kick added, loop bounds, no exact duplicates, empty input stays empty, input not mutated. Fixture produced 14 events. JS syntax passes. No browser or real audio test performed. Existing three-class detector unchanged; full kit, manual editing and persistence of mode remain pending. Next: expand classifier and drum sounds.

## 005.2b — partial
Commit e20a05af1b71e6d3d2880dbf35d95bd548c9a4ff. Nine-piece kit, manual hit reassignment with local persistence, differentiated oscillator/noise synthesis. 11 executed unit checks passed (nine valid instruments, two invalid edits); JS syntax passed. Browser/audio playback not verified. Automatic classifier remains three-class; full kit can be assigned manually. Next implement feature-based classifier, then proceed to 005.3 without waiting for live microphone QA.

## 005.2c — partial
Commit b3cd8126a70076e5994d38a01d981671c689ec23. Nine-class heuristic using pitch confidence, zero-crossing rate and decay. Nine synthetic feature-vector fixtures passed; JS syntax passed. These are rule tests, not audio recognition accuracy. Real recordings and browser runtime not tested. Thresholds provisional. Next 005.3 harmony editor; retain manual correction.

## 005.3a — partial
Commit 0e56e89bcfd5bc8ecdb58a44551e43790472a156. Apply selected/estimated key across melodic tracks, preserve drums, manual MIDI pitch editor, persist edits for existing takes and restore last key. Eight executed unit assertions passed: three melodic corrections, drum preservation, input immutability, timing preservation, zero and half strength. JS syntax passed. Browser and IndexedDB integration unverified; note timing/duration editor and persistent undo pending. Next 005.3b.

## 005.3b — implementation complete, conditional acceptance
Commits ad09e69a94905e3c3922ec2f0a4813296ada1a0a and e222a70d9cff83d0e7f5b3bf85f1257cbf853d29. Note pitch/start/duration/add/delete, loop-bound validation, undo restores key and tracks and persists resulting state, manual notes without recordings saved, drum mode restored. 12 executed note-edit assertions passed. Full inline script executed with mocked DOM (22 IDs), canvas and IndexedDB open stub; startup passed. Initial mock incorrectly omitted single-quoted IDs, corrected harness and reran. Real browser, IndexedDB transactions and audio not verified. Undo history itself remains in memory. 005.3 implementation ready for 006, conditional on deferred device QA; no claim of full runtime acceptance.

## 006a — partial
Commit 2b64cf069d44ed120d9220a75a3631f72c4cb67c. Layered guitar/bass/piano synthesis, harmonic ratios, instrument lowpass and amplitude envelopes, clean/drive guitar tone selector (drive is brighter oscillator layering, not distortion yet), velocity input with default. Six tone-spec assertions passed; script parses. Audio rendering/listening and runtime not tested. Drums unchanged. Next mixer, actual distortion and shared effects.

## 006b — partial
Commit 6bb9e2bb18d638f3a857030149d753d0c6205c3b. Four-channel volume/pan, smoothed parameter updates, master compressor, melodic and drum signal routing. Six executed parameter-clamp assertions passed; JS syntax passed. Audio graph runtime, listening, persistence and load not verified. Next effects and runtime graph tests.

## 006c — partial
Commit 05a7bcc33d64461e03f73018dfcf277964d43614. Guitar waveshaper drive, shared convolution room with wet control. Eight executed DSP-array assertions passed. Full script startup and all 12 instrument/hit paths executed with mocked DOM and Web Audio nodes: 23 source starts, 23 scheduled stops, 73 connections, 25 DOM IDs. This is mocked graph execution, not actual audio rendering. Real listening, performance, presets and mixer persistence remain pending.

## 006d — implementation, conditional QA
Commit 93e1667ce601ff220a4e35ff483b946a13cf50ee. Local mixer persistence (gain, pan, room, guitar tone), three presets, RMS-derived velocity for recorded notes and drum hits. 14 executed assertions passed for normalization, preset selection, velocity mapping and JSON roundtrip. Inline JS syntax passed. Browser storage and actual sound/load not verified; no personal audio used or published in this independent change. Next 007 chord/variation implementation; retain deferred device QA.

## 007a — partial
Commit c75c12f33519cac001604f25404d6941370ea7fb. Diatonic triads in major/minor, three selectable progressions, generated piano chords replace previous generated chords while retaining manual notes, existing undo and local persistence path. Nine executed assertions passed (C major/minor pitches, dominant, event count, bounds, timing, invalid inputs); syntax passed. Browser integration and listening not verified. Equal-duration chords, no inversions or rhythmic variations yet. No personal audio needed or published. Next 007b variations and voicing.

## 007b — partial
Commit d2363c99536af3dc5f0860d00b5e5b0a6b95be01. Smooth minimum-motion triad voicing within MIDI 40–76, root-position option, hold/arpeggio/pulse rhythms. Ten executed synthetic note-event assertions passed, including pitch classes, reduced movement, event counts, timing bounds and input preservation. Inline script syntax passed; browser integration, listening and persistence of selector choices unverified. No personal audio used. Next 008 local command parser and explicit on-device recognition capability check.

## 008a — partial
Commit 813283de97f0d50ca7c8878713f75bb33a8ed685. Exact RU/EN command parser, text fallback, explicit RUN confirmation, local-only SpeechRecognition capability and language pack controls, no remote fallback. 19 executed assertions passed including mocked capability rejection and local flag. Syntax passed. Real browser speech, pack installation, microphone and command UI not verified. No personal audio used. Next 009 sections/Jam; retain deferred device QA.

## 009a — partial
Commit 4bbe75907c38a325b90cefae324bf85f39e035ba. Optional song playback with editable A/B/C order (1–16 loops), A sparse drums, B full band, C no guitar; source notes unchanged, recording bypasses arrangement, local order persistence. Ten executed synthetic assertions passed for validation, wraparound, filtering and source preservation; inline JS parses. Actual browser scheduling, storage and audio not verified. No personal audio needed or published. Sections currently share source loop and differ by instrumentation, not independent clips. Next Jam and final QA.


## 009b — partial
Commit 4fc07c7ab0b3186fef6d2eff9c0888662e703643. Optional local Jam playback fills empty instrument tracks using melodic motif, estimated/selected scale, bass activity, style and energy. Rock/groove/ambient rules, source tracks unchanged, bypass during recording, cached accompaniment per playback. Ten executed synthetic assertions passed: source immutability, preservation, bass/drum/piano generation, ambient drum omission, bounds, finite pitches, empty input, energy-dependent density. Inline script parses. No actual browser/audio test or personal audio comparison performed. Jam currently fills empty tracks only, not expressive reinterpretation of existing tracks; generated notes are playback-only. User reported live test working in 009a; precise sync and pitch accuracy not independently measured. Next 009c integration QA and remaining Jam limitations.


## 009c.1 — persistence fix
Commit 0d85e221ae4f35516b6e6c3b443f0ce2787b1dd1. Clear-track action now stops playback, invalidates Jam cache and persists an empty previously saved track; blocked during pending save. Five source-level checks passed (handler replacement, old handler absent, existing empty-track persistence path, commit call, cache invalidation). No runtime assertions executed in this cycle; browser/IndexedDB regression still required. No personal audio used. Next integration QA and expressive Jam.


## 009c.2 — adaptive dynamics
Commit dc9f1796f589e09eb16fa55f6f2f17bc42c6054c. Retain raw RMS peaks during segmentation, normalize per take with a .2 reference floor and .95 ceiling before correction. Seven executed assertions on equivalent normalization function: monotonicity (2), ceiling, immutability, empty input, invalid input, quiet input. Synthetic only; no browser runtime or real audio comparison in this cycle. Existing stored notes unchanged. Next integration QA and expressive Jam.


## 009c.3 — expressive Jam, partial
Commit 0e2abce9ae18a2f29b890ed3594dd77bf430b69a. Existing melodic performers add scale-snapped responses in gaps at energy >= .55; rock uses fifth, groove third, bass repeats, ambient only piano. Original events preserved. Seven executed assertions on extracted production functions passed: source immutability, high-energy additions, low-energy preservation, ambient guitar preservation, loop bounds, no overlap with original notes, original event preservation. Full inline script parses. Synthetic fixture only; no real audio or browser QA. Generated responses may overlap each other for polyphonic sources; shared chord map and section variations remain pending. No personal audio used or published.


## 009c.4 — Jam response collision fix
Commit 66a2846fae3f70053ce1e2b8b7a9cc161a9c507b. Gap checks now include previously generated responses; first response wins per occupied slot, preserving recorded polyphony. Seven executed assertions on extracted production jamParts with identity pitch-snap stub and synthetic polyphonic fixture passed: immutability, two responses, bounds, original collision avoidance, generated collision avoidance, original preservation, low-energy preservation. Inline script parses. No browser/audio QA or personal audio used. Shared chord map remains next; deferred microphone/sync unchanged.


## 009c.5 — shared Jam harmony
Commit 340fd809c919afc126c3dde89a8d992f31003281. Bar-level diatonic triad scoring from original melodic tracks, duration-weighted with bass double weight and small root preference; bass, piano, guitar and gap responses share the inferred chord. Eight executed assertions on extracted production functions passed (two-bar C/F fixture, bass root, piano/response chord membership, immutability, bounds); full inline script parses. Synthetic notes only, no audio comparison or browser runtime. Empty bars default to tonic; scoring weights provisional. Deferred mic/sync unchanged. No personal audio used. Next integration QA and instrument upgrade.
