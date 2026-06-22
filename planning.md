# Project 3 Planning: Review Quality Classifier

## Community

**EA Sports FC 26 Steam reviews.** EA Sports FC 26 (the FIFA franchise rebranded after EA lost its FIFA license) is a soccer simulation game with a large, active review community on Steam. The discourse ranges from detailed technical breakdowns to one-line emotional venting, making the quality distinction between reviews meaningful and learnable — a good fit for classification.

The original community choice for this project was r/worldcup but Reddit was inaccessible. The public JSON API returned 403, alternative frontends (Libreddit, Redlib) also returned 403, and the Reddit developer app process was blocked by a mandatory policy agreement page. Steam was chosen as a substitute because its review API is fully public, requires no authentication, and produces rich user-generated text about soccer.

---

## Labels

**`substantive`** — Review contains at least one specific, verifiable claim: a named game mode, a measured frame rate, a described bug, or a version comparison.
- *"On a GTX 1650 4GB, the game starts at 60 FPS but drops to 5 FPS after halftime. Do not buy if you have a 4GB card."*
- *"Authentic Mode, Tactical AI, and Weather Effects make this the best iteration since FIFA 15."*

**`opinion`** — States a clear position with brief reasoning but no specific evidence.
- *"A steal at this price, but only for career mode players — not for Ultimate Team."*
- *"Single player gameplay is still from 2017. Not too disappointed given the low price."*

**`rant`** — Primarily emotional venting. No verifiable claim, nothing actionable.
- *"Wait for FUT champs, get garbage, rage quit, repeat."*
- *"BIGGEST PIECE OF GARBAGE FIX THE DAMN CRASH WE CANT PLAY 2 GAMES IN A ROW"*

---

## Hard Edge Cases

**Angry but specific:** Some reviews are furious in tone but contain a specific, reproducible detail (e.g., *"neon blue eyebrows due to a texture rendering conflict"*). These look like rants but aren't.

**Rule:** If a review contains at least one specific, verifiable claim, it is `substantive` or `opinion` regardless of tone. Tone does not determine the label — content does.

**Short but named:** *"Career mode is great."* — This is `opinion` (a position with implied reasoning), not `substantive` (no detail) and not `rant` (no emotion).

---

## Data Collection Plan

**Source:** Steam public review API for EA Sports FC 26 (App ID: 3405690), English only, no authentication needed.

**Method:** Python script fetching reviews sorted by `recent` and `helpful`. Two sort modes prevent overrepresentation of any type — recent reviews skew toward short rants, helpful reviews skew toward longer substantive content.

**Dataset:** 414 labeled examples after deduplication and removal of 7 non-English reviews.

| Label | Count | % |
|---|---|---|
| rant | 177 | 42.8% |
| opinion | 162 | 39.1% |
| substantive | 75 | 18.1% |

No label exceeds 70%. If `substantive` becomes underrepresented, fetch reviews filtered by `votes_up ≥ 5` to surface more detailed content.

---

## Evaluation Metrics

**Primary: macro F1-score.** Accuracy is misleading on an unbalanced dataset — predicting `rant` for everything gives 42% accuracy. Macro F1 averages F1 equally across all three classes and penalizes poor performance on minority classes.

**Secondary: per-class precision and recall.** Low recall on `substantive` means missing valuable reviews (costly). Low precision means mislabeling generic reviews as substantive (less costly but still bad).

**Baseline:** A majority-class classifier scores ~42% accuracy and ~0.33 macro F1. Anything below that is useless.

---

## Definition of Success

The classifier is deployable if:
- Macro F1 ≥ 0.70 on the held-out test set
- Per-class F1 ≥ 0.60 for all three labels
- `substantive` recall ≥ 0.65

Below macro F1 of 0.60, the model should not be deployed.

---

## AI Tool Plan

**Label stress-testing:** Give Claude the three label definitions and ask it to generate 10 reviews at the `rant`/`substantive` boundary. If they can't be cleanly classified, tighten the definitions before annotating.

**Annotation assistance:** The 414 examples in `dataset_raw.csv` are pre-labeled using keyword heuristics. Every pre-label must be manually reviewed and corrected. The `notes` column flags any changed label and why. At least 3 difficult cases will be documented.

**Failure analysis:** After evaluation, give the wrong predictions to Claude and ask it to identify patterns. Verify any pattern by inspecting the raw examples before including it in the writeup.
