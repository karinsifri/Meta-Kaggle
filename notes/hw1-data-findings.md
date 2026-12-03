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
