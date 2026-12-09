# Same setter, no votes: what the wording says

This page records a third worked example. The same in-class poll items are used again, but the vote counts are thrown away. Only the stem, the options and the official answer key are kept. That turns 29 well-transcribed poll items into a second batch of questions written by the same instructor who wrote the midterm, which is a larger style sample than the exam alone. Question text and answer keys are not stored here. Only counts and hit rates are published.

## Short answer

No clue cleared the strict layer. The strongest weak signal is option length: the correct option is often neither the longest nor the shortest, worth about 12 points over guessing on well-transcribed items. The letter A is light and B is heavy, but that gap is within what 26 questions produce by luck. On multi-select items no text clue worked at all. The one stable habit is how many options get keyed: about half of them, most often exactly two.

## What changed from the poll round

- The poll round asked whether the class majority predicts the key. This round asks whether the examiner's writing habits do.
- Sample size: 26 single-answer and 14 multi-select questions, up from 7 and 4 in the midterm alone.
- Cost: poll items are clicker questions captured through OCR. Nineteen single-answer items had enough text to use; after cleanup 15 of those were complete (at least three options, each at least 12 characters, no option ending on a half word). Both counts are reported below, full sample and cleaned sample.

## Single-answer: answer position

| Letter | Times keyed | Share | Guessing rate for that letter | Gain |
|---|---|---|---|---|
| A | 5 | 19% | 27% | -7.6 points |
| B | 8 | 31% | 27% | +3.9 points |
| C | 6 | 23% | 27% | -3.8 points |
| D | 6 | 23% | 25% | +7.1 points |
| E | 1 | 4% | - | only 2 questions had an E option |

The guessing rate is not a flat 25%, because seven of the 26 questions have only three options. For each letter the average chance of picking the key by guessing is 27%.

A is 7.6 points under chance, which happens about 19% of the time in a sample this size. That is not a rule. The real cause is uneven option counts: seven questions offer only A, B and C, and E appears twice.

## Single-answer: length

Rank of the correct option by length, 1 = longest:

| Rank | Full sample, 26 | Cleaned sample, 22 |
|---|---|---|
| Longest | 8 (31%) | 7 (32%) |
| Second longest | 7 (27%) | 7 (32%) |
| Third longest | 6 (23%) | 4 (18%) |
| Shortest | 5 (19%) | 4 (18%) |

- Longest: +3.9 points, chance of luck 0.65. Picking the longest option here is the same as guessing, which contradicts the usual advice.
- Shortest: -8.6 points on the cleaned sample, so "avoid the shortest" points the right way, but it rests on two questions out of 22.
- Middle length: 12 of 26 (46%) against 43% chance on the full sample, and 12 of 22 (55%) against 43% chance on the cleaned sample, a gain of 11.8 points with a chance of luck near 0.13.

The cleaned sample shows more, because truncated items distort the length ranking: a long option that got cut short looks average. Even so, the middle-length edge does not survive correction for testing 21 clues: the smallest corrected score is 0.925 on the full sample and 0.578 on the cleaned sample.

`stability.py` separates the two samples:

| Sample | Gain | Permutation p, two-sided | Range after dropping one question | Driven by one question |
|---|---|---|---|---|
| Cleaned, 22 questions | +11.8 points | 0.286 | +8.6 to +14.8 points | No |
| Full, 26 questions | +2.9 points | 0.830 | -0.1 to +5.1 points | Yes, unstable |

So on well-transcribed items the edge is not carried by a single question, but it is also not large enough to call a habit: p = 0.29 makes it a clue worth a try, not a rule. On the full sample it disappears, which is the same lesson as above: length results depend on clean text.

The numeric rules, closest to mean, closest to median and middle numeric rank, fire on zero questions in this bank. Almost every option is prose rather than a number, so those clues cannot be tested here.

## Single-answer: wording

| Clue | Hit / fired | Gain | Reading |
|---|---|---|---|
| Absolute words (always, never, must) | 2/9 | -9.6 points | Avoid absolute wording, but far too weak |
| No absolute words | 7/9 | +9.6 points | Mirror of the row above |
| Words shared with the stem, unique to one option | 1/7 | -12.4 points | Points the wrong way here |
| Words reused from another question's stem | 3/8 | -21.9 points | Points the wrong way here |
| Options that have a contrasting twin | 1/3 | -25.0 points | Three questions, ignore |
| Option containing none of the above | 2/3 | +41.7 points | Three questions, and the exam paper never uses this option |
| Option containing a zero | 3/3 | +50.0 points | Three questions, and the zero is in the sentence, not the value |
| Option with a multiple of five | 2/3 | +38.9 points | Three questions |
| Negative wording | 3/10 | -0.8 points | No signal |

No row reaches the strict layer. With correction across 21 clues, the smallest corrected score is 0.925 on the full sample.

## Multi-select: no wording clue, but a counting habit

Across the 14 items no wording clue came close; the smallest chance of luck was 0.20 on a word that appears in one question. The text carries nothing usable.

The keyed count does carry something:

| Keyed options | Questions | Split |
|---|---|---|
| 2 | 9 | 8 poll, 1 exam |
| 3 | 4 | 2 poll, 2 exam |
| 5 | 1 | 1 exam, 5 of 6 options |

That is 35 keyed options over 62 offered options: about 56%, and 2.5 keyed per question on average. The poll items are tighter still, with exactly two keyed options on 8 of 10.

## How to use it

Ranked by strength, for a question you cannot answer at all:

1. On a multi-select item, start from about half the options. Circle two on a four-option question, two or three on a five-option question. This is the only habit that repeats across both batches.
2. On a single-answer item, prefer the middle-length options and do not trust "pick the longest". The gain is about 12 points on well-transcribed items, with a permutation p of 0.29, so treat it as a tiebreak and not as a rule.
3. Treat A as slightly less likely than the others. The gap has a 0.19 chance of luck on a one-sided reading, so it is a tiebreak at best.
4. Avoid absolute wording, but only as a last tiebreak: nine questions support it.
5. Do not use stem echo or cross-question echo here. Both point the wrong way in this sample.

## Limits

- Same instructor, different medium. Clicker items mostly offer three or four options and are answered live; the written midterm offers four or five. Option counts and the set of available letters differ, so length clues are pulled toward the shape of the clicker format.
- Poll items sometimes include options like none of the above or I'm not sure. The exam paper does not, so several clues fire on one side only and cannot be read together.
- OCR cut many options short. Only 15 of 19 single-answer poll items survived cleanup. Every length result moves by about eight points between the full and cleaned samples, which says the conclusions are sensitive to transcription quality.
- With 26 single-answer questions, the smallest effect this sample can detect is around 15 to 20 points. A real signal smaller than that is invisible here.
- The result describes one instructor in one course. Rerun it for another course rather than carrying these numbers over.
