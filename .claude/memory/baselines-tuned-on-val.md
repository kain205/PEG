---
name: baselines-tuned-on-val
description: "2026-11-26: all 8 thesis baselines re-tuned on val (SMAC3 100 trials, Ex-Sort recipe); Ex-Sort on par on S1-S3, ahead on S5 only; glare gain on S5 = ~1 long ID"
metadata:
  node_type: memory
  type: project
  originSessionId: ba71c7ef-b148-49b3-b0cd-856ddb377306
  modified: 2026-11-26T13:37:12.779Z
---

Reviewer point (baselines on MOT17 defaults vs Ex-Sort tuned) answered 2026-11-26: every baseline tuned on val_half
with Ex-Sort's recipe (SMAC3 2.4.1, 100 trials, seed 20261123, cost 200-HOTA-MOTA), test once. Protocol
docs/BASELINE_TUNE_PROTOCOL.md, results docs/BASELINE_TUNE_RESULTS.md, runner scripts/33, bootstrap scripts/34,
outputs results/baselines_tune/. Ex-Sort thesis config reproduced exactly in our harness (adapter t_exsortfinal).

- Test HOTA: Ex-Sort 63.07; best tuned Deep-OC-SORT 60.18, ByteTrack 59.83, TrackTrack 59.56 (tuning +0.7..+6.9).
- S1-S3 (seen scenes): Ex-Sort on par (Deep-OC-SORT tuned +0.7 above, CI incl. 0; 6/8 not significant).
- S5 (401_nga3, only test-only scene, 63 % of test frames): Ex-Sort significantly ahead of all but tuned TrackTrack.
- Glare mask gain on S5 (+6.2 HOTA) is ~1 long-lived ID (61 vs 62 IDs); S5 is NOT glare-heavier (torso 5.1 % vs S1 6.2 %).
- Glare gate bolted onto tuned ByteTrack: no gain (needs Ex-Sort's last-box match + ID recovery).

**Why:** the thesis claim "highest HOTA/AssA/IDF1" only holds overall because of S5; wording must say on par on seen
scenes, S5 case study. **How to apply:** use these numbers/wording for the report and slides; do not re-select on test.
Related: [[exsort-is-team-method]], [[tune-on-val-from-scratch]], [[exsort-emission-finding]]
