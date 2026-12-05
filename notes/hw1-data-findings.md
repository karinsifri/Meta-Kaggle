# HW1 data findings (Phase 1, from the 2/12/2026 snapshot)

Facts checked directly against `data/raw/`. Add to this file as more tables are checked.

## Reading the CSVs with DuckDB
- DuckDB infers column types by sniffing a sample of rows (default: the first 20,480). It falls back to `VARCHAR` when nothing fits, including when every sampled value is NULL.
- Consequence for `prepare_data.py`: **declare types explicitly** (`read_csv(..., types={...})`) and parse timestamps explicitly. Don't rely on sniffing.

## ForumMessages
Inferred types (`DESCRIBE`): `Id`, `ForumTopicId`, `PostUserId`, `Medal` BIGINT; `PostDate`, `ReplyToForumMessageId`, `Message`, `RawMarkdown` VARCHAR; `MedalAwardDate` DATE.

- **`PostDate` is text in `MM/DD/YYYY HH:MM:SS` format** (US, month first). DuckDB won't parse it because it isn't ISO. Month-first was deduced from rows in `Id` order (`04/05 21:59` -> `04/06 01:13` -> `04/07`). Parse it with `strptime(PostDate, '%m/%d/%Y %H:%M:%S')`. Comparing the raw strings gives a wrong `max()` (`'12/31/2010' > '01/01/2026'`).
  - TODO: confirm month-first on the whole column (the first field is never above 12).
- **`ReplyToForumMessageId` is a self-referencing FK** (message -> message it replies to). It's NULL for 1,338,670 messages that aren't replies. It was sniffed as VARCHAR, most likely because every sampled value was NULL, so cast it to BIGINT explicitly.
  - TODO: check whether the checkpoint schema includes this edge. It adds a message->message relation to the schema graph.
- `Message` and `RawMarkdown` are both text. They count toward the staff's text-column condition (see `hw1-checkpoint-feedback.md`). Decide whether to keep one or both; they're large.
- **Medal leakage example for the report:** messages from 2011 have `MedalAwardDate = 2016-07-15`. Medals were most likely awarded retroactively when the medal system was introduced, so this information didn't exist at posting time. It's a concrete reason the checkpoint rules drop `Medal`/`MedalAwardDate`.

## Snapshot end and timezone
- `max(PostDate)` = **2026-12-02 15:09:36**.
- The download started at 15:06 PST (23:06 UTC), going by when `data/` was created on the student's PC (UTC-8). If `PostDate` were Pacific time, the newest message would be later than the download, which is impossible. So **timestamps are consistent with UTC**. Meta Kaggle's documentation doesn't state a timezone, so report this as an inference.
- The file times inside the zip suggest the CSVs were written around 21:46 UTC and the zip around 22:37 UTC. This is an inference about how zip timestamps were stored, not documented.
- The last day is partial, so **treat the data as complete only through 2026-12-01**. No label window may end after that.
- TODO: newest timestamp for each of the 19 tables (the end may differ per table). `Teams` has no time column of its own (derived from `TeamMemberships.RequestDate`), and `Forums` is static.

## ModelVersions (checked 3/12/26)
Inferred types: `Id`, `ModelId`, `CreatorUserId` BIGINT; `Title`, `Subtitle`, `ModelCard`, `CreationDate` VARCHAR; `OriginalPublishDate` DATE.
- `CreationDate` is text in `MM/DD/YYYY HH:MM:SS` (parse with `US_TS`). It has 0 NULLs in 46,962 rows.
- **`OriginalPublishDate` is NULL in 46,648 rows (99.3%).** Only 314 rows have it.
- **It's an outside release date, not a Kaggle "made public" date.** Compared with `CreationDate::DATE`: 276 are before (median gap 820.5 days, max 862), 38 are on the same day, and **0 are after**.
- The median and max gaps are close together, which suggests one batch of older models uploaded ~2.3 years after release. Not verified: group the 276 by creation date to check.
- Round creation times are negligible. `00:00:00` is the most common time of day but covers only 9 rows (8 of them with a publish date). Other top times have 5-6 rows, from versions uploaded within the same second.
- Decision: see "Time handling and public visibility" in `hw1-checkpoint-decisions.md`.

## Submissions (in progress, 3-4/12/26)
Inferred types: `Id`, `SubmittedUserId`, `TeamId` BIGINT; `SourceKernelVersionId` VARCHAR (most likely mostly NULL in the sniffed sample, so declare it BIGINT); `SubmissionDate`, `ScoreDate` DATE; `IsAfterDeadline`, `IsSelected` BOOLEAN; `PublicScoreLeaderboardDisplay`, `PublicScoreFullPrecision`, `PrivateScoreLeaderboardDisplay`, `PrivateScoreFullPrecision` DOUBLE.
- 19,898,727 rows. **`SubmissionDate` has 0 NULLs**, and `ScoreDate` is NULL in 598,412 (3.0%). Why it's NULL (e.g. failed submissions) isn't checked.
- `ScoreDate` vs `SubmissionDate` (rows with a score date): **90.5% same day**, **9.1% after** (median 10 days, max 1,948), **0.45% before** (86,778 rows, median 4, max 20). "Scored before submitted" can't happen if the names are literal, so one of the columns means something else for those rows.
- Leaning (not yet decided): time column = `SubmissionDate`.
- Open, applying rule 3 (is the value known at `SubmissionDate`?):
  - `ScoreDate`: breaks rule 3 in 9.1% of rows.
  - Public scores: known only at `ScoreDate`; may have been overwritten by re-scoring.
  - **Private scores**: normally revealed at competition end, so a likely leakage source.
  - `IsSelected`: possibly the final selection, set later (unverified).
  - `SourceKernelVersionId`: can point to a `KernelVersions` row whose (public-date) time is later than the submission.
- Next queries: relation x `IsAfterDeadline`; late `ScoreDate` vs competition `DeadlineDate` (via `TeamId` -> `Teams`); `SELECT *` on 10 "before" rows.

## Kernels without `MadePublicDate` (investigated 2/12/26)
24,107 of 2,069,340 notebooks have no `MadePublicDate`.
- **186 have no `CreationDate` either.** These are empty shells: no current or first version, 0 views/comments/votes, slugs like `notebookda31d416db`, `meow1-1`, `demo1`. Dropping them is easy to justify.
- **The other 23,921 come from one period with sharp edges.** By creation month the NULL share is 0% until June 2018, 0.7% in July 2018, ~34% in Aug-Oct 2018, 15-27% until Oct 2019, 9.9% in Nov 2019, and 0% from Dec 2019 on.
- **They're auto-generated starter notebooks.** Within 2018-2019, 98.5% of the NULL rows have slugs `starter-<dataset>-<hash>`, against 2.0% of the notebooks with a date.
- **One account made 87% of them.** User **2080166 = `kerneler` / "Kaggle Kerneler"** (registered 2018-07-19, matching when the NULLs start) has 20,773 of the 23,921. The next authors have 105 (user 9028, which looks like a course/exercise account), 54, 47... "Kaggle Kerneler" is also listed as a collaborator on the Meta Kaggle dataset page.
- These are real public notebooks (they have versions and thousands of views), but they aren't human activity.

### Open decisions
1. NULL-`MadePublicDate` rows: drop them, or time them by `CreationDate`. Note that `EvaluationDate` is NOT a usable fallback, since it can be years after creation (looks like the last run).
2. Bot/system accounts in the task population: should `kerneler` and other system accounts (e.g. "Kaggle Team Bot" from the dataset's collaborators) be excluded from the retention entities, and how to identify them? `Users.PerformanceTier` is 5 for `kerneler`; whether 5 means staff/system is unverified, and it's a snapshot column (fine for filtering only if justified).
3. The 2,337 `starter-` notebooks that do have a `MadePublicDate` (same period): check whether they're also from `kerneler`.
