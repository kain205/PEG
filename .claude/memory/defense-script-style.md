---
name: defense-script-style
description: "How the user wants presentation scripts and slide text written (academic but easy, connected, short)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ba71c7ef-b148-49b3-b0cd-856ddb377306
  modified: 2026-11-29T17:06:16.623Z
---

Speaker scripts (Vietnamese) for the defense: academic wording but easy to follow; every slide has a clear
opening and a one-line bridge to the next; dense slides get a short "where to look" walk-through, light slides stay
1–2 sentences; give the reason behind a choice (e.g. why init from MOT20 = domain gap; why augmentation off at epoch
15). Slide text: clean, centred body, short titles, no raw jargon without a one-line gloss.

Q&A prep (2026-12-02): go slide by slide, wait for the user's OK before the next; for each slide list the
committee questions a reader would raise from what is VISIBLE on it (each table row, number, chart line: "why turn
aug off?", "why this lr?"), answers short and sayable, with the real reason from configs/docs, and flag traps
(e.g. glare frames dropped from detector training vs "detector misses under glare").

**Why:** user rewrote my first YOLOX paragraph into this style (2026-11-30) and asked me to apply it everywhere.
**How to apply:** keep sentences that already work; rewrite only rambling or unexplained ones. Related: [[gap-analysis-video-evidence]]
