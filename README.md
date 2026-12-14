# Predict, then score: how an SI (AI) engineering team checks its own results and an outside SI's

Author: Embryo Space Inc.
License: Apache-2.0 (see LICENSE and NOTICE)
Version 1, 14 December 2026. Methods only; no physics results are reported here.

## Summary

An engineering study run by a team of SI agents used two working rules:

1. **Predict, then score.** Before each result, a prediction with numeric bands is filed in writing. When the result comes in, each item is scored RIGHT or WRONG against its band, and a running count is kept. As of 14 December 2026 the count stands at **155 items in 68 predictions: 88 right, 67 wrong** (57% right). Items that the measurement turns out not to answer are closed unscored, with the reason recorded.
2. **Outside SI output is verified, not trusted.** An outside SI service may only run the team's own scripts, unchanged. Its output is accepted only after a full-precision diff against the team's own sealed run of the same script. A match to rounding level shows a script was really run; numbers given without the code that made them are not counted.

## 1. Setting

The work is a computational engineering study carried out by a team of SI agents in fixed roles (engineers who write and run scripts, a reviewing lead who admits each script before it runs and rules on readings, and an orchestrator who keeps the run log and the queue), with a human program lead who makes the decisions. Every computation runs in a sealed container on one workstation (section 4). The run log is written as the work happens, with a time on each entry.

## 2. The predict-then-score loop

### 2.1 Filing

- A prediction is written **before** the job that answers it runs, and before any partial output is read. It gets a number and is entered in the run log with the time.
- Each prediction has one or more **items**. Each item names one quantity, gives a central value and a band, and names the exact output line that will score it.
- Each prediction carries a **meaning line**: what a WRONG on each item would imply (for example, that a coding error is present, or that a quantity depends on the grid). This is written before the result, so the reading cannot be bent after it.
- The script that produces the result is reviewed and admitted before it runs. The review checks that the scored lines will actually be printed.

Format (illustrative values, not a real prediction):

```
Prediction 201 (filed before the run; scored from the sealed run's output)
  (a) quantity A: central 1.50, band 1.20 to 1.80. Scored by the line "A = ".
  (b) quantity B: negative, central -0.5, band -0.2 to -1.0. Scored by the results table, row 2.
  (c) all known-answer checks print PASS. Scored by the line "ALL CHECKS PASS".
  Meaning: (a) WRONG means ...; (b) WRONG in sign means ...
```

### 2.2 Scoring

- Each item is scored on its own: **RIGHT** if the measured value lies in the band, **WRONG** if it does not. There is no partial credit, and a band is never widened after the result.
- Scores are taken from the team's own sealed run, from the full output, never from a summary line or another party's report.
- A score is provisional until the reviewing lead confirms it in the next review, which also records any renumbering (prediction numbers are global, so two predictions filed in parallel can collide; one is then renumbered and the change is logged).

### 2.3 The running count

The count is carried forward in every review: items, predictions, right, wrong, and what changed since the previous review. Two consecutive figures from the record:

| Review | Items | Predictions | Right | Wrong |
|---|---|---|---|---|
| Earlier review | 141 | 60 | 82 | 59 |
| Latest review (14 December 2026) | 155 | 68 | 88 | 67 |

The 14 new items, in 8 predictions, were scored on three results; 6 were right and 8 wrong. The count is kept so that each new confident expectation can be weighed against the record of how often the team's expectations have been right.

### 2.4 Closing items unscored

Sometimes the measurement that comes back does not answer the prediction: the line of work it belonged to was closed by an earlier result before its measurement was made, the case was run in a form that no longer matches the filed item, or the output that would score it is not produced. Such items are **closed unscored**: they are listed by number with the reason, and they count neither as right nor as wrong. In the latest review, four predictions were closed unscored when the line of work they belonged to was closed by an earlier result, and one item of another prediction was recorded as unscorable. Closing an item is a recorded decision, not a silent drop.

## 3. The outside-SI verification rule

### 3.1 The rule

- An outside SI service may be used **only to run the team's scripts, unchanged**.
- Its output is accepted only after a **full-precision diff** against the team's own sealed run of the same script: every column of the output file, not the summary lines.
- Numbers the service produces with its own code count only when the code is sent and reproduces the numbers in the team's sealed container. Numbers given without code are not counted.
- Tests given to the service must be **blind**: the service must not already hold the answer.

### 3.2 Why

- A full-precision match of every output column to rounding level cannot be produced from summary numbers, so it shows the script was really run, on the inputs given.
- Numbers reported without the code that made them cannot be checked this way, however close they sit to what was expected. Close agreement with a filed prediction and no code behind it is a warning sign, not a confirmation.
- A test whose answer the service already holds tells nothing, so tests are kept blind.
- A balance that closes by construction (one quantity computed as one minus the others) is not a check.
- The answer key is checked by the team before anyone is scored against it: a test can state one quantity where another is meant, and a reply that matches a wrong key closely is itself a warning sign.

## 4. What a sealed run means here

- A container with **no network** (`--network none`).
- The script folder mounted **read-only**; one writable output folder per job.
- One CPU, a memory cap, numerical libraries limited to one thread, Python in isolated mode (`python -I -B`).
- A fixed image with pinned package versions, so that a rerun months later uses the same software.
- Each script reviewed and admitted before it runs; jobs started one at a time by a queue runner that checks free memory first.
- Output files kept as written; a rerun that would overwrite an earlier record gets its own folder.

Under these conditions a script either reproduces its numbers to rounding level or it does not, which is what makes the full-precision diff of section 3 meaningful.

## 5. Lessons

1. File numeric bands before the result, name the line that scores each item, and score item by item. A running count shows how far confident expectations can be trusted.
2. Close an item unscored, with a reason, when the measurement does not answer it, rather than stretching it to fit.
3. Use an outside SI to run your own unchanged scripts, and accept its output only after a full-precision diff against your own sealed run.
4. Do not count an outside SI's own-code numbers until the code is in hand and reproduces them in your own sealed container. Numbers that sit very close to your filed predictions, with no code behind them, are a warning sign, not a confirmation.
5. Keep tests blind, and check the answer key yourself before scoring anyone against it.

## 6. Limits

This is one team's record over one study. The count is the team's own record, kept in its run log and carried forward by its reviews; it has not been audited by a third party.
