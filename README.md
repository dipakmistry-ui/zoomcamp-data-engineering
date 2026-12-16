# Data Engineering Zoomcamp: notes and exercises

My notes, code and homework from the [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) by DataTalks.Club. I am following the [2026 version of the course](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026), self-paced, on Windows with PowerShell.

I write the code myself and use AI to review it. See [AI_NOTES.md](AI_NOTES.md).

My own pipeline project: [gcp-data-pipeline](https://github.com/dipakmistry-ui/gcp-data-pipeline)

## How my tools fit together

```mermaid
flowchart LR
    subgraph PC["My Windows PC"]
        direction TB
        VSC["VS Code"] --> PS["PowerShell"]
        PS --> GIT["Git"]
        PS --> UV["uv + Python"]
        PS --> DD["Docker Desktop<br/>(runs on WSL 2)"]
        PS --> TF["Terraform"]
    end
    subgraph DOCKER["Linux containers"]
        direction TB
        UB["Ubuntu + Bash"]
        PG[("Postgres")]
        PGA["pgAdmin"]
        PGA -- queries --> PG
    end
    subgraph ONLINE["Online"]
        direction TB
        GH["GitHub"]
        GCP["Google Cloud"]
    end
    GIT -- push and pull --> GH
    DD -- runs --> DOCKER
    UV -- loads data into --> PG
    TF -- creates --> GCP
```

I type commands in **PowerShell**, inside **VS Code**. **Git** saves my work to **GitHub**. **uv** runs my Python scripts, which load data into **Postgres**. Postgres runs in a **Docker** container, a small **Linux** system that Docker Desktop runs through **WSL 2**. **Terraform** will create my resources on **Google Cloud**.

| Tool | What it does for me |
| --- | --- |
| [VS Code](reference/tools.md#vs-code) | Where I write code and notes, and run commands |
| [PowerShell](reference/tools.md#powershell) | The Windows shell I type commands into |
| [Git](reference/tools.md#git) and [GitHub](reference/tools.md#github) | Save every change, and keep it online |
| [Python](reference/tools.md#python), [uv](reference/tools.md#uv) and [pandas](reference/tools.md#pandas) | Write and run pipeline scripts, each project with its own packages |
| [Docker](reference/tools.md#docker) and [Docker Compose](reference/tools.md#docker-compose) | Run software in containers, the same anywhere |
| [WSL 2](reference/tools.md#wsl-2), [Ubuntu](reference/tools.md#ubuntu) and [Bash](reference/tools.md#bash) | The Linux side: where containers run, and how they are driven |
| [Postgres](reference/tools.md#postgres), [pgcli](reference/tools.md#pgcli) and [pgAdmin](reference/tools.md#pgadmin) | A database to load data into, and two ways to look at it |
| [Google Cloud](reference/tools.md#google-cloud), [gcloud](reference/tools.md#google-cloud-cli-gcloud) and [Terraform](reference/tools.md#terraform) | Where the pipeline will run, how I sign in, and how its resources are created from code |

More on each, and why it matters in data engineering: [The tools I use](reference/tools.md).

## Progress

| Module | Notes | Homework | Status |
| --- | --- | --- | --- |
| 1. Docker and Terraform | [Notes and code](01-docker-terraform/) | | In progress |
| 2. Workflow orchestration | | | Not started |
| Workshop 1. Ingestion with dlt | | | Not started |
| 3. Data warehouse (BigQuery) | | | Not started |
| 4. Analytics engineering (dbt) | | | Not started |

## Reference

Notes that aren't tied to one module:

- [The tools I use](reference/tools.md): what each tool is, and why it matters in data engineering
- [Docker interview questions](reference/docker-interview-questions.md): the 15 to know first, and mistakes in a popular question set
- [Module template](templates/module-template.md): the layout each module's notes start from

## How this repo is organised

```
├── README.md              this page
├── AI_NOTES.md            what AI helped with, and how I checked it
├── 01-docker-terraform/   Module 1: notes (README.md), reference notes, code
├── reference/             notes that cover more than one module
└── templates/             starting layouts for new pages
```

Each module has its own folder, holding its notes and code together. Opening a folder on GitHub shows its notes first.

## What I can do now

<!-- One line when you finish a module, linking to the code that proves it. -->

## Run the code

You need Git, Docker Desktop and [uv](https://docs.astral.sh/uv/).

<!-- Add the exact commands here once you have run them yourself. -->
