# AI-tool use log (HW1)

Running log for the report's AI-tool use section, which the spec requires. Each entry records what I asked, what I used and how I checked it. Add an entry at the end of every session.

Tools: **Claude (claude.ai project)** for the checkpoint-era discussions, and **Claude Code** (in this repo) from 2/12/26.

Entries before 3/12/26 were rebuilt from git history and `notes/`. Lines marked *(fill in)* are things only I know.

---

## Up to 15/11/26: HW1 checkpoint (claude.ai project)
- **Asked:** *(fill in: e.g. help choosing the dataset, schema tables, task definition)*
- **Used:** *(fill in)*
- **Verified:** schema and column checks were run on Kaggle in a notebook against the 14/11 data (e.g. UserAchievements being a current-state snapshot was checked on a 500K sample). *(fill in what else)*

## 2/12/26: repo setup and Phase 0 (Claude Code)
- **Asked:** write a `CLAUDE.md` (tutor role, workflow rules), turn the checkpoint into notes, write the phased game plan for finishing HW1, help set up the uv environment.
- **Used:** `CLAUDE.md`, `notes/hw1-checkpoint-decisions.md`, `notes/hw1-game-plan.md`. I ran the setup commands myself (Kaggle download, `uv` commands); Claude explained them.
- **Verified:** the game plan was written from `docs/hw1.pdf` *(fill in: did you check it against the spec yourself?)*. The relbench version was checked by finding `load_dataset` in the installed package that `docs/load_example.py` calls.

## 2/12/26: Phase 1 timestamps (Claude Code + `notebooks/01_timestamps.ipynb`)
- **Asked:** how DuckDB reads the CSVs, why some date columns come back as VARCHAR, and a skeleton notebook with the logic left as TODOs. Claude also filled in the time columns for tables with only one date column; I made the multi-column choices myself.
- **Used:** the explanation of DuckDB type sniffing (recorded in `hw1-data-findings.md`: declare types explicitly in `prepare_data.py`). Decisions came out of the discussion: day resolution, public-visibility time columns for `Kernels`/`KernelVersions`, and the rule that other date columns must be <= the time column.
- **Verified:** every fact in `hw1-data-findings.md` comes from a query on `data/raw/`, e.g. that `MadePublicDate` is never before `CreationDate` (0 cases), and the 62%/37% split. RelBench's `upto(t)` being inclusive was checked in `relbench/base/table.py`. The `kerneler` bot was identified from the data (20,773 of the 23,921 NULL-date notebooks) and cross-checked on the Meta Kaggle dataset page.
- **Problem:** Claude overwrote the `TIME_COLS` cell without reading it first and deleted my `ForumTopics`/`Competitions` entries. Since then it reads a file before editing it.

## 2/12/26: Piazza rulings (Claude Code)
- **Asked:** summarize the staff answers I pasted into rulings.
- **Used:** `notes/piazza-rulings.md` (the rulings only, in my own words; the original posts aren't kept).
- **Verified:** *(fill in: did you check the summary against the original answers?)*

## 3/12/26: next steps; start this log (Claude Code)
- **Asked:** what to do next; start this log; how to check what `ModelVersions.OriginalPublishDate` means; help writing the DuckDB queries (before/same/after comparison, time-of-day distribution); write up the findings and organize notebook 01.
- **Used:** the queries, after the explanation of `strptime`/`strftime`/`date_diff`/`FILTER`. I ran them myself. Claude suggested the interpretation (outside release date, not made-public), and the results back it: 0 rows after creation, 276 before. The decision (time = `CreationDate`, keep `OriginalPublishDate`) is mine. Claude wrote the notes and moved the notebook cells into a `ModelVersions` section.
- **Verified:** the numbers in the notes are copied from my query outputs. *(fill in: re-ran the notebook after the reorganization?)*

## 3-4/12/26: Submissions (Claude Code)
- **Asked:** interpret my `ScoreDate` vs `SubmissionDate` query and the `describe`/NULL counts; which columns are known at submission time; organize the notebook and notes.
- **Used:** the column-by-column rule 3 framing and the list of follow-up queries. I wrote and ran the queries. No decisions made yet.
- **Problem:** I pasted a truncated `describe` output (missing the private-score columns), and Claude concluded the table had no private scores. It caught this when reading the saved notebook output and corrected it. Lesson: check the full output, and Claude should check claims against the notebook when it can.
- **Verified:** numbers copied from my query outputs; the column list checked against the saved `describe` output.
