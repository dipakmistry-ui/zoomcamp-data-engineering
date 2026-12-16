# Module 1: Docker and Terraform

[Back to index](../README.md) · [Reference notes](docker-notes.md) · [My code](pipeline/) · Started 9 December 2026

## Overview

In this module, I run software in Docker containers, load the NYC taxi data into Postgres with a Python script, connect the services with Docker Compose, and create Google Cloud resources with Terraform. This page holds my own answers; the reference notes are in [Docker and Postgres notes](docker-notes.md).

## Topics Covered

- Docker images and containers, and why containers are stateless
- Sharing files and keeping data with bind mounts and volumes
- Isolated Python environments with `uv`
- Building my own image with a Dockerfile
- Running Postgres in Docker and connecting with `pgcli`
- Loading the NYC taxi data into Postgres in chunks
- Docker networks, pgAdmin and Docker Compose
- Terraform's `init`, `plan`, `apply` and `destroy` workflow

## Sources

 [workshop video](https://www.youtube.com/watch?v=lP8xXebHmuE) · [course notes](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/01-docker-terraform)

## Summary

<!-- Write this last: three sentences on what you built and what you learned. -->

## Docker basics (12:12)

**What is the difference between an image and a container?**

**Why does a file I create in a container disappear next time?**

## Volumes (20:46)

**What does each side of the colon in `-v` mean?**

**What did my script do, and what did it print?**

## Python environments with uv (38:17)

**Why not install packages globally?**

**What do `pyproject.toml` and `uv.lock` each do?**

## Building an image (44:16)

Reference: [Building an image](docker-notes.md#5-building-an-image)

**What does each line of my Dockerfile do, and why is it in that order?**

Code:

## Postgres in Docker (56:30)

**What does `-p 5432:5432` do?**

**When would I use a named volume, and when a bind mount?**

## Loading the taxi data (1:17:01)

**Why load in chunks?**

**Why set column types instead of letting pandas guess?**

**What happens if I run the load twice?**

Code:

## Networks and Docker Compose (1:48:19)

**Why does `localhost` not work from one container to another?**

**What does Compose save me from doing by hand?**

Code:

## Terraform

**What do `init`, `plan`, `apply` and `destroy` each do?**

**What is the state file, and why must it stay out of Git?**

Code:

## Problems I hit

|Date|What went wrong|Cause|Fix|
|-|-|-|-|
| 2026-12-10|`git push` was rejected|GitHub had a commit my PC didn't|`git pull --rebase`, then `git push`|

## Decisions

|Date|I chose|Instead of|Because|
|-|-|-|-|
|||||

## Homework

<!-- Your SQL and commands, the answer, and one line on how you got it. -->

## Explain it without notes

* \[ ] Docker in one minute, to someone who does not code
* \[ ] How two containers talk to each other
* \[ ] Why infrastructure as code beats clicking in the console

