---
layout: post
locale: en_US
title: "A Marketing Week Planned by Agents"
description: "Every Thursday my agents write the report, the weekly plan and a one-page review. On Friday I read one page and approve its issues. How a week gets planned."
image: "/assets/images/posts/camelotai_error_loop.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - ai-agents
  - planning
status: draft
categories:
  - automation
  - buildinpublic
published: false
---

{% picture "{{page.image}}" --alt A Camelot AI task board card with a long list of agent runs behind it %}

I have a 9-to-5 job. Marketing for [Camelot AI](https://camelotai.tech?utm_source=t0ha.dev&utm_medium=post&utm_campaign=vault-series) has to fit into 2 to 3 hours per weekday, and Wednesday is for money and accounting. This constraint shapes everything below.

This is part 2 of the series about running marketing from a Markdown vault. Part 1 introduced the vault itself. Part 0, the {% post_url 2026-12-15-onboarding-emails-in-posthog %} article, is where the email side started.

## The shape of a week

The week is planned before it starts, and the planning is mostly done by agents. The cadence, in order:

- **Thursday 08:00 UTC.** A GitHub Actions run fetches the week's stats from PostHog, GitHub and the social platforms, and opens a "Weekly stats update" PR. The week is cut at Thursday, so Thursday itself is partial by design. Every weekly number anybody quotes comes from these rollup files.
- **Thursday 17:00 Tbilisi.** The weekly report card reads the rollups and writes the marketing report: what was good, what was bad, what to fix. At most 800 words, because I am a slow reader and the linter enforces it.
- **Thursday evening.** The Friday wrap card drafts the Friday social posts from the same rollups. The weekly plan card writes next week's plan, the human checklist, the briefs for the other cards, and the Friday review page.
- **Friday.** I read the review page, answer its questions, approve its GitHub issues, and merge the wrap PR. That is the planning ritual. It takes about 90 minutes.
- **Monday.** I merge the PR with the week's posts. Merging schedules them.

## One page on Friday

The Friday review page is the piece I am most happy with. It is at most 300 words, again enforced by the linter. Its shape, from a real week in December:

- **This week** in three lines. Good: the comparison page and the answer-first docs went live. Bad: 10 landing visitors, 1 sign-up, 0 plans approved. Fix: talk to the real sign-ups instead of adding reach.
- **Next week** in two sentences.
- **New or risky**: the few things I should know before Monday, like "the posts card runs after this PR merges, so merge by 14:30 UTC".
- **Decide**: numbered questions with the default written down. "Do the repos move to one organization on Monday? If no answer: no move."
- **Approve on GitHub**: a table of the one-time issues, each with its deadline.

The rule behind it: the review page holds every decision I must make, and no decision is hidden in another file. The report, the plan, the checklist and the briefs are linked for detail, but I can run the whole week from the one page. The word limits exist because an earlier version of the system wrote me five documents that repeated each other, and I read none of them.

## The human checklist

Next to the review page sits the human checklist: one file per week, grouped by day, at most 500 words. Every line holds enough detail to act on without opening another note, and carries its estimate from a single effort table, like `(≈30 min)`. A real Monday looked like this:

- Read and merge the plan PR, then approve its issues. (≈30 min)
- Right after the plan merges: ask the posts card to write the week's posts, merge its PR by 14:30 UTC. (≈20 min)
- Landing on the new message: H1, subhead, title, meta. (≈60 min)

The agents that write the checklist must place work on the matching focus day and keep each weekday inside the 2 to 3 hour limit. If a week has no room, work moves to a later week. It is not compressed into an overloaded day. Weekends stay empty; a checklist may end with `## Sat and Sun: rest` and no items.

There is also a small set of standing rules at the bottom of every checklist. My favourite: "If Monday runs over, move the pricing section to Tuesday. Never cut the code review."

## The briefs note

There is no weekly content plan document anymore. I had one, and it drifted from reality within days, every week. Now the plan for posts is a briefs note: a table where each row names what gets written, which card writes it, when its PR is expected, and when I review it. Each row links a brief section with the exact output path, the account, the angle, the messaging pillar and the UTM campaign, so the writing card needs nothing else.

Recurring work needs no GitHub issue, because the cards read the briefs note directly. My checklist has review lines, not delegation lines: "merge the PR", never "ask someone to write".

## One-time work is a GitHub issue

Anything no card covers becomes a GitHub issue, written by the planning card, ready to run. The title carries the week, the body's first line is the deadline, and the rest is a plan that stands alone: goal, steps, exact output paths, the role prompt to follow, the linter command, and a *Done when* list. It has to stand alone because the agent works from a fresh clone and sees nothing else.

I review the issue and approve it with a 👍. Only then does an agent start. I edit the issue before the 👍, never after, because the agent takes the issue as it was at approval time. This series of articles exists because of such an issue: the plan said "write five drafts into `_drafts/`, lint each, open one PR", and here we are.

## What still breaks

- The whole chain depends on Thursday. If the stats PR is not merged, the report card stops, and the plan card works from older rollups and says so. The stop rules are honest, but a stopped card still means a quiet week.
- The estimates table is maintained by hand. A task that is not in it gets an estimate from the nearest row, and the plan says so, so I can add the real number later. Sometimes I forget.
- The review page is only as good as the plan card's judgement about what is risky. It seems to err on the side of telling me too much, which is the right side.
- And the 👍 approval has a known sharp edge: labels added before the approval are taken as mine, so the order of operations matters. Until a fix ships, I remove and re-add the labels myself.

## What is next

Part 3 follows one blog article through the pipeline: from a draft in `_drafts/`, through the Monday article card and its `Publish:` PR, to the promotion file and the hand-pasted venue copies. Part 4 does the same for social posts, where merging the PR is what schedules them.

If your week is planned by something other than a 300-word page, I am curious what it looks like.
