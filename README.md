# Meta-Kaggle
Assignments solutions for Technion 2360028 (Selected Topics on Deep Learning over Structured Data)

## Setup

The Python environment is managed with [uv](https://docs.astral.sh/uv/):

```
uv sync
```

## Data

Source: [Meta Kaggle](https://www.kaggle.com/datasets/kaggle/meta-kaggle), published by Kaggle under the Apache 2.0 license. Kaggle regenerates it daily and only the latest version can be downloaded, so this project uses a **frozen copy downloaded on 2/12/2026**. The graders get that copy with the submission.

The command used to download it (with Kaggle API credentials in `~/.kaggle/kaggle.json`):

```
uvx kaggle datasets download kaggle/meta-kaggle -p data
```

This saves the zip as `data/meta-kaggle.zip`. The zip is the frozen copy that gets shared. Extract it into `data/raw/`, which is the `--raw_dir` for `prepare_data.py`.

`uvx` runs the Kaggle CLI in a temporary environment, so it isn't a project dependency. `data/` is gitignored. Running this command later downloads a newer version, which won't match the results reported here.
