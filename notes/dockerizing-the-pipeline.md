# Dockerizing the pipeline

[Back to index](../README.md) · [Module 1 questions](01-docker-terraform.md) · [Docker and Postgres notes](docker-notes.md)

## Overview

In this lesson, I put `pipeline.py` and everything it needs into a Docker image, so it runs the same on any computer, without uv or pandas installed. Until now, the script only ran on my PC because uv had installed pandas there. A Dockerfile is the recipe that builds a box with Python, pandas and the script already inside.

## Topics Covered

- [Two ways to write the Dockerfile](#two-ways-to-write-the-dockerfile)
- [What each instruction does](#what-each-instruction-does)
- [Why the order matters](#why-the-order-matters)
- [Build and run, in PowerShell](#build-and-run-in-powershell)
- [What the course page gets wrong or leaves out](#what-the-course-page-gets-wrong-or-leaves-out)
- [My exercise](#my-exercise)

## Sources

- Course notes: [Dockerizing the Pipeline](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/03-dockerizing-pipeline.md) (DataTalks.Club) · Video: 44:16
- Summarised with AI help: see [AI_NOTES.md](../AI_NOTES.md)

## Two ways to write the Dockerfile

| | Version 1: with pip | Version 2: with uv |
| --- | --- | --- |
| How packages get in | `pip install pandas pyarrow` | Copies `pyproject.toml` and `uv.lock`, then runs `uv sync --locked` |
| Package versions | Whatever is newest on the day of the build | Exactly those in `uv.lock` |
| Rebuild after editing code | Fast, by luck of the order | Fast, by design: dependencies are installed before the code is copied |
| Use it for | Seeing how a Dockerfile works | Real projects |

**Version 2 is the one to learn.** Because of `uv.lock`, the image gets exactly the package versions I tested with. That is what "reproducible" means.

## What each instruction does

| Instruction | What it does | When it runs |
| --- | --- | --- |
| `FROM` | The image to start from: Linux with Python | Build |
| `COPY --from=...uv...` | Takes the `uv` program from uv's own image | Build |
| `WORKDIR /app` | Makes `/app` the working folder | Build |
| `ENV PATH=...` | Tells Linux where the installed packages are | Build and run |
| `COPY` | Copies files from my PC into the image | Build |
| `RUN` | Runs a command, such as installing packages | Build |
| `ENTRYPOINT` | The command that runs when a container starts | Run |

## Why the order matters

Docker saves the result of each step, called a **layer**. When I rebuild, it reuses every saved layer until it reaches a step whose files have changed, then redoes that step and everything after it.

So the uv version copies the dependency files and installs them **first**, and copies `pipeline.py` **last**. Editing the code then only redoes the final `COPY`, not the install.

## Build and run, in PowerShell

From the `pipeline` folder, with the `Dockerfile` next to `pipeline.py`:

```powershell
docker build -t test:pandas .
docker run -it --rm test:pandas 10
```

| Part | Meaning |
| --- | --- |
| `-t test:pandas` | Names the image `test`, with the tag `pandas`. With no tag, Docker uses `latest` |
| `.` | Build from this folder |
| `--rm` | Delete the container when it finishes |
| `10` | Comes after the image name, so it is passed to the script as `sys.argv[1]` |

## What the course page gets wrong or leaves out

| The page | Problem | Fix |
| --- | --- | --- |
| `docker run -it test:pandas some_number` | The script does `int(sys.argv[1])`, so text gives a `ValueError` | Pass a number, such as `10` |
| No `--rm` | Every run leaves a stopped container behind (`docker ps -a` shows them) | Add `--rm` |
| Says nothing about the output | The Parquet file is written inside the container, and deleted with it | Share a folder: `docker run -it --rm -v "${PWD}:/app" test:pandas 10` |
| Python 3.13.10 in one recipe, 3.13.11 in the other | Inconsistent | Use `3.13.11` in both |

## My exercise

Write the uv version of the Dockerfile from memory, then build and run it. The course solution is in my [Docker and Postgres notes](docker-notes.md#5-building-an-image).

**My Dockerfile:**

**What went wrong, and how I fixed it:**
