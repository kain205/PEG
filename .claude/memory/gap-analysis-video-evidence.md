---
name: gap-analysis-video-evidence
description: "2026-11-28: detector-gap ID analysis + HOTA sub-metrics + video case strips for the defense deck (scripts/35-38)"
metadata:
  node_type: memory
  type: project
  originSessionId: ba71c7ef-b148-49b3-b0cd-856ddb377306
  modified: 2026-11-27T17:19:08.210Z
---

Built for the defense deck sections 4–5 (user wants video evidence, paper-style analysis). Scripts: 35 gap ID analysis
(results/gap_analysis/gaps.csv), 36 fetch single frames from the GlareMOT2 Drive zip by HTTP range (works anonymously,
~1 MB/frame), 37 render case strips (results/qual_cases), 38 HOTA sub-metrics (hota_breakdown.json).

- Gaps (no det IoU>=.5 on a labelled worker), ID kept right after: <0.5 s Ex-Sort 90 % = TrackTrack 90 %; >=2 s Ex-Sort
  9/18 vs TrackTrack 1/16, but Ex-Sort without glare mask 8/18 — long gaps are won by retention + ID recovery, not the mask.
- HOTA parts (test): Ex-Sort AssRe 69.7 vs best tuned 64.6 (no-mask 64.2); AssPr 78.6 vs 81.5; DetRe/DetPr ≈ equal.
- Best case: 401_nga3 GT 28, frames 43950→44226 (11 s white-out): Ex-Sort keeps ID 54, no-mask loses, TrackTrack new ID.
  Failure case: 167_48 GT 1 (dark, 5.8 s > A_max): Ex-Sort new ID, Deep OC-SORT keeps via Re-ID.

**Why:** user dropped per-scene (S5) slides; these give honest, visual support. **How to apply:** reuse these numbers;
say long-gap gains come mostly from retention/recovery. Deck: claude.ai/artifact/EeHhGcufRpjUqqBot5cYSk.
Related: [[baselines-tuned-on-val]], [[exsort-is-team-method]]
