# How the check works

## Guessing rate

A clue marks some options on a question. If it marks one of four options, random guessing would be right 25% of the time. If it marks two of four, guessing would be right 50% of the time. The guessing rate is worked out for each question from the number of options the clue marks.

For a multi-select question the guessing rate for a flagged option is the number of correct options divided by the number of options. Each option is judged as its own true or false statement. The tool never guesses how many answers the question has.

A clue that marks every option, or no option, carries no information and is skipped.

## Strength of a clue

The hit rate is how often the clue finds the right answer. The gain is the hit rate minus the guessing rate. A clue that is right 60% of the time when guessing would be right 25% of the time has a gain of 35 percentage points.

The tool also works out how unusual the gain is, given the number of questions. A large gain on two questions is not convincing. A smaller gain on many questions can be.

## Two layers of reporting

The strict layer was designed to answer "does this examiner leave a habit". That question needs strong evidence. A student who has not studied asks a different question: "is there any edge over blind guessing on this paper". The tool now answers both.

| Label | Rule |
|---|---|
| confirmed | At least 5 questions, gain at least 10 points, survives correction for many clues, same direction in both halves and in every paper supplied |
| possible | Gain above zero on at least 3 questions, but one or more strict checks failed |
| thin | Gain above zero on 1 or 2 questions |
| none | Gain at zero or below |

A possible clue is printed with its sample size and a warning. It is an observation, not a finding about the examiner. A student may try it only on questions they cannot answer.

For multi-select questions the strict layer uses correction across the whole clue family. The weaker layer needs a p value below 0.20. The p value comes from exact permutation: the tool rebuilds every possible answer set with the same number of correct options and counts how often it gives a gain as large as the one observed.

## Checks before a clue is confirmed

A check that cannot be run is marked as untested. It is not treated as a pass. The optional train and holdout check uses one part of the paper to find clues and a separate part to confirm them.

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

Letter rhymes such as "three long and one short" were not added. Published analyses of high stakes exams report balanced answer positions, and the advice columns disagree with each other on which letter to pick. Rules about calculating answers, such as checking the last digit of a number, need arithmetic rather than a text clue and are out of scope.

A grammar agreement rule was also left out. It is often recommended but cannot be measured reliably from plain text alone.

## Limits

A paper with a few questions cannot support a strong claim. Every clue found on a small paper, including a confirmed one, should be tested again on the next paper. Published high stakes exams deliberately balance answer positions, which weakens letter based clues. AI written practice questions show much stronger length and position tells than human written exams, so a clue found in a practice bank may not transfer.

A clue only narrows the options when a student is unsure. It does not measure knowledge and should not replace study.
