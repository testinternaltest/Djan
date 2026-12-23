# DJAN development log

## 005.1 — partial, 2026-12-23
Commit 90940fb5180b92a4673e4ceb724787de77b3c0f1. Locked track/tempo/loop controls during count-in and recording; automatic finish at loop boundary; prevent out-of-range notes wrapping; STOP finishes recording. JavaScript parses. Executed existing YIN on five synthetic sine waves at 48 kHz, 4096 samples, amplitude 0.2: [{"f":82.41,"errorCents":0},{"f":110,"errorCents":0},{"f":220,"errorCents":0},{"f":440,"errorCents":0.1},{"f":880,"errorCents":0.1}]. This is a baseline, not evidence of improvement. Browser timing, real microphone, audio comparison and note segmentation remain unverified. No personal audio published. Next: complete 005.1 real-audio comparison and timing tests before acceptance.
