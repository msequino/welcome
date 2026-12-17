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

Every Monday a group of us plays five-a-side football. Until recently, sign-ups lived in a WhatsApp group. That's fine for saying "I'm in", but that's where it ends: no stats, no match history, no reminders (notifications are coming next, by the way). So I wanted a phone app where everyone signs up for the next game, and where I, and only I, enter the score and the scorers.

But honestly, the app is also something else: my test bench for programming with AI. That's why I wanted it *production-ready*, built with the same process you'd find in a structured company: pull requests, CI/CD, versioned migrations, backups, tests, periodic checks. A toy app would only prove that AI is good at demos. I wanted to see if it holds up when the rules are those of a real project, even if the users are my football mates.

## Day one: the prototype

On December 10th I described the idea to Lovable. The next day I had sign-ups from a player list, match management, a stats tab with standings and top scorers, and all the players imported from our old Excel sheet. It worked, and it was very tempting to call it done.

It wasn't done. It was a prototype.

## The real problem: the prototype worked

When I moved the app out of Lovable (Supabase for the database, Google login, Cloudflare Workers for hosting) and actually read the schema, I found the kind of stuff a demo never shows you:

- **The first user to sign up became the organizer**, via a database trigger. Handy on day one. But if that row ever disappeared, the next random Google account would become admin. Gone: the role is now assigned by hand only.
- **Anonymous and logged-in users still had write grants on the tables.** Revoked. Today anonymous users can't read or write any table directly: everything goes through database functions that check the group's invite code on the backend, never in the app.
- **Stats were summed up in the browser from one row per match.** PostgREST silently cuts every response at 1000 rows, so with enough matches the standings would quietly become wrong, no error anywhere. I'm the one who spotted this, not the agent (more on that below). Now a database view does the sums, and results load in pages.

None of these was a visible bug. They're all things that work until they don't, usually on the day nobody's looking.

## Everything around the code

The longest part of the week wasn't writing features. It was building the stuff you need to not lose data and not break production:

- **Encrypted daily backups.** Backups go to Cloudflare R2 and include the organizers' emails, the one thing you need to give group admins their access back after a restore. The very first archives had even more auth data, emails included. So I decided to encrypt them with [age](https://age-encryption.org), keeping the private key only offline and in my password manager: whoever steals the bucket and its credentials shouldn't be able to read my friends' emails. If the public key is missing, the backup just fails. A plain-text archive never leaves. I also stripped everything else from `auth` out of the backup: no IDs, no tokens, no Google profiles.
- **Versioned migrations**, applied only by the deploy pipeline, with a backup taken right before.
- **pgTAP tests** on the SQL functions that enforce the rules ("next match only", "your group only", "organizer only"), running in CI before every deploy.
- **A maintenance window** for releases, controlled by the database.
- **Less personal data**: the sign-up log stores no names and is wiped after 60 days, invites expire, and the organizers' backup keeps only group/email pairs.
- **Automatic monthly checks**: a security review, a load test (never on production, only on a local stack with synthetic data) and a code review. Each one opens a GitHub issue with a grade and a comparison with the previous month.

## A small technical bit: balanced teams with little data

Balanced teams came out of a brainstorming session. The fun part isn't the formula, it's two technical problems:

- **Not much data.** Someone who played two games and won both is not the best player in the group. So every player's rating starts from the group average and only moves away from it as they play more, as if everyone already had 5 "fake" average games on their record. Someone who never played is exactly average.
- **Exact search, no heuristics.** Up to 22 players, the code simply tries every possible split and picks the most balanced one. For five-a-side that's more than enough, and an exact answer is way easier to test than an approximation.

The logic is a pure function, no React, no Supabase, so it's covered by plain unit tests.

## The workflow: like at work, but with agents

Lovable generated the prototype. From then on, development runs through Claude Code, inside a fixed process. Call it an agentic SDLC: the classic software lifecycle (requirements, issues, PRs, CI/CD, reviews), with an agent doing most of the typing and me owning every decision.

1. **Requirements**: I describe what I want and why.
2. **GitHub issues**: every request becomes an issue titled like "Area > what". In a week there were more than 30, from renaming a player to splitting the pitch fee.
3. **Pull requests**: the agent works on a branch and opens a PR, which I review and merge.
4. **CI/CD**: app tests and pgTAP database tests in CI; the deploy applies migrations after a backup.
5. **Validation**: I try every new feature myself before calling it done.
6. **Periodic checks**: once a month, security, load and code review take turns and open an issue with a grade.

I decide what to build, in what order, and what goes to production. The agent writes the code. I'm saying it out loud because you can see it in the repo history anyway, and because that's the whole experiment.

## Where it broke

The process didn't prevent mistakes. It surfaced them early, which is exactly its job:

- **Migrations out of order.** Several PRs open in parallel created migrations whose timestamps, once merged in a different order, were older than the latest one already in production. `supabase db push` refused them and the deploy stopped. Twice I had to rename one.
- **The backup that blocked the deploy.** The backup checked a hard-coded list of tables. When a PR removed a table, the check failed and stopped the CD. A few hours later it happened again, this time with a table created by a migration that hadn't run yet. Now it checks the tables that actually exist in the database.
- **A `.env` file committed to the repo**, created by Lovable. It only had the project URL and the Supabase *publishable* key, which is public by design. No secrets to rotate, but exactly the place where one would end up one day without anyone noticing.

The agent found all of these, either while working or during its own reviews. Except one: the silent 1000-row cut on stats and results. That one I noticed. No test failed and no check flagged it, because the code was correct. The wrong part was the assumption that the database always returns everything. That's my biggest takeaway of the week: the agent is great at catching what breaks a rule, much less at questioning an assumption nobody wrote down.

The stack, for the curious: TanStack Start and React 19, Supabase (Postgres, RLS, Google login), Cloudflare Workers, GitHub Actions for CI, CD and backups, Vitest and pgTAP for tests.

## What I'm taking home

1. **A generated prototype works, but it wasn't designed.** The defaults (first user is admin, wide permissions) were made for a demo, not for a group of real people.
2. **Important rules belong in the database.** If "organizer only" lives in the UI, one direct API call skips it.
3. **Silent limits are the worst.** The 1000-row cut doesn't throw an error. It gives you a wrong number.
4. **A backup is a copy of personal data.** Protect it like the database, not like just another file: encrypted, and with only what you really need to start over.

## Where things stand

Right now only my group uses the app, because I don't think it's ready yet. The process is production-grade, the product isn't there yet: notifications are missing, and there are open issues I'd rather close before letting others in (players' names privacy, for one). The code is already built for multiple groups, each with its own invite code, though, and the plan is to open it up to others.
