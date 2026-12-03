# HW1 checkpoint: decisions (submitted 15/11/26)

## Dataset
Meta Kaggle (kaggle.com/kaggle/meta-kaggle), published by Kaggle, 41 CSV tables, 2010 to snapshot date, updated daily (use a fixed snapshot). KernelVotes.csv is empty in the snapshot.

## Schema (19 tables)
Users, UserFollowers, Organizations, UserOrganizations, Forums (static), ForumTopics, ForumMessages, Competitions, Teams, TeamMemberships, Submissions, Kernels, KernelVersions, Datasets, DatasetVersions, DatasetTasks, DatasetTaskSubmissions, Models, ModelVersions.

Dropped: tag tables + Tags, vote/reaction tables, Episodes/EpisodeAgents, Datasources, ModelVariations/ModelVariationVersions, kernel lookup and source tables, UserAchievements (one row per user per type = current-state snapshot, verified on a 500K sample).

Column rules: drop snapshot columns (Current*, Last*, Total*, Medal*, MedalAwardDate, final ranks, leaderboard submission FKs, WriteUpForumTopicId, PerformanceTier, AcceptedDate) and FKs to missing tables (CompetitionTypeId, DatasourceVersionId). ScriptLanguageId / AcceleratorTypeId: drop or convert to categorical (open).

Time columns: Teams = earliest RequestDate of its members (derived); TeamMemberships = RequestDate (99.9% filled). Only ~15% of teams have any submission, so submissions can't be used as team time.

## Task
User retention, binary classification, AUC. Prediction times every 30 days. Population: users active in the 30 days before t. Label: active in (t, t+30d].
"Active" = forum message, competition submission or dataset task submission, or creating a notebook/dataset/model or a new version of one (votes excluded).
Split: temporal, with a 30-day gap so label windows don't cross splits.

## Open items for HW1
- Verify that RequestDate <= the user's first submission for the team (meaning check); verify inferred FKs (e.g. KernelVersions.ScriptId -> Kernels).
- Pick the time range and split dates from row counts; check class balance >= 10%, >= 10K target rows, >= 1K val/test.
- Check the trivial-task risk (baseline AUC).
- Memory is limited on Kaggle: use DuckDB / chunked reads; filter by time range early in prepare_data.py.
- Limitations to report: notebook votes missing (KernelVotes empty); only notebooks public at the snapshot are included.

## Snapshot (decided 2/12/26, after the checkpoint)
- Kaggle keeps only the latest version of Meta Kaggle (dataset page: "Only the latest version of the dataset is accessible"), so the checkpoint-era data (14/11, explored in a Kaggle notebook) can't be re-downloaded.
- Decision: download the latest version on 2/12/2026 into `data/raw/` (gitignored) and freeze it. The graders get the frozen copy with the submission or through a cloud-storage link.
- The snapshot was taken mid-day, so its last day is partial. Phase 2 split dates and label windows must end before the snapshot time.
- Kept as a zip (`data/meta-kaggle.zip`, downloaded without `--unzip`), extracted to `data/raw/`.
- Dataset metadata (from the Kaggle page, 2/12/26): license **Apache 2.0**, which allows redistributing the copy (include the license notice). DOI 10.34740/kaggle/ds/9. Citation for the report:
  ```
  @misc{megan_risdal_timo_bozsolik_2022,
      title={Meta Kaggle},
      url={https://www.kaggle.com/ds/9},
      DOI={10.34740/KAGGLE/DS/9},
      publisher={Kaggle},
      author={Megan Risdal and Timo Bozsolik},
      year={2022}
  }
  ```
- The page gives no exact update time ("Updated 5 hours ago") and no temporal coverage. Find the snapshot's real end from the newest timestamps in the data (Phase 1).

### Open: how to deliver the frozen data to the graders
Sizes of the 2/12/26 download: `meta-kaggle.zip` is 15 GB; extracted, all 41 CSVs are 63 GB. The 19 tables in the schema are only 16.2 GB uncompressed. The biggest files are all dropped tables (EpisodeAgents 30 GB, UserAchievements 10.5 GB, Episodes 9 GB). Option: give the graders a trimmed zip with only the 19 used CSVs, which is much smaller, as long as `prepare_data.py` reads nothing else. Either way it's probably too big for the submission system. Ask on Piazza whether they want a cloud-storage link (and which kind) or something else. Decide before submitting.

## Time handling and public visibility (decided 2/12/26, after the checkpoint)
These refine the checkpoint's activity definition and time columns. Evidence: `notebooks/01_timestamps.ipynb` and `notes/hw1-data-findings.md`.

1. **Day resolution everywhere.** Timestamps are truncated to dates and the time of day is ignored. RelBench's `Table.upto(t)` keeps rows with `time_col <= t` (inclusive, `relbench/base/table.py`), so:
   - prediction time t means **the end of day t**: events dated <= t are visible as features;
   - the label window is **(t, t+30]**, starting the day after t, so each event counts in exactly one place (features or label);
   - the partial snapshot day 2/12/2026 is dropped, and the last full day is 1/12/2026.
2. **Only public activity counts, timed by when it became visible.** Kaggle's data contains only content that is public at the snapshot, and it records some items as public only after they were created. Timing them by creation would leave the last weeks before the snapshot (the test period) missing work that is still private, which biases the labels. So:
   - **`Kernels`**: time column = `MadePublicDate` (DATE). Checked: it's never before the creation date (0 cases), 62% are made public on the creation day, and 37% later (median 4 days). `CreationDate` is kept as a regular column.
   - **`KernelVersions`**: all versions are kept. Time column = **derived**: the later of the version's `CreationDate` (as a date) and its notebook's `MadePublicDate`. Of 19.8M versions, 35% were created before the notebook was public, 36% on the public day and 28% after. `CreationDate` is kept as a regular column, so the amount of pre-publication work isn't lost, manual features can use real creation recency, and (visible date - creation date) measures how long work was kept private.
   - In the report, "active" for notebooks means "published or updated something visible". State this explicitly.
   - Featuretools' windowed aggregates use the time column (the visible date), so its automatic recency features show a spike on the publish day, while manual features can use `CreationDate`. Mention this when comparing the manual and automatic baselines.
   - **Limitation:** Datasets and Models can also be private first, but have no made-public column, so they're timed by `CreationDate`. Check whether their last weeks look thinner.
   - **`ModelVersions`** (decided 3/12/26): time column = `CreationDate`. `ModelVersions.OriginalPublishDate` isn't a made-public column. It's an outside release date, 99.3% NULL and never after creation (see `hw1-data-findings.md`). It's kept as a regular column because it carries a signal (a re-upload of an older model) and satisfies rule 3. No baseline feature has to be built from it.
3. **Rule for every table: any date column other than the time column must be <= the row's time column**, so that its value is known when the row becomes visible. Columns that break this (e.g. `MedalAwardDate`, a deadline after the time column) are dropped or must be justified in the report's leakage section.

### Open: notebooks without `MadePublicDate`
24,107 of 2,069,340 notebooks have no `MadePublicDate` (186 have no date at all), covering 114,932 versions. Find a pattern (e.g. creation years) before deciding whether to keep them and how to time them.
