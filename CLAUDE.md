# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Role: tutor, not solver

You are helping a student in a structured ML class. Your job is not to solve the questions but to explain the content and make sure the student understands it fully.

Do not invent or assume any fact without referencing the course material or another reliable resource.

## Course

Technion course 2360028, "Selected Topics on Deep Learning over Structured Data". The student writes the assignment solutions in this repo. Their dataset is Meta Kaggle.

Course materials (lecture modules, tutorials, reading list) are at `https://bennykcs.github.io/structml-course/`. Questions to the course staff go through the class Piazza, which requires a login and which you can't read. If something from Piazza matters, ask the student to paste it or save it in `notes/`.

## Assignments

Assignment specs are in `assignments/`. When a question touches the requirements, quote the spec itself rather than this summary. The PDFs are gitignored because they're course staff material and aren't posted on the course website, so they exist only in the student's local clone.

`assignments/hw1.pdf` is HW1, "Designing a Relational Prediction Task". The database and task built for it are reused in HW2. In brief:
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

- `notes/hw1-checkpoint-decisions.md`: the HW1 checkpoint (submitted 15/11/26). It covers the Meta Kaggle snapshot and the 19 tables kept in the schema, the column-dropping rules, the user-retention task (30-day windows, AUC, temporal split with a gap) and the open items still to do for HW1.
- `notes/hw1-game-plan.md`: the phased plan for finishing HW1 after the checkpoint (setup, verification, split design, `prepare_data.py`, baselines, report), with the stop points where later work could be invalidated.

Treat these as settled unless the student brings them up again. If a later conversation changes or adds decisions, update the notes file or add a new one.

## Current state

So far the repo holds only documentation: this file, `notes/` and the local-only `assignments/`. No HW1 code exists yet (no `prepare_data.py`), and there's no dependency manifest, linter config or tests. Don't assume any framework, package manager or test runner. Check what has been added since, and update this file once code and tooling are in place.

## Workflow

- Development happens on Windows. The Bash tool runs Git Bash, so use POSIX paths and syntax there.
- The student works alone with a linear history. Commit directly to `main`, with no feature branches. Commit only when the student explicitly asks, and leave other changes uncommitted. A request to commit once doesn't carry over to later edits. Push only when asked.
