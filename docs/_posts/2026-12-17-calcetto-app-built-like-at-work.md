---
layout: post
title: "I built an app for our Monday football game. Like it was a work project."
date: 2026-12-17
tags:
  - side-project
  - ai-assisted-development
  - supabase
  - security
excerpt: "Getting a prototype out of AI took a day. Making it something I'd trust with my friends' data took the rest of the week."
---

**TL;DR** I had 7 days to give our 25-player five-a-side group an app for sign-ups, results and stats, built with AI but under most of the rules of a real project. It was ready on time. The prototype took a day; the rest of the week went into permissions, encrypted backups, migrations and tests. Infrastructure cost: zero, on free tiers. The bug that mattered most was one the agent didn't see.

**Code:** the repo is private, but I'm happy to walk you through it.

## The problem, and why it mattered

Every Monday our group of 25 players gets together for five-a-side. Sign-ups lived in a WhatsApp group: fine for "I'm in", useless for anything else. No stats, no match history, no reminders. I wanted a phone app where everyone signs up for the next game, and where only the organizer enters the score and the scorers.

The app was also something else: my test bench for building software with AI. A toy app only proves that AI is good at demos. I wanted to see if it holds up under the rules of a structured company: pull requests, CI/CD, versioned migrations, backups, tests. The users are my football mates, so their data deserved the same care as a customer's.

## My role and the constraints

- **Deadline: 7 days.** I wanted to show the app at the next Monday game.
- **Team: me and an agent.** Lovable generated the prototype; from then on Claude Code did most of the typing. I wrote the requirements and decided what went to production. I approved PRs from their summary and the automated checks, and I tried every change in the app myself. I didn't read the code: that's what tests, CI and the agent's own reviews were for. It's a deliberate shortcut for a side project, and one way this wasn't like work: on a real project I'd review the code too. Call it an agentic SDLC: the classic lifecycle (requirements, issues, PRs, CI/CD, reviews), with an agent writing and reviewing the code and me owning every decision. In one week that meant more than 30 GitHub issues.
- **Real personal data.** Names and emails of people I see every week.

## How I built it, and what I didn't choose

### Supabase instead of a custom backend

I started from Lovable because I wanted to work on the app itself, not on scaffolding, and Lovable comes with Supabase. The real decision came later: when I moved the code out of Lovable, I could have written my own backend. I kept Supabase. With a 7-day deadline, managed Postgres, auth with Google login and an excellent free tier beat anything I could have set up myself. Hosting moved to Cloudflare Workers.

### Permissions in the database, not in the UI

Experience told me where to look, and in the generated database I found two problems a demo never shows:

- **The first user to sign up became the organizer**, via a database trigger. If that row ever disappeared, the next random Google account would become admin. The role is now assigned by hand only.
- **Anonymous and logged-in users still had write grants on the tables.** Revoked. Today anonymous users can't touch any table directly: everything goes through database functions that check the group's invite code on the backend.

The alternative was enforcing "organizer only" in the app. I rejected it: if a rule lives in the UI, one direct API call skips it.

### Stats computed by the database, not the browser

The prototype loaded one row per match and summed the standings in the browser. Supabase's REST layer (PostgREST) caps every response at 1000 rows by default, with no error. With enough matches, the standings would have quietly become wrong.

I could have kept the sums in the browser and loaded every row page by page. I chose a database view instead: the database does the aggregation and returns only what the page needs, so the response size doesn't grow with the history. Results still load in pages.

### Backups encrypted with age, not just R2's encryption

Backups go daily to Cloudflare R2. They include the organizers' emails, the one thing needed to give admins their access back after a restore. R2 already encrypts data at rest, but with keys Cloudflare holds. I encrypt archives with [age](https://age-encryption.org) before upload, and the private key lives only offline and in my password manager. Whoever gets the bucket, its credentials, or Cloudflare itself, can't read my friends' emails. If the public key is missing, the backup fails: a plain-text archive never leaves. I also stripped everything else from `auth`: no IDs, no tokens, no Google profiles.

### The rest of the safety net

- **Versioned migrations**, applied only by the deploy pipeline, with a backup right before.
- **pgTAP tests** on the SQL functions that enforce the rules ("next match only", "your group only", "organizer only"), in CI before every deploy.
- **A maintenance window** for releases, controlled by the database.
- **Less personal data**: the sign-up log stores no names and is wiped after 60 days, invites expire.
- **Monthly automated checks**: security review, load test (on a local stack with synthetic data, never production) and code review, each opening a GitHub issue with a grade.

### Balanced teams: exact search over heuristics

Balancing teams has two problems: little data and a search space. A player who won their only two games isn't the best in the group, so every rating starts at the group average and moves away only as games pile up, as if everyone had 5 average games on record. For the split, I rejected heuristics: up to 22 players, the code tries every possible split and picks the most balanced one. An exact answer is easier to test than an approximation, and it's a pure function covered by plain unit tests.

## How it turned out

- **It shipped on time.** The app was ready for the next Monday game, as planned.
- **25 players are in, 1 match is recorded.** Then the Christmas break started; games resume in January. So the 1000-row limit was a problem I fixed before it hit, not one I watched happen.
- **Only my group uses it.** The process is production-grade, the product isn't yet: there are open issues I want closed before letting others in (players' name privacy, for one). The code already supports multiple groups, each with its own invite code.
- **Notifications came right after.** Push reminders and an installable app (PWA) went live the day after this post, together with match cancellation that alerts everyone signed up. That's material for a part 2.
- **The first automated check is in, and it's a C.** The code review ran three days after launch and graded the code C, mostly over the brand-new notifications. I'll add the full results here once the first cycle of checks (security, load, review) is done.

## What it cost

- **Infrastructure: €0.** Supabase and Cloudflare free tiers.
- **Tools:** my Claude Pro subscription, nothing else.
- **Time:** one week, most of it not on features but on the safety net around them.

## What went wrong

The process didn't prevent mistakes. It surfaced them early:

- **Migrations out of order.** PRs opened in parallel created migrations whose timestamps, once merged, were older than the latest one in production. `supabase db push` refused them and the deploy stopped. Twice a migration had to be renamed.
- **The backup that blocked the deploy.** The backup checked a hard-coded list of tables. When a PR removed a table, the check failed and stopped the CD; a few hours later it failed again on a table not created yet. Now it checks the tables that actually exist.
- **A `.env` file committed by Lovable.** It only had the project URL and the publishable key, public by design. No secret to rotate, but exactly where one would end up one day.

The agent caught all of these, while working or in its own reviews. Except the 1000-row cut: I found that one. No test failed and no check flagged it, because the code was correct. The wrong part was an assumption nobody wrote down: that the database always returns everything.

## What I'm taking home

1. **A generated prototype works, but nobody designed it.** Its defaults (first user is admin, wide grants, rules in the UI) are made for a demo. Important rules belong in the database.
2. **The agent catches what breaks a rule, not what breaks an assumption.** Silent limits like the 1000-row cut give you a wrong number, not an error. That review is still my job.
3. **A backup is a copy of personal data.** Encrypt it with a key only you hold, and keep only what you need to start over.

*The stack, for the curious: TanStack Start and React 19, Supabase (Postgres, RLS, Google login), Cloudflare Workers, GitHub Actions for CI, CD and backups, Vitest and pgTAP for tests.*
