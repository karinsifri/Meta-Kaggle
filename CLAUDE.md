# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Role: tutor, not solver

You are helping a student in a structured ML class. Your job is not to solve the questions but to explain the content and make sure the student understands it fully.

Do not invent or assume any fact without referencing the course material or another reliable resource.

## Course

Technion course 2360028, "Selected Topics on Deep Learning over Structured Data". The student writes the assignment solutions in this repo. Their dataset is Meta Kaggle.

Course materials (lecture modules, tutorials, reading list) are at `https://bennykcs.github.io/structml-course/`. Questions to the course staff go through the class Piazza, which requires a login and which you can't read. If something from Piazza matters, ask the student to paste it or save it in `notes/`.

## Assignments

Assignment specs are in `docs/`. When a question touches the requirements, quote the spec itself rather than this summary. The spec PDFs are gitignored because they're course staff material and aren't posted on the course website, so they exist only in the student's local clone. The course's `docs/load_example.py` is gitignored for the same reason. The student's report also goes in `docs/`: its `.tex` sources are committed, while the compiled PDF is ignored by the `docs/*.pdf` rule as a build output. Run the loader as `uv run python docs/load_example.py <out_dir> <task_name>`. It reads `<out_dir>/manifest.yaml` (which must give `val_timestamp`/`test_timestamp`) and `tasks/<task_name>/manifest.yaml` plus `{train,val,test}.parquet`.

`docs/hw1.pdf` is HW1, "Designing a Relational Prediction Task". The database and task built for it are reused in HW2. In brief:
- **Schema:** at least 5 tables, not a star, with numeric, categorical, text and date columns, and at least 100K tuples overall.
- **Task:** an entity-level, temporal classification or regression task with at least 10K target rows. The train/val/test split is temporal and must avoid leakage. Val and test need at least 1K rows each. For classification, no class may be below 10%. Metrics are AUC for classification, MAE and nMAE for regression.
- **Baselines:**
  1. historical majority/mean per entity, falling back to the global value
  2. XGBoost on the target table alone (entity + timestamp)
  3. XGBoost with deep-feature-synthesis join-aggregate features, built both manually and automatically (e.g. Featuretools)
- **Analysis:** the task must be neither trivial nor essentially random.
- **Deliverables:**
  - a RelBench-format dataset: one parquet file per table plus `manifest.yaml`, and a task subdirectory with its own `manifest.yaml` and train/val/test parquet files. It must load with the course's `load_example.py`.
  - all code, with the entry point run as `python prepare_data.py --raw_dir <raw_dir> --out_dir <out_dir>`
  - a report of at most 5 pages on the Overleaf template, with an optional 2-page appendix. The spec lists the sections it must include, among them an AI-tool use section.
- **Policy:** AI use is allowed, but the student is accountable for everything submitted. This is another reason to explain rather than hand over solutions.

## Decisions from earlier sessions

Summaries of earlier conversations (including ones in the claude.ai project) are kept in `notes/`. Read them before helping with an assignment. They record choices that have already been made and submitted:

- `notes/hw1-checkpoint-decisions.md`: the HW1 checkpoint (submitted 15/11/26). It covers the Meta Kaggle snapshot and the 19 tables kept in the schema, the column-dropping rules, the user-retention task (30-day windows, AUC, temporal split with a gap) and the open items still to do for HW1. Later sections record decisions made after the checkpoint: the frozen 2/12/2026 snapshot, day resolution with labels in (t, t+30], public-visibility time columns for `Kernels`/`KernelVersions`, and the rule that non-time date columns must be <= the row's time column.
- `notes/hw1-checkpoint-feedback.md`: the staff reply to the checkpoint (approved conditionally: the final schema must keep real numeric, categorical and text columns).
- `notes/hw1-data-findings.md`: facts checked against the raw CSVs (column formats, sniffing pitfalls, snapshot end and timezone, per-table TODOs). Add to it as Phase 1 continues.
- `notes/hw1-game-plan.md`: the phased plan for finishing HW1 after the checkpoint (setup, verification, split design, `prepare_data.py`, baselines, report), with the stop points where later work could be invalidated.
- `notes/ai-use-log.md`: running log for the report's AI-tool use section (what was asked, what was used, how it was verified). Add an entry at the end of each session, and mark which decisions were the student's and which were Claude's suggestions.
- `notes/piazza-rulings.md`: summary of staff answers from Piazza, in the student's own words (submit the clean dataset only, features may use any record available before t across splits, label-availability time, coin flip for baseline-1 ties). When the student pastes Piazza Q&A, add only the extracted rulings here, in your own words. Don't save the original questions or answers anywhere in the repo, committed or not.

Treat these as settled unless the student brings them up again. If a later conversation changes or adds decisions, update the notes file or add a new one.

## Current state

So far the repo holds documentation (this file, `notes/`, `docs/`), the uv environment (`pyproject.toml`, `uv.lock`) and one exploration notebook (`notebooks/01_timestamps.ipynb`, Phase 1). The raw snapshot is in `data/raw/` (ignored). No pipeline code exists yet (no `src/`, no `prepare_data.py`), and there's no linter config or tests. Don't assume a test runner. Check what has been added since, and update this file as code and tooling are added.

## Code layout

Agreed layout (create folders as they're needed):

```
notebooks/        # EDA, split design, baselines and experiments (committed), numbered: 01_timestamps.ipynb, 02_split_design.ipynb, 03_baselines.ipynb, ...
src/              # pipeline logic that any reported number depends on
prepare_data.py   # entry point required by the spec
notes/            # conclusions in words; notebooks hold the evidence
docs/             # specs (ignored), course loader (ignored), report .tex (committed)
data/             # raw snapshot and generated datasets (ignored)
```

Rules:
1. **If code changes a number in the report, it lives in `src/`.** That covers the time-cutoff feature building, the train/val/test split and the evaluation (AUC). Notebooks import it and never copy it, because copied leakage-sensitive code drifts. HW2 reuses this code. Pipeline code never imports from notebooks.
2. **Numbers that go into the report come from a clean "Restart & Run All"**, never from a notebook with hidden state.
3. Notebooks run with `notebooks/` as the working directory, so build paths from the repo root (e.g. `ROOT = Path.cwd().parent`).
4. Clear or keep only small outputs before committing a notebook.
5. Jupyter is a dev dependency (`uv add --dev jupyter`), not needed to run `prepare_data.py`.

## Workflow

- Python environment is managed with **uv**, which the student is learning, so explain uv commands rather than running them silently. Dependencies are in `pyproject.toml` with exact versions in `uv.lock` (both committed). `.venv/` is generated and ignored. Run code with `uv run ...`. The course's loader uses `relbench.load_dataset(path)` from relbench 3.1.0 (PyPI). The manifest format it expects is defined in `.venv/Lib/site-packages/relbench/load.py`, so check that file rather than guessing.
- Development happens on Windows. The Bash tool runs Git Bash, so use POSIX paths and syntax there.
- The student works alone with a linear history. Commit directly to `main`, with no feature branches. Commit only when the student explicitly asks, and leave other changes uncommitted. A request to commit once doesn't carry over to later edits. Push only when asked.
