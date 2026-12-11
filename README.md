# MCQ Pattern Detector

This tool helps a student who has not studied pick answers on a multiple choice paper. It looks at past papers from the same course and reports clues that did better than blind guessing. A clue never replaces real knowledge. It only narrows the options when the student is unsure.

The code works on its own. A copy of the shared helpers sits in `src/`. The original helpers live in `hansenlin05/reusable-scripts/01_exam_mcq_strategy`. A weekly check compares the copies by content hash and opens an issue if they diverge. The extra stability script is compared in the same way.

## Two layers of results

The tool prints one of four labels for each clue.

| Label | Meaning | What to do |
|---|---|---|
| confirmed | Clears every strict check in its direction: at least 5 questions, at least 10 points of gain, correction for testing many clues, and the same sign in both halves and in every paper supplied | Safe to use as a tiebreak |
| possible | At least 5 points of gain in one direction on at least 3 questions, but one or more strict checks failed | Worth a try when the answer is unknown |
| thin | A directional gap under 5 points, or on fewer than 3 questions | Too little data to rely on |
| none | No gap between hit rate and chance | Ignore |

The first version of this project only reported confirmed clues. That design answered the wrong question. It tested whether an examiner had a habit. A student needs something weaker: any edge over blind guessing, even a small and noisy one. Both layers are now printed, and the weaker layer is clearly marked so it cannot be mistaken for a finding about the examiner.

A negative gap means the options fitting the clue are right less often than chance. The tool reports those as avoid, and the strict checks apply in that direction too, so an avoid clue can be confirmed.

## The idea

A clue is a rule about the options. One rule says "the answer is B". Another says "the answer is the longest option". For each question the tool marks the options that fit the rule, then checks whether the right answer is among them.

Random guessing depends on how many options the rule marks. If a rule marks one of four options, guessing is right 25% of the time. If it marks two of four, guessing is right 50% of the time. The tool compares the rule with that figure, not with a fixed 25%.

For a multi-select question, each option is judged on its own. The chance rate is the number of correct options divided by the number of options. The number of right answers is never guessed in advance.

A poll clue uses the class vote counts instead of the option text. It asks whether the most-voted option, or the options above 50%, were more often correct than guessing would be.

## Run it

Python 3, standard library only.

```bash
cd src

# single-answer questions
python run_checks.py --pe2 questions.json --alpha 0.05 --holdout

# select-all-that-apply questions
python multi_checks.py --bank multi_questions.json --alpha 0.05

# class poll responses
python poll_checks.py --bank poll_questions.json

# permutation, leave-one-out, and overlap checks for numeric clues
python stability.py --pe2 questions.json --trials 10000 --rule "closest to mean"
```

Each tool prints one row per clue. `n` is the number of questions the clue applies to. `chance` is the guessing rate. `hit rate` is how often the clue finds the answer. `gain` is the gap between the two. `p` and `q` show how unusual the gain is. `tier` is the label from the table above. A short list of usable clues is printed at the end.

## Data format

The single-answer reader expects an array of objects with `n`, `opts`, `ans`, `stem`, and an optional `lo` or `stem_clean`. The Markdown reader expects blocks headed `## Q<number>`, four options written as `**A.**` to `**D.**`, and a line with `Correct answer: X`.

The multi-select reader expects an array of objects with `n`, `opts`, `correct` as a list of letters, and `stem`.

The poll reader expects `n`, `correct` as a list of letters, and `votes` as a map from each option letter to its vote count. `n_opts` is optional and is inferred when absent.

## Clues checked

| Group | Clues |
|---|---|
| Answer position | A, B, C, D, and the share of each position |
| Option length | longest, shortest, longest with ties, middle, neither longest nor shortest |
| Numbers | odd, negative, a multiple of five, contains zero, closest to mean, closest to median, middle numeric rank, answer is sum of two others |
| Wording | hedge words, no hedge words, absolute words, no absolute words, negative words, all or none above, words shared with the stem, words reused from another question stem |
| Option pairs | options that have a contrasting twin |
| Per word | any content word that appears in at least two options |
| Poll consensus | most-voted option, top two options, least-voted option, top k options, option-level vote share |

The length, wording and contrast families come from long-standing test-taking advice and item-writing research. Numeric rules run only when every option is a plain number. Letter preferences and rhymes about three long options and one short option were dropped because published guidance contradicts them and large published banks disagree. The tested-and-rejected cases are recorded in `docs/false-positives.md`.

## Results on real samples

`results/` holds four worked examples from upper-year university courses. One is a written midterm. One is a set of in-class poll responses. One reuses the poll items as a style sample from the same instructor, with the vote counts thrown away. One weights the exam above the polls and separates earlier from later polls to model a later exam with the same format. All four record every round, including the rounds where nothing survived. Question text and answer keys are not stored here, only counts and hit rates.

A poll item can be read two ways. As a vote it says what the class agreed on. As a style sample it says how the same instructor writes options. The second reading needs no vote data at all, so it also works for any past paper you can find.

## Read more

`docs/methodology.md` explains the calculations in plain language, lists the sources of each clue family, and states the limits. `docs/clue-catalog.md` keeps the checked clues with their counts. `docs/false-positives.md` explains results that looked strong and failed later checks. `docs/student-checklist.md` lists the reading and elimination steps that come before any clue.

## Limits

A confirmed clue only narrows the options when a student is unsure. It does not replace knowing the material. A paper with a few questions cannot support a strong claim. A possible clue may be luck, so it should be tested again on the next past paper. Published high stakes exams deliberately balance answer positions, which weakens letter-based clues. Past papers, answer keys, and personal data are not stored here.

## Layout

| Path | Purpose |
|---|---|
| `src/mcq_framework.py` | Question model, readers, and the checks |
| `src/run_checks.py` | Single-answer command line tool and rule list |
| `src/multi_checks.py` | Multi-select command line tool |
| `src/poll_checks.py` | Class poll command line tool |
| `src/stability.py` | Permutation, leave-one-out, and overlap checks |
| `docs/methodology.md` | Plain language method note |
| `docs/clue-catalog.md` | Checked clues with counts and verdicts |
| `docs/false-positives.md` | Results that failed later checks |
| `docs/student-checklist.md` | Reading and elimination steps |
| `results/` | Published check results on two real samples |
