# Pipeline: a first data pipeline

A script that takes a day number, makes a small table with pandas and saves it as a Parquet file.
Part of Module 1 of the Data Engineering Zoomcamp ([course notes](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/02-virtual-environment.md)).

## Run it

    uv run python pipeline.py 10

## How it works

<!-- Explain each line in your own words. -->

## What I tested

| Command | Result | Why |
| --- | --- | --- |
| `python pipeline.py 10` | Prints the day | Works as expected |
| `python pipeline.py` | `IndexError: list index out of range` | No second item in `sys.argv` |
| `python pipeline.py ten` | `ValueError: invalid literal for int()` | `int()` can't turn `'ten'` into a number |

## Why a virtual environment

<!-- Why not install pandas for the whole PC? What do pyproject.toml and uv.lock do? -->

## What I'd do differently

<!-- For example: a clear message instead of an IndexError. -->

## Reference

- Course notes: [Virtual Environments and Data Pipelines](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/02-virtual-environment.md) (DataTalks.Club)
- My notes on the same topic, in PowerShell: [Python environments with uv](../docker-notes.md#4-python-environments-with-uv)
