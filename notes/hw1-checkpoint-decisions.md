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
