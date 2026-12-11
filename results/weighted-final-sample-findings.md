# Weighted style sample: an exam and the same setter's later questions

This page records a fourth worked example. A written midterm from an upper-year university course is combined with in-class poll items written by the same instructor. Vote counts are discarded. Only stems, options and official keys are used.

## Question

A student wants guesses for a final paper with the same format as the midterm. The poll items are a shadow of the setter, not a copy of the exam. Topics taught after the midterm appear only in the later polls. How should the sample be weighted, and do any wording clues survive the move from the exam to later topics?

## Weights

| Source | Single-answer | Multi-select | Weight per item | Share of weight |
|---|---:|---:|---:|---:|
| Written exam | 7 | 4 | 4 | 55.0% |
| Earlier polls | 14 | 8 | 1 | 27.5% |
| Later polls | 5 | 2 | 2 | 17.5% |

The exam keeps the largest weight. Later polls are doubled because they are the only sample for post-exam topics. Their confidence is not doubled: only seven later items have usable text.

## Strongest result: a count habit, not a wording habit

Across 14 multi-select questions:

- Every item has at least two keyed options. None has exactly one.
- 35 of 62 offered options are keyed (56%), 2.5 keyed per question on average.
- Two keyed options is the mode, on 9 of 14 questions.
- No item has every option keyed.

This habit also holds on the two later poll items, but two items are not evidence for a rule.

## Single-answer exclusion candidates

Weighted rates, with a 6,000-trial permutation of answer letters inside each question:

| Clue | Hit rate | Chance | Gain | p |
|---|---:|---:|---:|---:|
| Option repeats a word unique to the stem | 5.3% | 26.1% | -20.9 points | 0.486 |
| Opposite option pair | 16.7% | 54.2% | -37.5 points | 0.612 |
| Absolute wording (always, never, must) | 15.8% | 27.5% | -11.7 points | 0.711 |
| Answer A | 11.5% | 26.3% | -14.7 points | 0.153 |
| Shortest option | 25.0% | 26.3% | -1.3 points | 1.000 |

No row clears significance. These are tiebreakers, not exclusion rules. The longest option gains only 2.6 points (p = 0.822) and middle length gains 6.4 points (p = 0.635). Neither is usable.

## Multi-select exclusion candidates

Rates are per flagged option, with the chance rate set to keyed options divided by offered options.

| Clue | Hit rate | Chance | Gain | p |
|---|---:|---:|---:|---:|
| Option containing "statistical" | 18.8% | 57.7% | -39.0 points | 0.237 |
| Option containing "training" | 25.0% | 63.6% | -38.6 points | 0.156 |
| Option containing "model" | 20.8% | 57.7% | -36.9 points | 0.262 |
| Option repeating a stem word | 21.4% | 59.0% | -37.6 points | 0.442 |
| Absolute wording | 0% | 40% | -40.0 points | 0.706 |

Again, no row clears significance. The word "training" is negative here and positive on single-answer items, so clues must stay within their question type.

## Option words with the lowest and highest correct rates

Fifty-nine content words were checked with the same permutation and corrected across words. The smallest corrected score was 1.000, so none of these is a finding.

| Direction | Word | Slots | Hit rate | Chance | Gain | Uncorrected p |
|---|---|---:|---:|---:|---:|---:|
| Lower | lasso | 11 | 11.4% | 29.3% | -17.9 | 0.059 |
| Lower | always | 5 | 0% | 26.0% | -26.0 | 0.238 |
| Lower | regardless | 4 | 0% | 29.2% | -29.2 | 0.245 |
| Lower | covariates | 4 | 0% | 27.1% | -27.1 | 0.523 |
| Lower | statistical | 6 | 22.2% | 55.7% | -33.5 | 0.368 |
| Higher | above | 4 | 60.0% | 28.0% | +32.0 | 0.356 |
| Higher | basis | 5 | 76.5% | 49.4% | +27.1 | 0.340 |
| Higher | increase | 4 | 83.3% | 56.9% | +26.4 | 0.576 |
| Higher | models | 5 | 45.5% | 24.5% | +20.9 | 0.605 |
| Higher | regression | 19 | 45.3% | 39.9% | +5.4 | 0.637 |

Most of these words name the topic rather than a habit of the setter. An option saying "lasso" on a question about ridge is often a distractor because of the subject matter, not because the setter avoids that word.

Two words reverse between question types: "training" is +22.3 points on single-answer options and -44.4 on multi-select; "above" is +50.0 and -40.0. Do not carry either across formats.

## Question-type cues in the stem

| Cue | Multi-select share | Single-answer share |
|---|---:|---:|
| multiple answer | 21% | 4% |
| are true | 21% | 0% |
| select all | 7% | 0% |
| which of the following is | 7% | 15% |

The first three are weak signs that a question is select-all. The last one is not a sign of a single-answer item.

## Calibration: earlier polls against the exam, then later polls

A clue was treated as matched when the exam and earlier polls pointed the same way by at least five points each. The matched clues were then checked on the later polls.

| Clue | Exam | Earlier polls | Later polls | Verdict |
|---|---:|---:|---:|---|
| Opposite option pair | -50.0 | -12.5 | 0 | Matched, no later signal |
| Absolute wording | -23.3 | -18.3 | +75.0 | Later sample reverses |
| Shortest option | -11.2 | -6.2 | +33.3 | Later sample reverses |
| Multiple of five | +75.0 | +66.7 | -25.0 | Later sample reverses |
| Contains zero | +50.0 | +50.0 | 0 | No later signal |
| Multi-select statistical | -60.0 | -17.9 | 0 | Word absent later |
| Multi-select stem echo | -60.0 | -7.8 | 0 | No later signal |
| Multi-select basis | +26.7 | +33.3 | absent | Later topics differ |

No matched clue survives on the later topics. Use wording clues only for questions that resemble the exam's own topics. For later topics the sample has seven items and no usable text clue.

## Limits

- Small samples: 26 single-answer, 14 multi-select, seven of them from later topics. The smallest detectable gap is roughly 15 to 20 points.
- Poll text came from OCR. Truncated options distort length comparisons; earlier rounds moved by about eight points after cleanup.
- Weights are a judgement. Change them and the weak clues reorder. Only the multi-select count habit stays put.
- Corrected scores are 1.000 for words, 0.153 or higher for single-answer clues and 0.156 or higher for multi-select clues. Nothing here is significant.
