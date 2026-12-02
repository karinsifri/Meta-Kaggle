# HW1 checkpoint: staff feedback (received after the 15/11/26 submission)

Verbatim from the course staff's reply to the checkpoint form:

> Your choice of dataset is approved conditionally.
>
> Feedback:
> the proposed schema and task look reasonable. make sure the final schema keeps actual numeric, categorical and text fields as well, otherwise it won't meet the data-type requirement and will give the model very little information.
>
> For further questions please use the Piazza or reception hours. Replies to this email will not be answered.

## What this means for HW1
- Dataset, schema (19 tables) and task (30-day user retention) are approved. Keep them.
- The condition: the column-dropping rules in `hw1-checkpoint-decisions.md` remove many columns (snapshot columns, IDs to missing tables). After dropping, the final schema must still contain real **numeric**, **categorical** and **text** columns, not just IDs and dates. Foreign-key IDs don't count as numeric features.
- Action: during Phase 1/3 of `hw1-game-plan.md`, list the surviving non-key columns per table by type, and confirm each of the three types is clearly present. Put that per-type column count in the report's "Dataset statistics" section (the spec asks for it anyway).
