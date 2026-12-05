# HW1 game plan (written 2/12/26)

Plan for the rest of HW1 after the checkpoint. It's based on `docs/hw1.pdf` and `notes/hw1-checkpoint-decisions.md`. Schema and task are already settled, so this covers building, validating and writing up. The "Be able to explain" lines are things to understand yourself, since you're accountable for everything submitted.

## Phase 0: Setup
- **Freeze the snapshot.** Done: latest version downloaded 2/12/2026 into `data/raw/`, frozen, shared with graders (Kaggle keeps only the latest version). See `hw1-checkpoint-decisions.md`.
- **Get the course files.** Done: `docs/load_example.py` (gitignored). It reads `<out_dir>/manifest.yaml` and `tasks/<task>/manifest.yaml`; the exact manifest format is defined in relbench's `load.py`.
- **Set up the environment.** Done (2/12/26): uv project, Python 3.12, `pyproject.toml` + `uv.lock`. relbench 3.1.0 from PyPI has the `load_dataset(path)` that `load_example.py` uses.
- **Check the checkpoint feedback.** Done: approved conditionally, saved in `notes/hw1-checkpoint-feedback.md`.

## Phase 1: Close the open verification items
Each takes a short DuckDB query.

**Status (2/12/26):** in progress in `notebooks/01_timestamps.ipynb`. Done: time columns for the single-date tables, the `Kernels`/`KernelVersions` public-visibility decision, and the investigation of notebooks without `MadePublicDate` (the `kerneler` bot), and `ModelVersions` (3/12/26). In progress: `Submissions` (score columns and leakage; see `hw1-data-findings.md`). Next: the remaining `TIME_COLS` choices (`ForumTopics`, `Competitions`, `Datasets`, `DatasetTaskSubmissions`), `time_range()` + per-table summary (item 4), the open decisions in `hw1-data-findings.md` (NULL rows, bot accounts in the task population), then items 1-3 and 5.
1. Check that `TeamMemberships.RequestDate` <= that user's first submission for the team. That tells you whether using RequestDate as the time is valid.
2. Check the inferred FKs, e.g. `KernelVersions.ScriptId -> Kernels.Id`. Measure the share of orphan keys and decide whether to drop those rows or keep them.
3. Decide on `ScriptLanguageId` / `AcceleratorTypeId`: drop them or make them categorical.
4. Plot activity volume per month across the whole history, and find the newest timestamp per table, which is the real snapshot end. Phase 2 depends on both.
5. **Staff condition (see `hw1-checkpoint-feedback.md`):** after applying the dropping rules, list the surviving non-key columns per table by type. Confirm there are real numeric, categorical and text columns, not just IDs and dates.

Be able to explain: why a column like `CurrentRanking` leaks the future, and why `RequestDate` doesn't.

## Phase 2: Fix the time range and split (the core design decision)
- From the monthly volume plot, choose a start date. Early Kaggle years are sparse, so starting later also saves memory. Then choose `val_timestamp` and `test_timestamp`.
- Lay out the prediction times every 30 days, and keep the 30-day gap so that no label window crosses a split boundary.
- **Check the spec numbers:** >=10K target rows, >=1K rows each in val and test, and a minority class >=10% **in each split**. Check each split separately, because the churn rate may drift over time.
- **Run a quick triviality check now, before building anything big.** A single feature such as "days since last activity" might already give a very high AUC. If it does, the task fails the "not trivial" requirement, and it's much cheaper to find out here than after Phase 5.

Be able to explain: why the gap is 30 days and not 0, using the rows at t = val_timestamp - 15d as the example.

## Phase 3: `prepare_data.py` (the pipeline)
It must run as `python prepare_data.py --raw_dir <raw_dir> --out_dir <out_dir>`. Stages:
1. Load each CSV with DuckDB and **filter by time range early**, because memory is limited.
2. Apply the column-dropping rules from the checkpoint notes, and derive `Teams` time as the earliest `RequestDate` of its members.
3. Write one parquet file per table plus `manifest.yaml`. Each table needs a primary key, foreign keys and a time column.
4. Build the task table `(user_id, timestamp, label)`. Write a `manifest.yaml` and train/val/test parquet files into the task subdirectory.
5. **Acceptance test:** `load_example.py` loads the output without errors. Then generate the schema SVG from the yaml, using the method the spec links to.

Keep the rest of the code in modules, e.g. `src/` holding schema, task and baselines code. Only `prepare_data.py` is required at the top level.

## Phase 4: Baselines
1. **Historical majority per user.** There's a subtle leakage point here. At time t, which of the user's past target rows have labels you actually *know*? Hint: a label covers (t', t'+30]. If a user has no usable history, fall back to the global majority.
2. **XGBoost on the target table only.** The only inputs are the entity and the timestamp. Think about what XGBoost can learn from a raw user ID, and how you'll encode the timestamp. A weak result here is expected and fine.
3. **Join-aggregate features (DFS).**
   - *Manual:* counts per activity type over several windows before t, recency, account age, team and competition involvement, followers, and so on. Each one uses only rows with time < t.
   - *Automatic:* Featuretools `dfs` with **cutoff times** taken from the task table. This is the mechanism that prevents leakage, so make sure you understand it. Featuretools can be heavy on memory, so limit `max_depth`, limit the primitives, or sample train rows.
   - Report AUC on val and test for each baseline. Baseline 3 should beat 1 and 2. If it doesn't, investigate before writing.

## Phase 5: Analysis and report (<=5 pages + 2-page appendix)
| Report section | Comes from |
|---|---|
| Data + schema SVG + link | Checkpoint notes + Phase 3 |
| Dataset stats (rows/table, time span, column types) | A small stats script run on the output parquet files |
| Task + cutoff choices | Phase 2 |
| Label distribution per split | Phase 2 |
| Additional features | Phase 4.3 |
| Temporal leakage handling | Dropped snapshot columns, gap, cutoff times, baseline-1 subtlety, any kept "future-ish" columns (e.g. user profile fields) |
| Baseline results table | Phase 4 |
| Discussion + why relational structure helps | Your argument: retention depends on teams, competitions, followers and so on, not just the user's own row |
| Limitations | KernelVotes empty; only notebooks public at the snapshot are included |
| AI-tool use | Running log in `notes/ai-use-log.md` (start it now): what you asked, what you used, how you verified it |

## Order and stop points
Phase 0 -> 1 -> **2 (stop if the task looks trivial or unbalanced)** -> 3 (**stop until `load_example.py` passes**) -> 4 -> 5. The two stop points are where the remaining work could get invalidated.
