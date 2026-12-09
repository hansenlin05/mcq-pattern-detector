# How the check works

## Guessing rate

A clue marks some options on a question. If it marks one of four options, random guessing would be right 25% of the time. If it marks two of four, guessing would be right 50% of the time. The guessing rate is worked out for each question from the number of options the clue marks.

For a multi-select question the guessing rate for a flagged option is the number of correct options divided by the number of options. Each option is judged as its own true or false statement. The tool never guesses how many answers the question has.

A clue that marks every option, or no option, carries no information and is skipped.

## Strength of a clue

The hit rate is how often the clue finds the right answer. The gain is the hit rate minus the guessing rate. A clue that is right 60% of the time when guessing would be right 25% of the time has a gain of 35 percentage points.

A high hit rate alone is not useful. One topic word in the working papers was right 55% of the time against a 30% chance, a gain of 25 points. A group of risk words was right 53% of the time against a 51% chance, a gain of 2 points. A 50% hit-rate rule would accept both. A gain rule accepts the first and rejects the second. A student may aim to guess right half the time. That is a goal, not a rule for accepting a clue.

The tool also works out how unusual the gain is, given the number of questions. A large gain on two questions is not convincing. A smaller gain on many questions can be.

## Two layers of reporting

The strict layer was designed to answer "does this examiner leave a habit". That question needs strong evidence. A student who has not studied asks a different question: "is there any edge over blind guessing on this paper". The tool now answers both.

| Label | Rule |
|---|---|
| confirmed | At least 5 questions, gain of at least 10 points in one direction, survives correction for many clues, same sign in both halves and in every paper supplied |
| possible | Gain of at least 5 points in one direction on at least 3 questions, but one or more strict checks failed |
| thin | A directional gap under 5 points, or on fewer than 3 questions |
| none | No gap between hit rate and chance |

A possible clue is printed with its sample size and a warning. It is an observation, not a finding about the examiner. A student may try it only on questions they cannot answer.

A negative gap points the other way: the options fitting the clue are right less often than chance. The strict checks and the correction apply in that direction too, so an avoid clue is held to the same standard as a pick clue.

For multi-select questions the strict layer uses correction across the whole clue family. The weaker layer needs a p value below 0.20. The p value comes from exact permutation: the tool rebuilds every possible answer set with the same number of correct options and counts how often it gives a gain as large as the one observed.

## Checks before a clue is confirmed

A check that cannot run, such as the cross-paper check when only one paper is supplied, is skipped for that run. A clue confirmed on one paper alone should be rechecked on the next paper. The optional train and holdout check fits a clue on one part of the paper and confirms it on a disjoint part, and clues that reuse words from other question stems are fitted on the training part only.

## Class poll check

In-class poll data gives a different clue: how the class voted. For a single-answer question the tool marks the most-voted option and compares that with the 1/m guessing rate. It also checks the top two options and the least-voted option.

For a multi-select question each option is judged on its own. The tool compares the vote share of correct and incorrect options with an AUC, the precision of the top k options, and the share of options above 50%. The top-k check uses the number of keyed options, which a student does not know during an exam, so it measures the strength of the signal rather than a usable rule.

The reference distribution is built by shuffling the keyed options within each question. This keeps the number of correct options and the vote counts fixed, and asks how often a random key would look as good. The poll check does not use question text, so it can run on items whose options were cut off.

A poll result describes what the class knew after teaching or discussion. It is not a property of the examiner and it is not available during an exam.

## Extra stability checks

`stability.py` adds three checks that the main table does not print. A permutation test shuffles the answer letters inside each question and counts how often chance alone gives a gap as large as the one observed. Leave-one-out removes each usable question in turn and shows whether one question drives the gain. The overlap-free helper removes questions already explained by a related clue and recomputes the gain. A clue should keep its direction under all three checks before it is treated as more than an observation.

## The same items read as a style sample

A poll item carries two separate records: how the class voted, and how the instructor wrote the stem and options. The second record needs no vote data. Drop the votes, keep the key, and the poll bank becomes one more batch of questions from the same instructor, which is often the largest style sample a student can get.

The text checks then run exactly as they do for any paper. Items whose options were cut off by OCR are cleaned first, and the run is repeated on the cleaned subset, because a truncated option distorts every length clue. In practice the cleaning moves the length results by several points, so both numbers belong in the report.

A style sample is not a copy of the exam. A clicker item usually offers fewer options than a written question, which changes both the guessing rate and the set of letters that can be correct. The pooled sample therefore mixes formats, and a clue that only fires in one format should not be read as a habit of the instructor.

## Where the rules come from

| Source | Idea used |
|---|---|
| `tractorjuice/arc-kit`, certification questions skill | Answer position and a 35% warning level for one letter |
| `vosslab/biology-problems`, `check_question_text.py` | Hedge words, absolute words, and words shared with the stem |
| Costello et al. (2018), summarized in Learning Design Alliance wiki | Four signs that can be checked without a human reader |
| `Mtahirdlbar/mcq-quality-analyzer` | Negative wording and option length balance |
| `rgundam-stevens/MedIWF` | Per question guessing rate and structural flaw checks |
| Mentzer (1982), cited in Training Magazine | Long options are disproportionately correct in some item files |
| The Study Mill, 1,761 AI written questions | Long option and position bias when a writer does not balance choices |
| PMP Exam Test bank, 1,948 questions | Long option above chance and short option below chance in one published bank |
| NCLEX and select all that apply guidance | Judge each option separately and do not guess the number of correct options |
| Chinese exam advice columns | Contrasting options, absolute wording, and words repeated from the stem |

Letter rhymes such as "three long and one short" were not added. Published analyses of high stakes exams report balanced answer positions, and the advice columns disagree with each other on which letter to pick. Numeric rules such as closest to mean are included, but only when every option is a plain number. Rules that need unit conversion or a worked calculation are out of scope.

A grammar agreement rule was also left out. It is often recommended but cannot be measured reliably from plain text alone.

## Why many clue families fail

Item-writing guidance asks writers to make options similar in length and format, to place correct answers evenly across letters, and to build distractors from common errors. Those practices remove the signals that popular rhymes depend on. Writers who know a trick is popular can also write the correct option in the style that the trick rejects. A clue found in one practice bank may be a feature of that bank rather than of the exam.

For numeric options, distractors are often built from the correct value by a multiplier or an intermediate step. That makes answers gather near the middle of the ordered options. This gives the closest-to-mean clue a reason to work, while also making simpler rules such as pick the second largest value unstable. Extreme values can be traps, but they can also be right. A unit or sign check is safer than a blanket ban.

## Limits

A paper with a few questions cannot support a strong claim. Every clue found on a small paper, including a confirmed one, should be tested again on the next paper. Published high stakes exams deliberately balance answer positions, which weakens letter based clues. AI written practice questions show much stronger length and position tells than human written exams, so a clue found in a practice bank may not transfer.

A clue only narrows the options when a student is unsure. It does not measure knowledge and should not replace study.
