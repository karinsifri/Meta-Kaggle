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
