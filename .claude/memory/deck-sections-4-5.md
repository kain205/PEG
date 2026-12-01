---
name: deck-sections-4-5
description: "Defense deck sections 4–5 (Results, Analysis) the user presents: artifact link, structure, style rules, facts and caveats for Q&A"
metadata:
  node_type: memory
  type: project
  originSessionId: ba71c7ef-b148-49b3-b0cd-856ddb377306
  modified: 2026-12-01T09:59:13.042Z
---

User presents sections 4 (Results) and 5 (Analysis & Discussion) of the team defense (whole talk ~15 min, their part ~5 min).
Slides artifact: claude.ai/artifact/EeHhGcufRpjUqqBot5cYSk (read it before editing; local source was in a session scratchpad,
may be gone). User exports PPTX from it and finishes in Canva, so their Canva copy can differ (e.g. Limitations redone
there as 4 icon rows: Detection / Lighting / Identity / Scope).

Order (pages "N of 55"): d4(32) YOLOX-X Training · Tracking Setup · Metrics · Protocol & Hyperparameters (Table 4.3 symbols
s_min τ θ_nms θ_assoc n_conf A_max η θ_out T_glare) · Main Results (tuned baselines) · Runtime · d5(39) · Three Questions ·
Q1 The Gain Is in Identity · Case: 11 Seconds in a Lamp's Glare · IDs Kept After a Detector Miss · Which Part Does the Work? ·
Q2 Detector or Tracker? · Fewer Misses, More Guesses? · Q3 Identity Switches · A Long Miss Without Glare · Limitations (49) ·
Backup: Case 2. User deleted per-scene (S5) and "Detector on Test" slides — do not re-add.

Style the user approved: orange eyebrow line + short title, body vertically centred, one visual + one say line, Vietnamese
notes; scripts per [[defense-script-style]]. Facts: [[gap-analysis-video-evidence]], [[baselines-tuned-on-val]].
Q&A facts: detector init = TrackTrack mot20 weight, code + hyper-params = ByteTrack MOT17 ablation (configs/yolox/README.md);
θ_nms/τ chosen on val (initial config won SMAC3); static-lamp phantom FP fixed by credible rules (FP 13,041→4,304, MOTA
72.5→80.1) but a real track parked under a fixed lamp still never ages (seq 318); FPS breakdown docs/FPS_BENCHMARK.md
(mask 7.9 ms, ReID 8.6, GMC 17.1, detector 34.3). Not deploy-ready: recall 83.9 %, one dataset, desktop GPU only.
**Watch:** Tracking Setup must say baselines are tuned (user's PPTX once reverted it to "default MOT17").
