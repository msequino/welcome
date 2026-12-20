---
layout: post
title: "Batch jobs that start on demand: plugging the company scheduler into Kubernetes"
date: 2026-12-26
tags:
  - kubernetes
  - spring-batch
  - helm
  - platform-engineering
excerpt: "Batch apps ran as always-on services waiting for a REST call. I proposed running them as Kubernetes Jobs launched by the company scheduler: in production in July, used by 4-5 teams within three months."
---

**TL;DR** In a very large company, Spring Batch apps on Kubernetes ran as always-on services, waiting for a REST call to start working. I came up with a way to run them as Kubernetes Jobs, started on demand by the scheduler the whole company already uses, without waiting for the vendor's native integration. It went to production in July 2026, and within three months at least 4-5 teams were using it for about ten schedules.

**Code:** the repo is private (it's work), but I'm happy to walk you through the design.

## The problem, and why it mattered

Every batch in the company is launched by IBM Workload Scheduler (IWS, formerly Tivoli). It's more than a cron: it chains jobs together, so "first receive the file over FTP, then start the batch" is one flow with dependencies.

On Kubernetes, though, there was no way to deploy a Spring Batch job as a job. Colleagues had worked around it with a service that started the processing when it received a REST call. It worked, but the service stayed up all day to do a few minutes of work. And it wasn't one service: many applications were built that way. I can't put a number on it, because the company is very large, but whatever an idle service costs has to be multiplied by a lot of deployments.

What I wanted: the job's resources exist only while the job runs.

## My role and the constraints

- **The idea was mine.** The team was five people: two architects, two developers, and me as originator, reviewer and first user. A teammate wrote most of the code. I designed the overall solution, provided the model (based on a similar script I had built for another kind of cronjob), defined the security rules, and reviewed the work.
- **The scheduler was not negotiable.** IWS runs every batch in the company. Anything that needed a different scheduler was out.
- **Time.** IBM offers a native integration between IWS and Kubernetes, but it wouldn't have been ready when we needed it.
- **Software installs follow the standard process.** A script that launches batch jobs must not become a side door to install software on the clusters.
- **Several platforms and environments.** OpenShift and EKS clusters, and four environments, from test to production.

## How we built it, and what we didn't choose

### Kubernetes Jobs instead of an always-on service

Each batch app is deployed once, through the company's standard release process, with a CronJob. The CronJob is only a template. When IWS reaches that step of its flow, it calls a script on a shared VM. The script creates a Job from the CronJob, waits for it to finish, and returns an exit code IWS understands. So the batch fits in the scheduler's chains like any other step, and the pod exists only while the job runs.

The alternative we couldn't take was the native IWS integration: right tool, wrong timing. Switching scheduler was never on the table.

### Build the Job before creating it

The tricky part: a Job's pod template can't be changed after the Job is created. So the script never creates the Job and then patches it. It renders the Job from the CronJob on the client side (`kubectl create job --from=cronjob --dry-run=client`), adds the per-run parameters (batch input, labels, TTL), and only then creates it. From 2.0.0 that transformation uses `jq`, a standard Unix JSON tool, which also takes care of escaping the values, so a parameter can't inject anything into the manifest. In the same release we optimized the calls to Kubernetes. When the pod starts, the script checks that the input it received is the one requested, and kills the Job if not.

### Picking a healthy cluster

Production runs on more than one OpenShift farm. For each run the script probes each farm's `/readyz` endpoint, in order, and uses the first one that answers. This came in 3.0.0, in September.

### Security

Two pieces here were mine.

- **A service account that can launch batches and nothing else.** Its Role, bound to a single namespace, can read the CronJob, create, watch and delete Jobs, and read pods and their logs. It can't create Deployments or install anything: if the script is misused, the worst it can do is start a batch that already exists.
- **Credentials without a vault.** The company has no vault the script could fetch credentials from. So the service account token sits in a file on the VM encrypted with AES-256, and the master key is kept apart from it, in a system variable. The script decrypts the token at runtime and never logs it. I know the limit: anyone with full access to the VM can get both. It protects the file if it gets copied or ends up in a backup, and it's a stopgap until a vault exists.

## How it turned out

- **In production in July 2026**, about five months after the first commit in February.
- **Adoption: at least 4-5 teams within three months**, running about ten schedules.
- **I don't have resource numbers.** I can't measure how much it saved across the company. What I know is the model: resources are used for the job's duration, not all day.

## What went wrong, or what I'd do differently

- **No versioning until 1.0.0.** Before the first stable release we worked without gitflow or any standard, and the script lived in copies: `submit_job_v9.sh`, `v10`, up to `v15`. From 1.0.0 there's a single script and SemVer tags. We should have started there. Five days after 1.0.0 we released 2.0.0, a major version because `jq` became a new requirement on the VM: a breaking change for anyone running the script, so the version had to say so.
- **The "no installs" rule lives in the environment, not in the code.** The script still contains an optional `helm upgrade --install` step. Today it can't run, because Helm isn't installed on the server, but a rule that holds only because a tool is missing is fragile. The step is going to be removed from the script.

## What I'm taking home

1. **The best solution is the one that fits the constraints you can't change.** The scheduler was staying, so the job was to make Kubernetes speak its language: start, wait, exit code.
2. **When you can't measure savings, measure adoption.** I couldn't count the resources saved, but 4-5 teams in three months tells me the model works for people other than me.
3. **Version from day one.** Copies of a script named `_v15` are a cost you pay later, all at once.
