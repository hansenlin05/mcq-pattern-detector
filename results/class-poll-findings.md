# Class poll sample: the class majority as a clue

This page records a second worked example. The data are 39 scored questions from in-class polls in an upper-year university course. Question text and answer keys are not stored here. Only counts and hit rates are published.

## Short answer

The most-voted option was the correct answer on every scored single-answer question in this sample. On multi-select questions the highest-voted option was also correct every time. Text clues were not reliable, even after this sample was added.

## What the sample contains

There are 24 single-answer questions and 15 multi-select questions. Two unscored questions had no published answer and were left out. Option text was clear enough for text checks on 29 questions. The other 10 were used only for the poll checks.

## Poll clues on the single-answer questions

| Clue | Hit rate | Chance | Gain | Questions | Chance of luck |
|---|---|---|---|---|---|
| Most-voted option is correct | 24/24 = 100% | 24.6% | +75.4 points | 24 | p < 0.0001 |
| Top two options contain the answer | 24/24 = 100% | 49.2% | +50.8 points | 24 | p < 0.0001 |
| Least-voted option is wrong | 24/24 = 100% | 75.4% | +24.6 points | 24 | p = 0.0009 |

## Poll clues on the multi-select questions

| Clue | Hit rate | Chance | Gain | Questions | Chance of luck |
|---|---|---|---|---|---|
| Most-voted option is correct | 15/15 = 100% | 52.0% | +48.0 points | 15 | p < 0.0001 |
| Least-voted option is wrong | 12/15 = 80.0% | 48.0% | +32.0 points | 15 | p = 0.0066 |
| Top k options are correct | 82.8% | 52.0% | +30.8 points | 15 | p = 0.0001 |
| Options above 50% are correct | 14/14 = 100% | 52.0% | +48.0 points | 14 options | covers 14 of 36 keyed options |

The option-level vote share ranks correct options above incorrect ones with an AUC of 0.864 on the multi-select questions and 0.935 when every option is pooled. A permutation check gives p < 0.0001 in both cases.

The top-k row uses the number of keyed options, which a student does not know during an exam. It shows the strength of the signal, not a usable rule. The 50% row is usable, but it covers only 39% of the keyed options. The rest still need knowledge.

## Text clues after adding the sample

The midterm sample and the poll sample were pooled for the text checks: 26 single-answer questions and 14 multi-select questions.

No single-answer clue reached the confirmed layer. The smallest corrected score was 0.464, from a multiple-of-five check and a contains-zero check, each on only 3 questions. Answer B, answer D and the longest-option clue all had a corrected score of 0.836, and their two halves pointed in opposite directions.

No multi-select clue reached even the weak layer. The smallest chance of luck was 0.32. The text of the options did not carry a signal that survived the larger sample.

A later round reads the same items in a different way: not as votes, but as a style sample written by the same instructor, after cleaning up the OCR text. See `same-setter-style-findings.md`. The cleaned rerun also finds no confirmed clue; the only clue with a repeatable edge is option length, and the poll-specific clues above are not affected by it.

## How to use it

Use knowledge first. A poll clue is for a question you cannot answer at all.

If you remember the class consensus, pick the most-voted option on a single-answer question. On a multi-select question, treat the highest-voted option as a strong candidate, and treat options above 50% as strong candidates. The least-voted option can be set aside, but 3 of the 15 multi-select questions had a least-voted option that was correct, so this is not a rule.

Do not change an answer you actually know because of a poll result. The poll is a memory aid. It is not visible during the exam, and it does not replace study.

## Limits

The polls were run in class, often after teaching or discussion. A 100% result says the class knew the material at that moment. It is not a hidden signal left by the examiner, and it may not repeat on a different paper.

The sample is one term of 18 polls, not a random sample of exams. The option text came from OCR and 10 questions had to be dropped from the text checks because options were cut off. The top-k result needs the number of correct options, which is unknown in an exam. These clues narrow a guess. They do not measure knowledge.
