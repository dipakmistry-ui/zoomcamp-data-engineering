# Docker and Postgres notes

[Back to index](../README.md) · [Module 1 questions](README.md)

## Overview

Reference notes for the Docker half of Module 1, in the order of the [workshop video](https://www.youtube.com/watch?v=lP8xXebHmuE). They go from a first container to a Python script that loads 1.4 million taxi trips into Postgres, run with Docker Compose. Commands are in PowerShell.

**How to read it:** "PowerShell" blocks run on my laptop. "Inside the container" blocks are Linux commands. "Course solution" sections stay closed until I have tried my own version.

## Topics Covered

- [What Docker is](#1-what-docker-is)
- [Images and containers](#2-images-and-containers)
- [Volumes](#3-volumes)
- [Python environments with uv](#4-python-environments-with-uv)
- [Building an image](#5-building-an-image)
- [Postgres in Docker](#6-postgres-in-docker)
- [Loading the taxi data](#7-loading-the-taxi-data)
- [Networks and pgAdmin](#8-networks-and-pgadmin)
- [Running the load in Docker](#9-running-the-load-in-docker)
- [Docker Compose](#10-docker-compose)
- [SQL refresher](#11-sql-refresher)
- [Troubleshooting](#12-troubleshooting)
- [Cleaning up](#13-cleaning-up)
- [Changes from the course](#14-changes-from-the-course)

## Sources

- Explanations and code adapted from the [Data Engineering Zoomcamp 2026 notes](https://github.com/DataTalksClub/data-engineering-zoomcamp/tree/main/cohorts/2026/01-docker-terraform/docker-sql) by DataTalks.Club. Commands are changed to PowerShell.
- Picture pages by **Qa_insights** (Instagram), cropped from screenshots.
- Merged and corrected with AI help: see [AI_NOTES.md](../AI_NOTES.md).

## 1. What Docker is

*Course notes: [Introduction to Docker](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/01-introduction.md) · Video: 09:33*

<img src="images/docker/01-overview.png" width="420" alt="Docker notes page 1: topics covered and a short definition of Docker">
<img src="images/docker/02-what-is-docker.png" width="420" alt="Docker notes page 2: why Docker is used, and Docker compared with virtual machines">

Docker packages a program with everything it needs, so it runs the same way on a laptop and in the cloud.

A virtual machine carries a whole operating system. A container shares the host's kernel, so it is smaller and starts faster, but is less isolated. On Windows, Docker Desktop runs Linux containers inside WSL 2.

| Why it helps | Data engineering example |
| --- | --- |
| Same setup everywhere | The load job behaves the same on my laptop and in the cloud |
| Nothing to install | Postgres runs without a Postgres install |
| Isolated | Two jobs can use different Python versions |

**Who does what**

<img src="images/docker/03-architecture.png" width="420" alt="Docker notes page 3: client, daemon, engine and registry">

| Part | Job |
| --- | --- |
| Client (`docker`) | Takes the command I type |
| Daemon (`dockerd`) | Builds images and runs containers |
| Registry (Docker Hub) | Stores images to download |

> **Correction to the page:** it draws the daemon and the engine as separate steps. The daemon is part of Docker Engine.

<details>
<summary>Short summary (screenshot of an AI answer)</summary>

<img src="images/docker/11-summary.png" width="360" alt="AI-written summary of Docker, images, containers and Docker Hub">

> **Correction:** it says containers run the same everywhere *because* they share the host kernel. Sharing the kernel makes them light. They run the same because the image carries its own dependencies.

</details>

## 2. Images and containers

*Course notes: [Introduction to Docker](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/01-introduction.md) · Video: 12:12*

<img src="images/docker/04-image-vs-container.png" width="420" alt="Docker notes page 4: Docker images compared with containers">

- **Dockerfile:** the recipe.
- **Image:** the finished, read-only result.
- **Container:** one copy of the image in use. One image can start many.

**PowerShell**
```powershell
docker --version
docker run hello-world
docker run -it --rm ubuntu
```

`-it` gives me a terminal inside the container. `--rm` deletes the container when I leave.

**Inside the container**, install Python:
```bash
apt update && apt install python3
python3 -V
```

Type `exit`, start it again, and Python is gone. Each `docker run` makes a **new** container from the unchanged image. This is what "stateless" means.

**PowerShell:** start from an image that already has Python, and open bash instead of the Python prompt:
```powershell
docker run -it --rm --entrypoint=bash python:3.13.11-slim
```

<img src="images/docker/06-commands.png" width="420" alt="Docker notes page 6: thirteen common Docker commands">

| I want to | Command |
| --- | --- |
| See running containers | `docker ps` |
| See all containers | `docker ps -a` |
| List images | `docker images` |
| Read a container's output | `docker logs <id>` |
| Open a shell inside one | `docker exec -it <id> bash` (or `sh`) |
| Stop one | `docker stop <id>` |
| Delete stopped containers | `docker container prune` |

> **Correction to page 4:** a container can be stopped as well as running. Stopping it keeps its files; **removing** it loses them.

## 3. Volumes

*Course notes: [Introduction to Docker](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/01-introduction.md) · Video: 20:46*

<img src="images/docker/07-volumes-networks.png" width="420" alt="Docker notes page 7: volumes, networks, ports and environment variables">

| Type | Example | Use it for |
| --- | --- | --- |
| Named volume | `-v ny_taxi_postgres_data:/var/lib/postgresql` | Database files; Docker looks after them |
| Bind mount | `-v "${PWD}/test:/app/test"` | Sharing a folder from my laptop |

The left of the colon is my side; the right is inside the container.

**PowerShell:** make some files to share:
```powershell
mkdir test
cd test
New-Item file1.txt, file2.txt, file3.txt
"Hello from host" | Set-Content file1.txt
cd ..
```

**Exercise:** write `test/list_files.py`, which prints each file's name and contents.

<details>
<summary>Course solution: list_files.py</summary>

```python
from pathlib import Path

current_dir = Path.cwd()
current_file = Path(__file__).name

print(f"Files in {current_dir}:")

for filepath in current_dir.iterdir():
    if filepath.name == current_file:
        continue

    print(f"  - {filepath.name}")

    if filepath.is_file():
        content = filepath.read_text(encoding='utf-8')
        print(f"    Content: {content}")
```

</details>

**PowerShell:** share the folder with a container:
```powershell
docker run -it --rm -v "${PWD}/test:/app/test" --entrypoint=bash python:3.13.11-slim
```

**Inside the container**
```bash
cd /app/test
ls -la
cat file1.txt
python list_files.py
```

> **Windows:** don't use `echo "..." > file1.txt`. PowerShell 5.1 saves it as UTF-16, and the script fails reading it as UTF-8.

## 4. Python environments with uv

*Course notes: [Virtual Environments and Data Pipelines](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/02-virtual-environment.md) · Video: 28:01 and 38:17*


A **data pipeline** takes data in and puts data out. For example: read a CSV, clean it, load it into Postgres.

A **virtual environment** keeps one project's packages apart from every other project's. `uv` creates and manages it.

**PowerShell**
```powershell
mkdir pipeline
cd pipeline
uv init --python 3.13
uv add pandas pyarrow
uv run python -V
uv run python -c "import sys; print(sys.executable)"
```

| File | What it does |
| --- | --- |
| `pyproject.toml` | Lists the packages I asked for |
| `uv.lock` | Records the exact version of everything installed; commit it |
| `.python-version` | Says which Python to use |
| `.venv` | The installed packages; never commit it |

**Exercise:** write `pipeline.py`, which takes a day number, makes a small table and saves it as Parquet.

<details>
<summary>Course solution: pipeline.py</summary>

```python
import sys
import pandas as pd

print("arguments", sys.argv)

day = int(sys.argv[1])
print(f"Running pipeline for day {day}")

df = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
print(df.head())

df.to_parquet(f"output_day_{day}.parquet")
```

</details>

```powershell
uv run python pipeline.py 10
```

## 5. Building an image

*Course notes: [Dockerizing the Pipeline](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/03-dockerizing-pipeline.md) · Video: 44:16*

<img src="images/docker/05-dockerfile.png" width="420" alt="Docker notes page 5: Dockerfile instructions and the build process">

In this lesson, I put `pipeline.py` and everything it needs into an image, so it runs the same on any computer, without uv or pandas installed.

**Two ways to write the Dockerfile**

| | With pip | With uv |
| --- | --- | --- |
| How packages get in | `pip install pandas pyarrow` | Copies `pyproject.toml` and `uv.lock`, then runs `uv sync --locked` |
| Package versions | Whatever is newest on the day of the build | Exactly those in `uv.lock` |
| Rebuild after editing code | Fast, by luck of the order | Fast, by design: dependencies are installed before the code is copied |
| Use it for | Seeing how a Dockerfile works | Real projects |

The uv version is the one to learn. Because of `uv.lock`, the image gets exactly the package versions I tested with: that is what "reproducible" means.

| Instruction | What it does |
| --- | --- |
| `FROM` | Image to start from |
| `WORKDIR` | Folder to work in |
| `ENV` | Sets an environment variable |
| `COPY` | Copies files into the image |
| `RUN` | Runs a command while **building** |
| `CMD` | Default command when the container **starts**; easy to replace |
| `ENTRYPOINT` | Fixed command when the container starts; extra arguments are added to it |

**Exercise:** write a `Dockerfile` for `pipeline.py`.

<details>
<summary>Course solution 1: with pip</summary>

```dockerfile
FROM python:3.13.11-slim

RUN pip install pandas pyarrow

WORKDIR /app
COPY pipeline.py pipeline.py

ENTRYPOINT ["python", "pipeline.py"]
```

</details>

<details>
<summary>Course solution 2: with uv</summary>

```dockerfile
FROM python:3.13.11-slim

# take the uv program from its official image
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /app
ENV PATH="/app/.venv/bin:$PATH"

# dependency files first, so code changes don't reinstall packages
COPY pyproject.toml uv.lock .python-version ./
RUN uv sync --locked

COPY pipeline.py pipeline.py

ENTRYPOINT ["uv", "run", "python", "pipeline.py"]
```

</details>

**PowerShell**, from the folder with both files:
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

> **Why the order matters:** Docker saves each step as a **layer**, and reuses them until it reaches a step whose files changed, then redoes everything after it. So copy the dependency files and install first, and copy the code last. Page 5 does it the other way round, so any edit reinstalls every package.

**What the course page gets wrong or leaves out**

| The page | Problem | Fix |
| --- | --- | --- |
| `docker run -it test:pandas some_number` | The script does `int(sys.argv[1])`, so text gives a `ValueError` | Pass a number, such as `10` |
| No `--rm` | Every run leaves a stopped container behind | Add `--rm` |
| Says nothing about the output | The Parquet file is written inside the container, and deleted with it | Share a folder: `docker run -it --rm -v "${PWD}:/app" test:pandas 10` |
| Python 3.13.10 in one recipe, 3.13.11 in the other | Inconsistent | Use `3.13.11` in both |

## 6. Postgres in Docker

*Course notes: [Running PostgreSQL with Docker](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/04-postgres-docker.md) · Video: 56:30*

**PowerShell**, and leave it running:
```powershell
docker run -it --rm -e POSTGRES_USER=root -e POSTGRES_PASSWORD=root -e POSTGRES_DB=ny_taxi -v ny_taxi_postgres_data:/var/lib/postgresql -p 5432:5432 postgres:18
```

| Part | Meaning |
| --- | --- |
| `-e` | Passes in a setting: user, password, database name |
| `-v` | Keeps the data after the container is removed |
| `-p 5432:5432` | Laptop port : container port |

**PowerShell**, in a second terminal, inside `pipeline`:
```powershell
uv add sqlalchemy "psycopg[binary,pool]"
uv add --dev pgcli
uv run pgcli -h localhost -p 5432 -u root -d ny_taxi
```

The password is `root`. `--dev` marks a tool I need but the pipeline doesn't.

**In pgcli**
```sql
\dt
CREATE TABLE test (id INTEGER, name VARCHAR(50));
INSERT INTO test VALUES (1, 'Hello Docker');
SELECT * FROM test;
\q
```

> **Windows:** install `psycopg[binary]` before `pgcli`, or it may fail with "no pq wrapper available".

> **Passwords:** `root` is fine for practice on my laptop. Real passwords go in a `.env` file that Git ignores.

## 7. Loading the taxi data

*Course notes: [NY Taxi Dataset and Data Ingestion](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/05-data-ingestion.md) · Video: 1:17:01*
*Course notes: [Creating the Data Ingestion Script](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/06-ingestion-script.md) · Video: 1:36:50*

**PowerShell**
```powershell
uv add --dev jupyter
uv add tqdm click
uv run jupyter notebook
```

### Look at the data

```python
import pandas as pd

prefix = 'https://github.com/DataTalksClub/nyc-tlc-data/releases/download/yellow/'
url = prefix + 'yellow_tripdata_2021-01.csv.gz'

df = pd.read_csv(url, nrows=100)
df.head()
df.dtypes
df.shape
```

### Set the column types

A CSV does not store types, so pandas guesses. On the full file it warns that a column has mixed types. Naming the types avoids that.

```python
dtype = {
    "VendorID": "Int64",
    "passenger_count": "Int64",
    "trip_distance": "float64",
    "RatecodeID": "Int64",
    "store_and_fwd_flag": "string",
    "PULocationID": "Int64",
    "DOLocationID": "Int64",
    "payment_type": "Int64",
    "fare_amount": "float64",
    "extra": "float64",
    "mta_tax": "float64",
    "tip_amount": "float64",
    "tolls_amount": "float64",
    "improvement_surcharge": "float64",
    "total_amount": "float64",
    "congestion_surcharge": "float64"
}

parse_dates = ["tpep_pickup_datetime", "tpep_dropoff_datetime"]

df = pd.read_csv(url, nrows=100, dtype=dtype, parse_dates=parse_dates)
```

`Int64` with a capital I allows missing values. Lower-case `int64` does not.

### Connect and create the empty table

```python
from sqlalchemy import create_engine

engine = create_engine('postgresql+psycopg://root:root@localhost:5432/ny_taxi')

# show the table pandas would create
print(pd.io.sql.get_schema(df, name='yellow_taxi_data', con=engine))

# head(0) = the columns with no rows
df.head(0).to_sql(name='yellow_taxi_data', con=engine, if_exists='replace', index=False)
```

### Load in chunks

The file has 1,369,765 rows. Reading 100,000 at a time keeps memory use low.

```python
df_iter = pd.read_csv(
    url,
    dtype=dtype,
    parse_dates=parse_dates,
    iterator=True,
    chunksize=100000
)
```

**Exercise:** write the loop that loads every chunk, then turn it into a script with options.

Turning the notebook into a script:
```powershell
uv run jupyter nbconvert --to=script notebook.ipynb
Move-Item notebook.py ingest_data.py
```

<details>
<summary>Course solution: the loop</summary>

```python
from tqdm.auto import tqdm

first = True

for df_chunk in tqdm(df_iter):
    if first:
        df_chunk.head(0).to_sql(
            name='yellow_taxi_data', con=engine, if_exists='replace', index=False
        )
        first = False

    df_chunk.to_sql(
        name='yellow_taxi_data', con=engine, if_exists='append', index=False
    )
```

</details>

<details>
<summary>Course solution: ingest_data.py</summary>

```python
import click
import pandas as pd
from sqlalchemy import create_engine
from tqdm.auto import tqdm

dtype = {
    "VendorID": "Int64",
    "passenger_count": "Int64",
    "trip_distance": "float64",
    "RatecodeID": "Int64",
    "store_and_fwd_flag": "string",
    "PULocationID": "Int64",
    "DOLocationID": "Int64",
    "payment_type": "Int64",
    "fare_amount": "float64",
    "extra": "float64",
    "mta_tax": "float64",
    "tip_amount": "float64",
    "tolls_amount": "float64",
    "improvement_surcharge": "float64",
    "total_amount": "float64",
    "congestion_surcharge": "float64"
}

parse_dates = [
    "tpep_pickup_datetime",
    "tpep_dropoff_datetime"
]


@click.command()
@click.option('--pg-user', default='root', help='PostgreSQL user')
@click.option('--pg-pass', default='root', help='PostgreSQL password')
@click.option('--pg-host', default='localhost', help='PostgreSQL host')
@click.option('--pg-port', default=5432, type=int, help='PostgreSQL port')
@click.option('--pg-db', default='ny_taxi', help='PostgreSQL database name')
@click.option('--year', default=2021, type=int, help='Year of the data')
@click.option('--month', default=1, type=int, help='Month of the data')
@click.option('--target-table', default='yellow_taxi_data', help='Target table name')
@click.option('--chunksize', default=100000, type=int, help='Chunk size for reading CSV')
def run(pg_user, pg_pass, pg_host, pg_port, pg_db, year, month, target_table, chunksize):
    """Ingest NYC taxi data into PostgreSQL database."""
    prefix = 'https://github.com/DataTalksClub/nyc-tlc-data/releases/download/yellow'
    url = f'{prefix}/yellow_tripdata_{year}-{month:02d}.csv.gz'

    engine = create_engine(f'postgresql+psycopg://{pg_user}:{pg_pass}@{pg_host}:{pg_port}/{pg_db}')

    df_iter = pd.read_csv(
        url,
        dtype=dtype,
        parse_dates=parse_dates,
        iterator=True,
        chunksize=chunksize,
    )

    first = True

    for df_chunk in tqdm(df_iter):
        if first:
            df_chunk.head(0).to_sql(
                name=target_table,
                con=engine,
                if_exists='replace',
                index=False
            )
            first = False

        df_chunk.to_sql(
            name=target_table,
            con=engine,
            if_exists='append',
            index=False
        )

if __name__ == '__main__':
    run()
```

</details>

`click` turns each `@click.option` into a command-line option:
```powershell
uv run python ingest_data.py --target-table=yellow_taxi_trips
```

The other options keep their defaults (`--pg-host=localhost`, `--year=2021`, `--month=1` and so on).

**If it runs twice:** the first chunk replaces the table, so rows are not doubled. The cost is that loading a second month wipes the first.

### Load the zone names

The SQL section needs a `zones` table, which the course notes don't show how to load:
```python
zones_url = 'https://github.com/DataTalksClub/nyc-tlc-data/releases/download/misc/taxi_zone_lookup.csv'
pd.read_csv(zones_url).to_sql('zones', engine, if_exists='replace', index=False)
```

## 8. Networks and pgAdmin

*Course notes: [pgAdmin](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/07-pgadmin.md) · Video: 1:48:19*

pgAdmin is a web page for exploring Postgres. It runs in its own container, and inside a container `localhost` means **that container**. So the two need a shared network, where each is reached by its name.

**PowerShell:** stop the old Postgres container with Ctrl+C, then create the network:
```powershell
docker network create pg-network
```

Terminal 1, Postgres:
```powershell
docker run -it --rm -e POSTGRES_USER=root -e POSTGRES_PASSWORD=root -e POSTGRES_DB=ny_taxi -v ny_taxi_postgres_data:/var/lib/postgresql -p 5432:5432 --network=pg-network --name pgdatabase postgres:18
```

Terminal 2, pgAdmin:
```powershell
docker run -it --rm -e PGADMIN_DEFAULT_EMAIL="admin@admin.com" -e PGADMIN_DEFAULT_PASSWORD=root -v pgadmin_data:/var/lib/pgadmin -p 8085:80 --network=pg-network --name pgadmin dpage/pgadmin4
```

Then:
1. Open `http://localhost:8085` and log in with `admin@admin.com` and `root`.
2. Right-click **Servers** → **Register** → **Server**.
3. **General** tab: name it `Local Docker`.
4. **Connection** tab: host `pgdatabase`, port `5432`, username and password `root`.

| Connecting from | Host to use |
| --- | --- |
| My laptop (pgcli, Jupyter) | `localhost` |
| Another container (pgAdmin, the load job) | `pgdatabase` |

> **Correction to page 7:** names only work on a network I create, not on Docker's default bridge network.

## 9. Running the load in Docker

*Course notes: [Dockerizing the Ingestion Script](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/08-dockerizing-ingestion.md) · Video: 1:48:19*

**Exercise:** change the section 5 Dockerfile so it runs `ingest_data.py`.

<details>
<summary>Course solution: Dockerfile</summary>

```dockerfile
FROM python:3.13.11-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code
ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml .python-version uv.lock ./
RUN uv sync --locked

COPY ingest_data.py .

ENTRYPOINT ["python", "ingest_data.py"]
```

</details>

**PowerShell**
```powershell
docker build -t taxi_ingest:v001 .
docker run -it --rm --network=pg-network taxi_ingest:v001 --pg-host=pgdatabase --target-table=yellow_taxi_trips
```

Order matters: Docker's options go **before** the image name, the script's options **after** it.

## 10. Docker Compose

*Course notes: [Docker Compose](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/09-docker-compose.md) · Video: 1:59:39*

<img src="images/docker/08-compose.png" width="420" alt="Docker notes page 8: Docker Compose file and commands">

Compose replaces those long commands with one file. It also creates the network.

**Exercise:** write `docker-compose.yaml` for Postgres and pgAdmin.

<details>
<summary>Course solution: docker-compose.yaml</summary>

```yaml
services:
  pgdatabase:
    image: postgres:18
    environment:
      POSTGRES_USER: "root"
      POSTGRES_PASSWORD: "root"
      POSTGRES_DB: "ny_taxi"
    volumes:
      - ny_taxi_postgres_data:/var/lib/postgresql
    ports:
      - "5432:5432"

  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: "admin@admin.com"
      PGADMIN_DEFAULT_PASSWORD: "root"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    ports:
      - "8085:80"

volumes:
  ny_taxi_postgres_data:
  pgadmin_data:
```

</details>

**PowerShell:** stop the section 8 containers first, as they use the same ports.

| I want to | Command |
| --- | --- |
| Start everything in the background | `docker compose up -d` |
| See the logs | `docker compose logs` |
| Stop and remove the containers | `docker compose down` |
| Also **delete the data** | `docker compose down -v` |

Load the data into the Compose database. The network is named after the folder, so check it first:
```powershell
docker network ls
docker run -it --rm --network=pipeline_default taxi_ingest:v001 --pg-host=pgdatabase --target-table=yellow_taxi_trips
```

> **Why is the database empty?** Compose makes its own volumes, such as `pipeline_ny_taxi_postgres_data`. Data from the earlier `docker run` is in a different volume, so load the trips and zones again.

> **Corrections to page 8:** the command is `docker compose` with a space, the `version:` line is obsolete, MySQL 5.7 is no longer supported, and `restart` does not pick up edits (use `up -d`).

## 11. SQL refresher

*Course notes: [SQL Refresher](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/10-sql-refresher.md)*

Capitalised column names need double quotes in Postgres: `"PULocationID"`.

### Join trips to zone names

```sql
SELECT
    tpep_pickup_datetime,
    tpep_dropoff_datetime,
    total_amount,
    CONCAT(zpu."Borough", ' | ', zpu."Zone") AS "pickup_loc",
    CONCAT(zdo."Borough", ' | ', zdo."Zone") AS "dropoff_loc"
FROM
    yellow_taxi_trips t
JOIN
    zones zpu ON t."PULocationID" = zpu."LocationID"
JOIN
    zones zdo ON t."DOLocationID" = zdo."LocationID"
LIMIT 100;
```

`zones` is joined twice: once for pickup, once for drop-off. `JOIN` means `INNER JOIN`. The older style lists the tables with commas and puts the match in `WHERE`:

```sql
FROM yellow_taxi_trips t, zones zpu, zones zdo
WHERE t."PULocationID" = zpu."LocationID"
  AND t."DOLocationID" = zdo."LocationID"
```

### Check data quality

Trips with no location:
```sql
SELECT tpep_pickup_datetime, total_amount, "PULocationID", "DOLocationID"
FROM yellow_taxi_trips
WHERE "PULocationID" IS NULL
   OR "DOLocationID" IS NULL
LIMIT 100;
```

Trips whose location is not in `zones`:
```sql
SELECT tpep_pickup_datetime, total_amount, "PULocationID", "DOLocationID"
FROM yellow_taxi_trips
WHERE "DOLocationID" NOT IN (SELECT "LocationID" FROM zones)
   OR "PULocationID" NOT IN (SELECT "LocationID" FROM zones)
LIMIT 100;
```

### Outer joins

| Join | Keeps |
| --- | --- |
| `JOIN` | Only rows that match |
| `LEFT JOIN` | Every row on the left, matched or not |
| `RIGHT JOIN` | Every row on the right, matched or not |
| `FULL JOIN` | Every row from both |

To see the difference, the course deletes a zone and joins again:
```sql
DELETE FROM zones WHERE "LocationID" = 142;

SELECT
    tpep_pickup_datetime,
    total_amount,
    t."PULocationID",
    CONCAT(zpu."Borough", ' | ', zpu."Zone") AS "pickup_loc"
FROM
    yellow_taxi_trips t
LEFT JOIN
    zones zpu ON t."PULocationID" = zpu."LocationID"
WHERE
    t."PULocationID" = 142
LIMIT 100;
```

Change `LEFT JOIN` to `JOIN` and these trips disappear. Reload `zones` afterwards to put zone 142 back.

### Group and sort

Trips per day, busiest first:
```sql
SELECT
    CAST(tpep_dropoff_datetime AS DATE) AS "day",
    COUNT(1) AS "count",
    MAX(total_amount) AS "total_amount",
    MAX(passenger_count) AS "passenger_count"
FROM
    yellow_taxi_trips
GROUP BY
    CAST(tpep_dropoff_datetime AS DATE)
ORDER BY
    "count" DESC
LIMIT 100;
```

For date order, use `ORDER BY "day" ASC`.

By day and drop-off zone. `1, 2` means the first and second columns selected:
```sql
SELECT
    CAST(tpep_dropoff_datetime AS DATE) AS "day",
    "DOLocationID",
    COUNT(1) AS "count",
    MAX(total_amount) AS "total_amount",
    MAX(passenger_count) AS "passenger_count"
FROM
    yellow_taxi_trips
GROUP BY
    1, 2
ORDER BY
    "day" ASC,
    "DOLocationID" ASC
LIMIT 100;
```

## 12. Troubleshooting

<img src="images/docker/10-troubleshooting.png" width="420" alt="Docker notes page 10: common Docker problems and fixes">

1. `docker ps -a`: did it stop?
2. `docker logs <id>`: what did it say?
3. `docker inspect <id>`: are the ports, volumes and settings right?
4. Fix it, remove the container, and `docker run` again. Page 10 says `docker start`, but that reuses the old settings.

| Message | Likely cause | Fix |
| --- | --- | --- |
| `port is already allocated` | Another container, or Postgres on Windows, has the port | Stop it, or use `-p 5433:5432` |
| `container name is already in use` | An old container has that name | `docker rm <name>` |
| `could not translate host name "pgdatabase"` or `failed to resolve host` | Not on the same network | Check `--network` |
| `connection refused` from a container | Using `localhost` | Use `pgdatabase` |
| `No module named 'psycopg'` | Wrong database package | `uv add "psycopg[binary,pool]"` |
| `invalid literal for int()` | `pipeline.py` was given text | Give it a number |

### Docker in automated pipelines

<img src="images/docker/09-automation-testing.png" width="420" alt="Docker notes page 9: Docker in automated testing and CI/CD">

Page 9 is about browser testing. The same idea applies to data:

| Testing | Data pipeline |
| --- | --- |
| GitHub starts Jenkins | A push starts the CI/CD pipeline |
| Selenium tests run in a container | Data tests run in a container |
| Allure reports the results | Alerts report failed checks |

## 13. Cleaning up

*Course notes: [Cleanup](https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/01-docker-terraform/docker-sql/11-cleanup.md)*

**PowerShell**

| I want to remove | Command |
| --- | --- |
| Compose containers | `docker compose down` |
| Stopped containers | `docker container prune` |
| One image | `docker rmi taxi_ingest:v001` |
| All unused images | `docker image prune -a` |
| The network | `docker network rm pg-network` |
| **The taxi data** | `docker volume rm ny_taxi_postgres_data` |
| pgAdmin settings | `docker volume rm pgadmin_data` |
| Parquet files | `Remove-Item *.parquet` |
| The Python environment | `Remove-Item -Recurse -Force .venv` |

Check space first with `docker system df`.

> **Warning:** `docker system prune -a --volumes` clears stopped containers, unused images and networks, and unnamed volumes from **every** project, not just this one.

## 14. Changes from the course

| The course notes | Changed to | Why |
| --- | --- | --- |
| `OUTER JOIN` | `FULL JOIN` | `OUTER JOIN` alone is a syntax error in Postgres |
| `RIGHT JOIN` followed by `JOIN` | Left out | The second join drops the extra rows the first one kept |
| `pyproject.toml` lists `psycopg2-binary` | `psycopg[binary,pool]` | `ingest_data.py` uses the newer `psycopg` |
| `to_sql` with no `index` setting | `index=False` | Otherwise pandas adds an extra `index` column |
| `docker run ... test:pandas some_number` | `test:pandas 10` | The script needs a whole number |
| `uv run python` to start the load container | `python` | Matches the course's own Dockerfile |
| `docker-compose` | `docker compose` | The hyphenated version is retired |
| `docker volume prune` removes all unused volumes | `docker volume rm <name>` | It now skips named volumes |
| Python 3.9, 3.13.10 and 3.13.11 images | 3.13.11 | One version throughout |
| Bash commands | PowerShell | I work on Windows |
