# EA Sports FC 26 Review Quality Classifier

A text classifier that labels Steam reviews of EA Sports FC 26 as `substantive`, `opinion`, or `rant`. Built for CodePath AI201 Project 3.

---

## Community

**EA Sports FC 26 Steam reviews.** EA Sports FC 26 is the FIFA franchise rebranded after EA lost its FIFA license in 2023. Its Steam review section is large, active, and highly varied in quality — from detailed bug reports with hardware specs to one-line emotional venting. This range makes the quality distinction between reviews meaningful and learnable.

The original community was r/worldcup. Reddit was inaccessible: the public JSON API returned 403, alternative frontends (Libreddit, Redlib) also returned 403, and the Reddit developer app flow was blocked by a mandatory policy agreement. Steam was chosen as a substitute because its review API is fully public, requires no authentication, and produces rich user-generated text about soccer.

---

## Label Taxonomy

**`substantive`** — The review contains at least one specific, verifiable claim: a named game mode, a measured frame rate, a described bug with reproduction steps, or a direct version comparison.
- *"On a GTX 1650 4GB, the game starts at 60 FPS but drops to 5 FPS after halftime. Do not buy if you have a 4GB card."*
- *"The anti-cheat software causes severe stuttering and low FPS. The game takes a very long time to launch."*

**`opinion`** — States a clear position with brief reasoning but no specific evidence.
- *"A steal at this price, but only for career mode players — not for Ultimate Team."*
- *"Single player gameplay is still from 2017. Not too disappointed given the low price."*

**`rant`** — Primarily emotional venting. No verifiable claim, nothing actionable.
- *"Wait for FUT champs, get garbage, rage quit, repeat."*
- *"BIGGEST PIECE OF GARBAGE FIX THE DAMN CRASH WE CANT PLAY 2 GAMES IN A ROW"*

---

## Data Collection and Labeling

**Source:** Steam public review API for EA Sports FC 26 (App ID: 3405690), English only, no authentication needed.

**Method:** Python script fetching reviews sorted by `recent` and `helpful`. Two sort modes prevent overrepresentation — recent reviews skew toward short rants, helpful reviews surface more detailed content. Non-English reviews were removed using an ASCII character ratio filter.

**Dataset:** 414 labeled examples.

| Label | Count | % |
|---|---|---|
| rant | 177 | 42.8% |
| opinion | 162 | 39.1% |
| substantive | 75 | 18.1% |

**Split:** 70% train / 15% validation / 15% test (handled by notebook).

### Difficult annotation cases

**Case 1:** *"Good Job ea fc 26. Gameplay with update 1.26 gameplay become smoothly under my core i3 1215u, greatest appreciate for ea developer to optimising in uhd graphics."* — Labeled `substantive` (mentions specific hardware and a named update), but the broken English makes the specific claims hard to parse. Decision: specific hardware mention (i3 1215u) is verifiable, so `substantive`.

**Case 2:** *"ea app is the worst piece of code i've ever seen. One day everything works fine and the next day can't even launch the game."* — Labeled `substantive` (references a specific component: the EA app) despite the emotional framing. The EA app is a named, specific system — not a vague complaint.

**Case 3:** *"Pretty good experience, but the crash and CPU-GPU high temp.. i wonder if its worth it."* — Labeled `opinion`. Mentions CPU-GPU but without any specific measurement or context — the claim isn't verifiable. Decided against `substantive`.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` — a lightweight transformer that fine-tunes well on short text classification tasks.

**Training setup:** Standard sequence classification head on top of DistilBERT. Reviews truncated/padded to 128 tokens.

---

## Baseline

A zero-shot prompt-based classifier using the same label definitions, one example per label, and an instruction to output only the label name. Run against the same 63-example test set.

```
You are classifying Steam reviews for EA Sports FC 26...
Labels: substantive | opinion | rant
[definitions + one example each]
Respond with ONLY one word — the label name.
```

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Baseline (zero-shot) | 44.4% |
| Fine-tuned DistilBERT | 68.3% |

### Per-Class Metrics

**Baseline:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| substantive | 0.57 | 0.36 | 0.44 | 11 |
| opinion | 0.39 | 0.36 | 0.38 | 25 |
| rant | 0.45 | 0.56 | 0.50 | 27 |
| **macro avg** | 0.47 | 0.43 | 0.44 | 63 |

**Fine-tuned:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| substantive | 0.00 | 0.00 | 0.00 | 11 |
| opinion | 0.56 | 0.92 | 0.70 | 25 |
| rant | 0.91 | 0.74 | 0.82 | 27 |
| **macro avg** | 0.49 | 0.55 | 0.51 | 63 |

### Confusion Matrix (Fine-Tuned)

| True \ Predicted | substantive | opinion | rant |
|---|---|---|---|
| **substantive** | 0 | 11 | 0 |
| **opinion** | 0 | 23 | 2 |
| **rant** | 0 | 7 | 20 |

### Failure Analysis

**Which labels are confused?** The dominant failure is `substantive` → `opinion`: all 11 substantive examples in the test set were predicted as `opinion`. The model never predicts `substantive` at all. The secondary failure is `rant` → `opinion` (7 cases).

**Why is the substantive/opinion boundary hard?** Both classes make claims about the game. The difference is specificity — but specificity is a subtle signal. A review saying "the anti-cheat causes stuttering and low FPS" contains specific technical vocabulary, but the sentence structure is nearly identical to a vague opinion. The model learned tone and vocabulary as proxies but couldn't reliably detect specificity as a feature distinct from sentiment.

**Is this a labeling or data problem?** Primarily data: 75 `substantive` examples (18.1% of dataset) produced only ~52 training examples. That is not enough to learn a nuanced boundary against a class three times its size. Some annotation inconsistency also contributed — several labeled-`substantive` examples are arguably `opinion` (see wrong predictions below), which added noise to an already small class.

**What would fix it?** More `substantive` training examples, ideally 150+. A clearer annotation rule distinguishing "mentions a specific feature" (opinion) from "makes a verifiable technical claim" (substantive). The current definition allowed too much overlap.

### Analyzed Wrong Predictions

**Wrong prediction #1**
- Text: *"For some reason, My framerate usually drops after cutscene or in second half-time. I have tried to fixed it with a lot of methods but they change nothing."*
- True: `substantive` | Predicted: `opinion` (confidence: 0.54)
- Analysis: This is a clear substantive failure — it names a specific trigger (cutscene, second half) and describes attempted fixes. The model missed it because the sentence structure ("for some reason... I've tried") reads like personal reflection rather than a technical report. The lack of hardware specs makes it look less "substantive" to the model.

**Wrong prediction #2**
- Text: *"Good Job ea fc 26. Gameplay with update 1.26 gameplay become smoothly under my core i3 1215u, greatest appreciate for ea developer to optimising in uhd graphics."*
- True: `substantive` | Predicted: `opinion` (confidence: 0.45)
- Analysis: This review contains specific hardware (i3 1215u) and a named update (1.26) — both verifiable claims. The low confidence (0.45) shows the model was genuinely uncertain. The broken English likely reduced the model's ability to parse the specificity signals. This is a labeling-plus-data problem: the review is borderline, and the model had too few similar examples to learn from.

**Wrong prediction #3**
- Text: *"you're better off playing a powerpoint presentation, because that's what playing this game feels like"*
- True: `rant` | Predicted: `opinion` (confidence: 0.47)
- Analysis: This is a sarcasm failure. The review makes no verifiable claim and no real position — it is pure emotional expression via metaphor. The model classified it as `opinion` because the sentence is grammatically structured like a reasoned position ("you're better off X because Y"). The model learned surface sentence structure but not sarcastic intent. This is a genuine model limitation — sarcasm detection requires pragmatic understanding.

### Sample Classifications

| Text (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "For some reason, My framerate usually drops after cutscene or in second half-time..." | substantive | opinion | 0.54 |
| "Pretty good experience, but the crash and CPU-GPU high temp.. i wonder if its worth it." | opinion | rant | 0.46 |
| "The anti-cheat software is extremely heavy and causes major performance problems on my PC..." | substantive | opinion | 0.52 |
| "ea app is the worst piece of code i've ever seen. One day everything works fine and the next day can't even launch..." | substantive | opinion | 0.47 |
| "great step_up from fc 25 worht the money. although im not sure why they ddint add a world cup mode..." | substantive | opinion | 0.49 |

All five predictions carry confidence scores below 0.60, reflecting genuine model uncertainty at the `substantive`/`opinion` boundary. The `rant` class is handled more confidently when the signal is unambiguous (pure profanity, all-caps) but weakens when emotional language mixes with a specific complaint.

---

## Reflection: What the Model Learned vs. What Was Intended

The intended distinction was **content specificity** — does the review contain a verifiable claim? What the model actually learned was a rougher proxy: **tone and vocabulary**. Angry or profane text → `rant`. Calm, measured text → `opinion`. The model never learned to detect specificity as a feature independent of tone, because the training data didn't provide enough contrast examples where the two diverge (angry but specific, calm but vague).

The `substantive` class collapsed entirely into `opinion`. From the model's perspective, a review mentioning "anti-cheat causing low FPS" and a review saying "career mode is fun" both look like `opinion` — both are calm, neither is a rant. The specificity signal was too subtle for 52 training examples to capture against a backdrop of 300+ opinion and rant examples.

---

## Spec Reflection

**Where the spec helped:** The requirement to name a specific hard edge case before annotating forced a concrete decision rule — "tone does not determine the label, content does." That rule directly shaped the annotation of every angry-but-specific review in the dataset and would have been skipped without the spec's checkpoint.

**Where implementation diverged:** The spec assumes you read 30–40 posts from your community before committing to labels. The community switch (Reddit → Steam) happened after data collection was already scoped, so labels were designed from a batch of 100 fetched reviews rather than from exploratory reading first. The labels still emerged from real data, but in a different order than the spec intended.

---

## AI Usage

**Instance 1 — Data collection and pre-labeling:** Claude Code was used to write the Python script that fetched 421 reviews from the Steam API, filtered non-English reviews, and applied a keyword-heuristic pre-labeler. The pre-labeler used word count thresholds and signal word lists (hardware terms, version strings, reasoning conjunctions) to assign initial labels. Every label was subject to manual review; approximately 30–40% of `substantive` labels were corrected during spot-checking, and the `rant`/`opinion` boundary was recalibrated after noticing the heuristic over-classified medium-length reviews as `opinion`.

**Instance 2 — Failure pattern analysis:** After evaluation, the wrong predictions were pasted into Claude and it was asked to identify common patterns. It identified three: (1) the model never predicts `substantive`, (2) sarcastic reviews are mislabeled as `opinion`, (3) one non-English review (Spanish) remained in the test set. Patterns 1 and 3 were verified directly from the confusion matrix and the raw CSV.
