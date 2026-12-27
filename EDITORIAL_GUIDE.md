# Editorial guide

How posts on this blog are written. Agents (and humans) drafting a post follow this guide.

## Who reads this

Recruiters and engineering managers. They give a post 30 to 60 seconds before deciding to read on. The site is a showcase of Manuel as a professional: every post must make clear what he did, why, and how it turned out.

## Post structure

Every post answers four questions, in this order. Use them as section headings (reworded to fit the story is fine, the order is not optional).

1. **What problem I solved, and why it mattered.** Not only the problem: why it was worth solving (for the business, the users, the team).
2. **My role and the constraints.** Who decided what, team size, limits of time, budget, legacy systems or internal rules. The reader must be able to tell what to credit to Manuel.
3. **How I solved it, and which alternatives I rejected.** The system design choices, each next to the alternatives considered and the reason they lost.
4. **How it actually turned out.** A measured result (numbers, before and after). If there is no measure yet, say so plainly: "I don't know yet" beats an invented number.

Add these only when there is something true to say:

- **What it cost.** Cost in a broad sense: money, time, or complexity added. Skip it when an NDA forbids it.
- **What went wrong, or what I'd do differently.** This is what makes the rest credible.
- **What I'm taking home.** At most three points.

Every post opens with a **TL;DR** of two or three lines right after the front matter: the problem, the choice, the result. The line right after it says where the code is (see Source code).

## Style

- Posts are in **English**, informal tone, first person.
- Technical choices come before functional ones: explain the design decision, not the feature list.
- Concrete over generic: names of tools, numbers, real mistakes. No slogans.
- Use "agentic SDLC" for AI-assisted development with a real process. Never "ADLC" (ambiguous).
- Never write experience, numbers or results Manuel didn't give. If a fact is missing, leave a `[TODO: ...]` and ask.

## Source code

Every post about a project says where its code is, at the top of the post, on the line right after the TL;DR:

- **Public repository:** link it ("**Code:** [GitHub](...)").
- **Private repository:** say so, in one line: "**Code:** the repo is private, but I'm happy to walk you through it." Never link a private repository: readers would get a 404.
- Before a private repository is made public, check its whole history (migrations and seed files included) for personal data.

## Confidentiality

- No client or employer names for work projects: describe them ("a large Italian bank", "a financial group"). Orders of magnitude are fine, exact figures only if Manuel confirms they can be public.
- No personal data of other people (friends, colleagues, users of side projects).

## Front matter

```yaml
---
layout: post
title: "Short, specific title"
date: YYYY-MM-DD
tags:
  - lowercase-with-dashes
excerpt: "One sentence: the problem and the result."
---
```

Posts live in `docs/_posts/YYYY-MM-DD-slug.md`.
