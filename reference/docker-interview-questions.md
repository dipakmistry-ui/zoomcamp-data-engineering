# Docker interview questions

[Back to index](../README.md) · [Docker notes](../01-docker-terraform/docker-notes.md) · [Module 1 questions](../01-docker-terraform/README.md)

## Overview

Interview practice for Docker, based on a 150-question set by **@abhi_techhub**, whose page images these are. Many of the 150 repeat each other, and some are about running large systems rather than building data pipelines, so this page starts with the 15 to know first. The answers, corrections and data engineering examples were drafted with AI help (see [AI_NOTES.md](../AI_NOTES.md)).

## Topics Covered

- [How to practise](#how-to-practise)
- [The 15 to know first](#the-15-to-know-first)
- [All the pages by topic](#all-the-pages-by-topic)
- [Mistakes in the pages](#mistakes-in-the-pages)
- [Words to know](#words-to-know)

## How to practise

1. Read a question and answer it **out loud** before opening the answer.
2. Keep it under a minute: what it is, why it matters, then an example.
3. Fill in **My example** with something I built or fixed.

## The 15 to know first

### 1. What is Docker, and why use it?

<details>
<summary>Answer</summary>

Docker packages a program with everything it needs into a container, so it runs the same way on my laptop, in testing and in the cloud. For a data pipeline, it means the job doesn't break because a server has a different Python or package version.

*Pages: Q1 to Q3, Q10*

</details>

**My example:**

### 2. How is a container different from a virtual machine?

<details>
<summary>Answer</summary>

A virtual machine runs a whole operating system. A container shares the host's kernel, so it is smaller and starts in seconds. The trade-off is weaker isolation.

*Pages: Q4*

</details>

**My example:**

### 3. What is the difference between an image and a container?

<details>
<summary>Answer</summary>

An image is the read-only master copy. A container is made from it and adds a thin layer I can write to. One image can make many containers.

*Pages: Q5, Q6, Q36*

</details>

**My example:**

### 4. What is the difference between `docker run` and `docker start`?

<details>
<summary>Answer</summary>

`run` makes a new container from an image. `start` restarts one that already exists, with the settings it was created with.

*Pages: Q30*

</details>

**My example:**

### 5. What happens to data when a container is removed?

<details>
<summary>Answer</summary>

Anything saved inside the container is lost. Data in a volume or bind mount survives, which is why a database needs one.

*Pages: Q71, Q77, Q119*

</details>

**My example:**

### 6. When would you use a volume, and when a bind mount?

<details>
<summary>Answer</summary>

A volume for database files, because Docker looks after it. A bind mount to share a folder from my computer, such as code I'm editing.

*Pages: Q74, Q116*

</details>

**My example:**

### 7. What is the difference between `RUN`, `CMD` and `ENTRYPOINT`?

<details>
<summary>Answer</summary>

`RUN` happens while the image is built. `CMD` and `ENTRYPOINT` happen when a container starts. `CMD` is a default that is easily replaced; `ENTRYPOINT` is the main program, and anything I add after the image name is passed to it.

*Pages: Q43 to Q45, Q51, Q53*

</details>

**My example:**

### 8. How does the build cache work, and how do you make builds faster?

<details>
<summary>Answer</summary>

Docker reuses each step until something changes, then redoes that step and everything after it. So I copy the dependency files and install first, then copy my code. Editing code no longer reinstalls the packages.

*Pages: Q31, Q32, Q39, Q59*

</details>

**My example:**

### 9. How do you make an image smaller?

<details>
<summary>Answer</summary>

Start from a slim base image, use a `.dockerignore`, and use a multi-stage build so build tools don't end up in the final image.

*Pages: Q40, Q57, Q60, Q143*

</details>

**My example:**

### 10. What is the difference between `COPY` and `ADD`?

<details>
<summary>Answer</summary>

Both copy files in. `ADD` can also download from a URL and unpack a local archive. I use `COPY` unless I need those, because it is more predictable.

*Pages: Q46, Q47, Q52*

</details>

**My example:**

### 11. How do containers talk to each other?

<details>
<summary>Answer</summary>

Put them on the same network that I created, and they find each other by name. Inside a container, `localhost` means that container, so the load job connects to `pgdatabase`, not `localhost`.

*Pages: Q68, Q69, Q106, Q127*

</details>

**My example:**

### 12. What does `-p 8080:80` do?

<details>
<summary>Answer</summary>

It connects port 8080 on my computer to port 80 in the container. `EXPOSE` only documents a port; it doesn't open it.

*Pages: Q67, Q109*

</details>

**My example:**

### 13. What is Docker Compose for?

<details>
<summary>Answer</summary>

It describes several containers in one file and starts them with one command. It creates their network too. I'd use it to run Postgres and pgAdmin together.

*Pages: Q81, Q84, Q121, Q126*

</details>

**My example:**

### 14. How do you handle passwords and keys?

<details>
<summary>Answer</summary>

Never in the Dockerfile or in Git. Locally I'd use a `.env` file that Git ignores. On Google Cloud I'd use Secret Manager.

*Pages: Q146*

</details>

**My example:**

### 15. A container won't start. What do you do?

<details>
<summary>Answer</summary>

`docker ps -a` to see whether it stopped, `docker logs` to see why, then `docker inspect` to check ports, volumes and settings. Then I fix it and make a new container.

*Pages: Q149*

</details>

**My example:**

## All the pages by topic

<details>
<summary>Cover</summary>

<img src="images/docker-interview/00-cover.png" width="520" alt="Docker interview questions, cover, by abhi_techhub">

</details>

### Basics and architecture

Know how the client, daemon and registry fit together. `containerd` and `runc` are the parts that actually run containers; recognising the names is enough.

<details>
<summary>Page 1: Q1 to Q10</summary>

<img src="images/docker-interview/01-fundamentals.png" width="520" alt="Docker interview questions, page 1: q1 to q10, by abhi_techhub">

</details>

<details>
<summary>Page 2: Q11 to Q20</summary>

<img src="images/docker-interview/02-architecture.png" width="520" alt="Docker interview questions, page 2: q11 to q20, by abhi_techhub">

</details>

### Commands

Know these without looking: `run`, `ps`, `ps -a`, `stop`, `rm`, `logs`, `exec`, `images`.

<details>
<summary>Page 3: Q21 to Q30</summary>

<img src="images/docker-interview/03-commands.png" width="520" alt="Docker interview questions, page 3: q21 to q30, by abhi_techhub">

</details>

### Images and registries

A registry stores images. Docker Hub is the public one. On Google Cloud it is **Artifact Registry**, so that is the one to mention for a GCP role.

<details>
<summary>Page 4: Q31 to Q40</summary>

<img src="images/docker-interview/04-images.png" width="520" alt="Docker interview questions, page 4: q31 to q40, by abhi_techhub">

</details>

<details>
<summary>Page 10: Q91 to Q100</summary>

<img src="images/docker-interview/10-registry.png" width="520" alt="Docker interview questions, page 10: q91 to q100, by abhi_techhub">

</details>

### Dockerfiles

Questions 7 to 10 above cover most of this. `ARG` is a setting for the build only; `ENV` is there when the container runs too.

<details>
<summary>Page 5: Q41 to Q50</summary>

<img src="images/docker-interview/05-dockerfile-basics.png" width="520" alt="Docker interview questions, page 5: q41 to q50, by abhi_techhub">

</details>

<details>
<summary>Page 6: Q51 to Q60</summary>

<img src="images/docker-interview/06-dockerfile-advanced.png" width="520" alt="Docker interview questions, page 6: q51 to q60, by abhi_techhub">

</details>

### Networking

`bridge` is the one to know. `overlay` connects several machines; `host`, `none` and `macvlan` rarely come up in data work.

<details>
<summary>Page 7: Q61 to Q70</summary>

<img src="images/docker-interview/07-networking.png" width="520" alt="Docker interview questions, page 7: q61 to q70, by abhi_techhub">

</details>

<details>
<summary>Page 11: Q101 to Q110</summary>

<img src="images/docker-interview/11-networking-2.png" width="520" alt="Docker interview questions, page 11: q101 to q110, by abhi_techhub">

</details>

### Storage

Know volumes and bind mounts. `tmpfs` is storage in memory that vanishes when the container stops.

To back up a volume in **PowerShell**:
```powershell
docker run --rm -v app_data:/data -v "${PWD}:/backup" alpine tar czf /backup/app_data.tar.gz -C /data .
```

For Postgres, use `pg_dump` instead: copying a database's files while it is running can give a broken backup.

<details>
<summary>Page 8: Q71 to Q80</summary>

<img src="images/docker-interview/08-storage.png" width="520" alt="Docker interview questions, page 8: q71 to q80, by abhi_techhub">

</details>

<details>
<summary>Page 12: Q111 to Q120</summary>

<img src="images/docker-interview/12-storage-2.png" width="520" alt="Docker interview questions, page 12: q111 to q120, by abhi_techhub">

</details>

### Docker Compose

<details>
<summary>Page 9: Q81 to Q90</summary>

<img src="images/docker-interview/09-compose.png" width="520" alt="Docker interview questions, page 9: q81 to q90, by abhi_techhub">

</details>

<details>
<summary>Page 13: Q121 to Q130</summary>

<img src="images/docker-interview/13-compose-2.png" width="520" alt="Docker interview questions, page 13: q121 to q130, by abhi_techhub">

</details>

### Swarm and Kubernetes

Both run containers across many machines. Know what Kubernetes is for; building a cluster isn't needed for this course.

| Word | Meaning |
| --- | --- |
| Pod | The smallest unit: one or more containers |
| Deployment | Keeps the right number of pods running |
| Service | A fixed address for pods that come and go |
| Node | A machine in the cluster |

On Google Cloud, Kubernetes is **GKE**, and Cloud Composer (managed Airflow) runs on it.

<details>
<summary>Page 14: Q131 to Q140</summary>

<img src="images/docker-interview/14-swarm-kubernetes.png" width="520" alt="Docker interview questions, page 14: q131 to q140, by abhi_techhub">

</details>

### Good practice and security

<details>
<summary>Page 15: Q141 to Q150</summary>

<img src="images/docker-interview/15-best-practices.png" width="520" alt="Docker interview questions, page 15: q141 to q150, by abhi_techhub">

</details>

## Mistakes in the pages

Getting these right is a good way to stand out.

| Question | The page says | Better answer |
| --- | --- | --- |
| Q5, Q36 | A container is a running instance | It can also be stopped |
| Q22 | `docker --version` shows the Engine version | It shows the client's. `docker version` shows both |
| Q32, Q100 | Every instruction makes a layer | Only `RUN`, `COPY` and `ADD` add files. The rest are settings |
| Q33, Q57, Q142 | Uses `openjdk` images | Those are deprecated |
| Q40, Q60, Q143 | Use `alpine` for small images | For Python data work, `slim` is safer: some packages are slow or awkward to install on Alpine |
| Q47, Q52 | `ADD` unpacks archives, shown with a URL | By default it only unpacks **local** ones |
| Q55 | `ARG` isn't kept in the image | Its value can still show in `docker history`, so never use it for passwords |
| Q65 | Kubernetes uses overlay networks | Docker's overlay is for Swarm. Kubernetes has its own networking |
| Q68 | Names work on a bridge network | Only on one I create, not the default one |
| Q75 | Lists `aufs` and `devicemapper` | Both have been removed from Docker |
| Q82, Q123 | Starts with `version: '3.8'` | Obsolete; leave it out |
| Q83, Q129 | MySQL with no password set | It won't start without one |
| Q90, Q130 | `--scale` runs several copies | It fails if the service has a fixed port on my computer, as the copies clash |
| Q97 | `latest` is the most recent version | It is only the default tag. It can be old, so use a version number |
| Q111 | `tmpfs` keeps or shares data | It does neither; it is temporary |
| Q118 | `volume prune` removes unused volumes | Only unnamed ones, unless I add `--all` |
| Q123 | `- MYSQL_ROOT_PASSWORD: root` | Compose rejects it. Remove the dash, or use `=` |
| Q133 | `docker swarm join <manager-ip>` | It also needs `--token` |
| Q144 | Google's registry is GCR | [Shut down in March 2025](https://docs.cloud.google.com/artifact-registry/docs/upgrade). Now Artifact Registry |
| Q145 | Backup and restore commands | They don't match: files come back in `/data/data`. Q80 is right |
| Q146 | Environment variables for secrets | Visible with `docker inspect`, so prefer a secrets manager |

## Words to know

| Word | Plain meaning |
| --- | --- |
| Host | The computer Docker runs on |
| Kernel | The core of an operating system |
| Shell | The program that reads typed commands, such as Bash or PowerShell |
| Daemon | A program that runs in the background |
| Layer | One step of an image, saved so it can be reused |
| Tag | A label for an image version, such as `3.13.11-slim` |
| Orchestration | Running many containers across many machines |
