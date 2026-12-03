# Staff rulings from Piazza (summary)

Conclusions from staff answers on the class Piazza, in my own words. Add new rulings as they come up. Only the rulings are kept here, not the original questions or answers.

## Submission
- **Submit only the clean dataset** (the RelBench-format output of `prepare_data.py`), not the raw database files. `prepare_data.py` still takes `--raw_dir`. Graders get the raw data from the frozen snapshot shared on 2/12/26.

## Temporal leakage and features
- **Splits apply to the task table, not the database.** To predict at time t, any record whose information was available before t may be used, whichever split period it falls in. If the splits are chronological and don't overlap, test can't leak into val and val can't leak into train.
- **Use the time a label becomes known, not the event time.** In this task, the label of a row at t' covers (t', t'+30], so it is known only at t'+30.
- **Historical aggregates of past labels may include val and test labels** if they were already known at prediction time. When predicting row by row, the aggregate can be updated as labels become known. When a whole batch is predicted at once, use only the labels known at that moment.

## Baseline 1 (historical majority)
- **Ties are broken by a coin flip**, both for a user's own history and for the global fallback. Use a fixed seed so results are reproducible.
