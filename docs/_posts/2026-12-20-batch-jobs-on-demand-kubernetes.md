---
layout: post
title: "On-demand batch jobs in enterprise clusters"
date: 2026-12-20
tags:
  - kubernetes
  - spring-batch
  - helm
  - platform-engineering
excerpt: "A bridge between the company's legacy job scheduler and containerized apps: batch jobs on Kubernetes that start on demand, in production within six months."
---

**TL;DR** In a very large company, Spring Batch apps on Kubernetes ran as always-on services, waiting for a REST call to start working. I came up with a bridge between the legacy world and the containerized one: the enterprise scheduler the whole company already uses can now start Kubernetes Jobs on demand, as one more step in its flows, without waiting for the vendor's native integration. It reached production within six months, and three months later it was running about ten schedules. Its strength is how little a team has to change to adopt it.

**Code:** the repo is private (it's work), but I'm happy to walk you through the design.

## The problem, and why it mattered

Every batch in the company is launched by an enterprise job scheduler. It's more than a cron: it chains jobs together, so "first receive the file over FTP, then start the batch" is one flow with dependencies.

On Kubernetes, though, there was no way to deploy a Spring Batch job as a job. Colleagues had worked around it with a service that started the processing when it received a REST call. It worked, but the service stayed up all day to do a few minutes of work. And it wasn't one service: many applications were built that way. I can't put a number on it, because the company is very large, but whatever an idle service costs has to be multiplied by a lot of deployments.

The deeper problem was a missing link. The scheduler is where the company's legacy world lives, and it's also where operations happen: a support team monitors every schedule and gets alerts from the scheduler when something fails. A batch that runs only inside Kubernetes is invisible to them. What I wanted: a containerized batch that a scheduler flow starts like any other step, watched by the same people with the same alerts, with resources that exist only while the job runs.

## My role and the constraints

- **The idea was mine; the work was a team effort.** I designed the overall solution and provided the model, based on a similar script I had built for another kind of cronjob.
- **The scheduler was not negotiable.** The enterprise scheduler runs every batch in the company. Anything that needed a different scheduler was out.
- **Time.** The scheduler's vendor offers a native Kubernetes integration, but it wouldn't have been ready when we needed it.
- **Software installs follow the standard process.** A script that launches batch jobs must not become a side door to install software on the clusters.
- **Several platforms and environments.** Several Kubernetes clusters (EKS among them), and four environments, from test to production.

## How we built it, and what we didn't choose

### Kubernetes Jobs instead of an always-on service

Each batch app is deployed once, through the company's standard release process, with a CronJob. The CronJob is only a template. When the scheduler reaches that step of its flow, it calls a script on a shared VM. The script creates a Job from the CronJob, waits for it to finish, and returns an exit code the scheduler understands. So the batch fits in the scheduler's chains like any other step, and the pod exists only while the job runs. The main use case is receiving a file over FTP and then processing it. Sending files to the data lake works the same way: it goes through FTP too, followed by a containerized step.

Alternatives we rejected:

- **Plain Kubernetes CronJobs, scheduled by Kubernetes itself.** The simplest option on paper, and on demand too. But the support team would get no alerts: the jobs would live outside the scheduler they monitor. That alone ruled it out.
- **The vendor's native integration:** right tool, wrong timing.
- **Switching scheduler** was never on the table.

### Build the Job before creating it

The tricky part: a Job's pod template can't be changed after the Job is created. So the script never creates the Job and then patches it. It renders the Job from the CronJob on the client side (`kubectl create job --from=cronjob --dry-run=client`), adds the per-run parameters (batch input, labels, TTL), and only then creates it. Since an early release, that transformation uses `jq`, a standard Unix JSON tool, which also takes care of escaping the values, so a parameter can't inject anything into the manifest. In the same release we optimized the calls to Kubernetes. When the pod starts, the script checks that the input it received is the one requested, and kills the Job if not.

### Picking a healthy cluster

Production runs on more than one Kubernetes cluster. For each run the script probes each cluster's `/readyz` endpoint, in order, and uses the first one that answers. This came in a later release.

### Security

The script runs with a dedicated service account.

## How it turned out

- **In production within six months** of the first commit.
- **Simple to adopt.** A batch app doesn't change: it ships a CronJob through the standard release process, and the scheduler calls the script like any other step. Within three months of going live it was running about ten schedules.
- **I don't have resource numbers.** I can't measure how much it saved across the company. What I know is the model: resources are used for the job's duration, not all day.

## What went wrong, or what I'd do differently

- **No versioning until the first stable release.** Before the first stable release we worked without gitflow or any standard, and the script lived in numbered copies, one per version, up to the fifteenth. From then on there's a single script and SemVer tags. We should have started there. A few days after the first stable release we shipped a new major version, because `jq` became a new requirement on the VM: a breaking change for anyone running the script, so the version had to say so.
- **The "no installs" rule lives in the environment, not in the code.** The script still contains an optional `helm upgrade --install` step. Today it can't run, because Helm isn't installed on the server, but a rule that holds only because a tool is missing is fragile. The step is going to be removed from the script.

## What I'm taking home

1. **Bridge the legacy world, don't replace it.** The scheduler was staying, so the job was to make Kubernetes speak its language: start, wait, exit code. Once it does, containerized jobs get the same monitoring and alerts as everything else.
2. **Make it easy to adopt.** If switching costs a team one CronJob and one step in its scheduler flow, there's little to argue about.
3. **Version from day one.** Fifteen numbered copies of a script are a cost you pay later, all at once.
