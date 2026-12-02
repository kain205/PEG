---
name: deck-sections-4-5
description: "Defense deck sections 4, 5 and 7 (Results, Analysis, Demo) the user presents: artifact links, structure, style rules, facts and caveats for Q&A"
metadata:
  node_type: memory
  type: project
  originSessionId: 0de12c12-f5b1-4532-8726-4a93f56b39c5
  modified: 2026-12-01T10:49:09.993Z
---

User presents sections 4 (Results), 5 (Analysis & Discussion) and 7 (Demo) of the team defense (team deck AIP491_G3.pptx, 54 slides).
**Working deck (2026-12-01): claude.ai/artifact/5QJrzEyXLPkYN3wLoxKnvq** ("Ex-Sort Sections 4–5–7 (gọn)"); old reference
deck claude.ai/artifact/EeHhGcufRpjUqqBot5cYSk (kept unchanged). User exports and finishes in Canva, so their copy can differ.

Decisions 2026-12-01: section 4 stays as the OLD version (full tables; only "6,810 GlareMOT images, first halves" and page
labels "of 53" changed). Section 5 is numbers only: Three Questions · Gain in Identity (DetA ≈, AssA +4.2) · IDs Kept After
a Miss (Ex-Sort vs TrackTrack only) · Which Part (3 glare bars) · Detector or Tracker (84.3% bar + guesses card, merged
old fnfp) · Three Failure Modes (cards: close workers, fixed lamp, long miss w/o glare) · Limitations (4 icon rows, as
in user's Canva). Video cases moved to section 7 Demo as clips, still strips as placeholders until GIFs exist:
clip 1 seq 401 11 s white-out (Ex-Sort / no mask / TrackTrack), clip 2 seq 199 lamp sweep, clip 3 seq 167 dark corridor
failure (vs Deep OC-SORT), clip 4 ID switches seq 199 + 318. Later (same day): section 5 = one claim title per slide (no eyebrow), failures split into 3 image slides, demo stills removed.
Demo shortlist (episodes = detector misses merged within 1 s, scored by baselines losing the ID; sheets results/qual_cases/cand_*.png):
A 401 gt28 f43872-44225 11 s white-out (all 4 baselines + no-mask lose) · B 311 gt1 f1243-1661 15 s behind machine (all lose)
· C 199 gt343 f4258-4371 lamp sweep, predicted box shown · D 130 gt1038 f564-673 · E 199 gt338 f3727-3863 ·
fails F 401 gt9 f9161-9631 (Deep OC-SORT keeps) · G 167 gt1 dark corridor. DONE same day: demo slides demoA (401 white-out, 3 panels incl. no-mask), demoC (199 lamp sweep vs TrackTrack), demoF
(401 gt9 failure vs Deep OC-SORT) as MP4 in the deck + GIFs for Canva; files and scripts in results/demo_clips/ (make_clip.py,
clips.json; green = first ID in clip). AP50 chart kept with both lines (user preferred it). Main table: best per column bold
(div grid .gt/.gr/.gc). Old note: GIF prototype of clip 1 (frames via scripts/36,
boxes in results/, renderer scripts/37) once the user approves. Page totals in the team deck are inconsistent; final
renumber pass needed.

Style the user approved (eyebrow REMOVED 2026-12-01 at user request): one short title line "Ex-Sort …", body vertically centred, one visual + one say line, Vietnamese
notes with a bridge to the next slide; scripts per [[defense-script-style]]. Facts: [[gap-analysis-video-evidence]],
[[baselines-tuned-on-val]].
Q&A facts: detector init = TrackTrack mot20 weight, code + hyper-params = ByteTrack MOT17 ablation (configs/yolox/README.md);
θ_nms/τ chosen on val (initial config won SMAC3); static-lamp phantom FP fixed by credible rules (FP 13,041→4,304, MOTA
72.5→80.1) but a real track parked under a fixed lamp still never ages (seq 318); FPS breakdown docs/FPS_BENCHMARK.md
(mask 7.9 ms, ReID 8.6, GMC 17.1, detector 34.3). Not deploy-ready: recall 83.9 %, one dataset, desktop GPU only.
**Watch:** Tracking Setup must say baselines are tuned. Team PPTX slide 51 (Summary, section 6, not the user's) still had
default-baseline deltas (+4.19 HOTA, +8.96 IDF1, 23 fewer IDSW, MOTA −0.11); tuned values are +3.51, +7.25, 46 fewer, −0.08.

2026-12-03 (Q&A prep session): user's master deck is Canva (PDF export AIP491_G3.pdf, 51 pages). Section 5 rebuilt as an
editable PPTX (native shapes, Roboto, scripts in notes) by scratchpad tools/build_sec5.py; decisions: slide 40 = "Ex-Sort
Keeps IDs Longer" with DetA vs AssA only (62.76 vs 62.66 TrackTrack; 64.08 vs 59.84 Deep OC-SORT), title-only cards; no
"without glare mask" on slides (Q&A only); AssPr not on slides, so the lamp slide no longer cites it; errors slide = bar +
one glare line (guesses card dropped to Q&A). Detector AP50 chart: one line only (val without S4). User wants Q&A that is
paranoid about what is visible on each slide; scripts general, deeper numbers only when asked.
2026-12-03 later: section 5 trimmed by the user (Glare Check and Misses-at-Detector slides dropped; failures titled
"Failure 1/2/3"). Failure 2 = seq 401 ID 19 under a ceiling lamp, no worker, kept 81 s (cam clock 10:01:25-10:02:46).
Failure 3 caveat: tuned Deep OC-SORT max_age 180 vs Ex-Sort 120, so it keeps the ID by longer retention, not proven ReID.
Limitations (user's final): Identity / Lighting / Speed / Generality, future work phrased as directions.
New demo videos (Ex-Sort vs DIP side by side, live "ID changes" counter): seq 130 whole (0 vs 2, TrackTrack also loses
the 5 s glare gap) and seq 127 whole (0 vs 5); renderer scratchpad fail/demo.py, frames in results/qual_frames.
