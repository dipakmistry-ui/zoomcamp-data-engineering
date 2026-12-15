# The tools I use

[Back to index](../README.md) · Started 15 December 2026

## Overview

What each tool in this course is, how I use it, and why it matters in data engineering. The [diagram on the front page](../README.md#how-my-tools-fit-together) shows how they connect.

## Topics Covered

- [My PC: Windows, PowerShell and VS Code](#my-pc-windows-powershell-and-vs-code)
- [Version control: Git and GitHub](#version-control-git-and-github)
- [Python: Python, uv, pandas and Jupyter](#python-python-uv-pandas-and-jupyter)
- [Containers: Docker, WSL 2, Ubuntu and Bash](#containers-docker-wsl-2-ubuntu-and-bash)
- [Databases: Postgres, pgcli and pgAdmin](#databases-postgres-pgcli-and-pgadmin)
- [Cloud: Google Cloud, gcloud and Terraform](#cloud-terraform-and-google-cloud)
- [Easy to mix up](#easy-to-mix-up)

## My PC: Windows, PowerShell and VS Code

### Windows
**What it is:** the operating system on my laptop.
**How I use it:** everything starts here. Docker Desktop, VS Code and Git all run on Windows.
**Why it matters:** most data engineering runs on Linux, not Windows. Docker and WSL 2 let me work the Linux way from a Windows laptop.

### PowerShell
**What it is:** Windows' shell, the program that reads the commands I type.
**How I use it:** to run Git, uv, Docker and my Python scripts. The prompt starts with `PS`.
**Why it matters:** the course videos use Bash, so I translate each command. Knowing both means I can work on either kind of machine.

**Where I use it:** a **terminal** is just a window that runs a shell. The Windows Terminal app and the terminal panel in VS Code both run the same PowerShell, so the commands are the same in either. The only differences:

| | Windows Terminal | VS Code terminal |
| --- | --- | --- |
| Starts in | My home folder, `C:\Users\Admin` | The folder open in VS Code |
| Best for | Quick commands | Working on a repo, next to the code |

To check which PowerShell version a terminal runs, type `$PSVersionTable.PSVersion`. Windows comes with version 5.1. The newer PowerShell 7 works much the same.

### VS Code
**What it is:** a free code editor from Microsoft. Not the same as Visual Studio, which is a larger, different program.
**How I use it:** to write code and notes, with a terminal built in at the bottom, so I can edit and run in one window.
**Why it matters:** it is the most common editor in data engineering, with extensions for Python, Docker, SQL, YAML and dbt.

## Version control: Git and GitHub

### Git
**What it is:** a program on my PC that records every change to my files as a **commit**.
**How I use it:** `git add`, `git commit` and `git push` at the end of each session, and `git pull` before I start.
**Why it matters:** pipelines are code. Git shows what changed, when and why, and lets me undo a bad change.

### GitHub
**What it is:** a website that stores Git repositories online.
**How I use it:** this repo, and my project repo, [gcp-data-pipeline](https://github.com/dipakmistry-ui/gcp-data-pipeline).
**Why it matters:** it is where teams review each other's code, and where GitHub Actions can test and deploy it automatically. It is also my portfolio.

## Python: Python, uv, pandas and Jupyter

### Python
**What it is:** a programming language, and the program that runs it.
**How I use it:** to write pipeline scripts, such as `pipeline.py`.
**Why it matters:** the main language of data engineering: for loading data, for Airflow, and for checking data quality.

### uv
**What it is:** a fast tool that creates a separate Python environment for each project and installs its packages.
**How I use it:** `uv init`, `uv add pandas`, then `uv run python pipeline.py`.
**Why it matters:** each project gets exactly the package versions it needs, recorded in `uv.lock`, so the code runs the same on another machine.

### pandas
**What it is:** a Python package for working with tables of data, called DataFrames.
**How I use it:** to read the taxi CSV, set column types, and write it to Postgres in chunks.
**Why it matters:** the everyday tool for small and medium data. Larger data needs Spark, which comes later in the course.

### Jupyter
**What it is:** notebooks that run Python one block at a time and show the result underneath.
**How I use it:** to explore new data before turning the code into a script.
**Why it matters:** good for exploring, but pipelines run as scripts, not notebooks.

## Containers: Docker, WSL 2, Ubuntu and Bash

### Docker
**What it is:** a tool that packages a program with everything it needs into a **container**, so it runs the same anywhere. Docker Desktop is the Windows app that runs it.
**How I use it:** to run Postgres and pgAdmin without installing them, and to package my own scripts with a Dockerfile.
**Why it matters:** it ends "it works on my machine". The same container runs on my laptop, in testing and in the cloud.

### Docker Compose
**What it is:** a file, `docker-compose.yaml`, that describes several containers so they start together.
**How I use it:** to start Postgres and pgAdmin with one command, `docker compose up -d`.
**Why it matters:** real pipelines have several parts. Compose runs them all locally, and Airflow is usually run this way.

### WSL 2
**What it is:** Windows Subsystem for Linux, a small Linux that runs inside Windows.
**How I use it:** I don't use it directly. Docker Desktop uses it to run Linux containers.
**Why it matters:** it is why a Windows laptop can run the same containers as a Linux server.

### Ubuntu
**What it is:** a popular, free version of Linux, an operating system like Windows.
**How I use it:** `docker run -it --rm ubuntu` gives me a small Ubuntu to try commands in.
**Why it matters:** most servers, cloud machines and container images run Linux.

### Bash
**What it is:** Linux's shell, the Linux equivalent of PowerShell. The prompt usually ends in `$` or `#`.
**How I use it:** inside containers, and when I read the course's commands.
**Why it matters:** Dockerfiles, CI pipelines and cloud machines all run Bash commands.

## Databases: Postgres, pgcli and pgAdmin

### Postgres
**What it is:** PostgreSQL, a free and widely used database.
**How I use it:** in a container, as the place the taxi data is loaded into.
**Why it matters:** many companies' source data lives in Postgres. In this course it also stands in for a data warehouse until BigQuery.

### pgcli
**What it is:** a command-line program for running SQL against Postgres, with auto-complete.
**How I use it:** `uv run pgcli -h localhost -u root -d ny_taxi` to check that my data loaded.
**Why it matters:** a quick way to check data without leaving the terminal.

### pgAdmin
**What it is:** a web page for browsing and querying Postgres.
**How I use it:** in its own container, connected to Postgres over a Docker network.
**Why it matters:** easier than the command line for exploring tables, and it taught me how containers find each other by name.

## Cloud: Terraform and Google Cloud

### Google Cloud
**What it is:** Google's cloud platform: computers, storage and databases that I rent by the minute or by the gigabyte, instead of buying.
**How I use it:** project `gcp-data-pipeline-517416`, on the free trial (£229 of credit until 12 March 2027), with a £20 budget alert that doesn't count the credit.
**Why it matters:** a pipeline is only useful when it runs somewhere other than my laptop. Google Cloud is one of the three big cloud platforms, with AWS and Azure.

The parts I will use:

| Service | What it does | In my project |
| --- | --- | --- |
| Project | A container for everything I create, with its own bill | `gcp-data-pipeline-517416` |
| Billing account and budgets | Pays for the project, and warns me about spend | Free trial, £20 alert |
| Cloud Storage | Stores files in **buckets**, like folders online | The raw JSON from the API |
| BigQuery | The data warehouse: tables I query with SQL | Raw and cleaned tables |
| IAM and service accounts | Who and what may do what. A **service account** is an account for a program, not a person | The permissions my pipeline runs with |
| Cloud Monitoring and Logging | Collects logs, and sends alerts | Stage 8: failed runs and stale data |
| Looker Studio | Free dashboards that read from BigQuery | The two charts |

**Costs to know:**

- BigQuery charges by the amount of data a query **scans**, not by the rows it returns. `SELECT *` reads every column, so name the columns you need. Its free tier gives 1 TiB of querying and 10 GiB of storage each month.
- Cloud Storage's free tier only covers three US regions. My data is a few kilobytes a day, so storing it in London costs pennies.
- **Location:** I choose one, such as London (`europe-west2`), for the bucket and the dataset. A BigQuery dataset's location can't be changed after it is created.

### Google Cloud CLI (gcloud)
**What it is:** a command-line tool for Google Cloud, installed on my PC.
**How I use it:** to sign in, so Terraform and my Python code can reach my project: `gcloud auth application-default login`.
**Why it matters:** the course shows downloading a key file for a service account. Signing in with gcloud means there's no key file to leak. If I do need a key, it stays outside the repo, and `.gitignore` blocks it.

### Terraform
**What it is:** a tool that creates cloud resources from text files: "infrastructure as code". I describe what I want, and Terraform works out what to create, change or delete.
**How I use it:** to create my Cloud Storage bucket and BigQuery dataset, from files in the `terraform` folder of my project.
**Why it matters:** the setup is written down, reviewed in Git like any code, and can be rebuilt or deleted with one command. Clicking in the console leaves no record.

| Term | Meaning |
| --- | --- |
| `.tf` files | The text files describing what I want, in Terraform's own language, HCL |
| Provider | A plug-in that talks to one platform. `google` talks to Google Cloud |
| Resource | One thing to create, such as a bucket |
| Variable | A value set once and reused, such as the project ID or region |
| State (`terraform.tfstate`) | Terraform's record of what it has created. It can hold secrets, so it never goes in Git |

The four commands, in order:

| Command | What it does |
| --- | --- |
| `terraform init` | Downloads the providers. Run once per folder |
| `terraform plan` | Shows what would change, without changing anything |
| `terraform apply` | Makes the changes, after I type `yes` |
| `terraform destroy` | Deletes everything Terraform created |

> **Habit:** always read the `plan` before an `apply`. A line starting with `-` means something will be deleted.

## Easy to mix up

| These | Difference |
| --- | --- |
| VS Code and Visual Studio | Two different Microsoft programs. I use VS Code |
| Git and GitHub | Git is the program on my PC; GitHub is the website |
| PowerShell and Bash | Shells for Windows and Linux; the commands differ |
| Terminal and shell | The terminal is the window; the shell (PowerShell or Bash) is the program inside it that runs my commands |
| Linux and Ubuntu | Ubuntu is one version of Linux |
| Docker image and container | The image is the master copy; a container is a copy in use |
| Python and uv | Python runs code; uv sets up the packages it needs |
| Google Cloud and gcloud | Google Cloud is the platform; gcloud is the command-line tool for it |
| Terraform `plan` and `apply` | `plan` only shows the changes; `apply` makes them |
| Postgres and pgAdmin | Postgres is the database; pgAdmin is a window onto it |
