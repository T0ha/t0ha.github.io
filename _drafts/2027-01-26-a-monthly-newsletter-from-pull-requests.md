---
layout: post
locale: en_US
title: "A Monthly Product Newsletter from Pull Requests"
description: "On the first of each month an agent reads the merged PRs and writes the Camelot AI product update as a Markdown note. Merging its PR schedules the send in PostHog."
image: "/assets/images/posts/camelotai_error_loop.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - posthog
  - email
status: draft
categories:
  - automation
  - buildinpublic
published: false
---

{% picture "{{page.image}}" --alt A Camelot AI task board card with a long list of agent runs behind it %}

The last part of the series is about the monthly product newsletter, and it is the piece that surprised me most, because it turned out to be the same idea three more times. Part 0, the {% post_url 2026-12-15-onboarding-emails-in-posthog %} article, covered the onboarding emails. The newsletter reuses everything that piece built: the vault notes, the PostHog templates, the sync script. Part 1 to 4 covered the vault, the weekly planning, the blog pipeline and the social pipeline.

## The problem with monthly newsletters

A monthly product update is a strange writing task. The facts all exist, scattered across a month of merged pull requests, release notes and changelogs. The writing is mostly selection: what shipped that a user would notice, in what order, said in the product's voice. I am bad at this selection when I do it from memory. I remember the hard bugs, not the useful features. The user cares about the opposite.

So the newsletter is assembled from the month's merged PRs, by the monthly newsletter card, which runs on day 1 of each month.

## Facts first, prose second

The card works from a fresh clone, so it reads the code repo through the GitHub CLI. Its fact collection, in order:

1. **What is on production.** The PRs merged into the development branch that a release PR took to `main`, from the first day of the month to the run date. A change still sitting on the development branch is not shipped, so it is left out. This rule costs me a feature announcement every few months, and saves me from announcing vapor every month.
2. **What the last letter said.** The newest earlier newsletter note, so nothing is announced twice.
3. **The guides.** A guide is linked only if its file is marked published and its docs page answers with a 200. The card requests every link.
4. **The blog.** At most one article published in the month, the closest to the product.
5. **The voice.** The project's voice and business notes, and the current UTM campaign.

The rule over all of it: announce only what you verified. No numbers, no user names, no promises about the roadmap.

## The letter is a note

The output is one Markdown file in `Logs/Emails/`, named by the run date and the month it covers. The body has labelled fields the scheduler reads: subject, preheader, headline, body, one button, one URL. The subject follows a fixed shape: the month, the product name, and the one thing to open it for. The body is 250 to 450 words: a short opening, three or four features with the most useful first, each starting with a bold sentence and ending with its guide link, a smaller-things paragraph, maybe a blog link, and the closing about feedback.

Below the fields, after a horizontal rule, there are two sections for me as the reviewer: *Fact basis*, listing each claim with its PR number and the release that shipped it, and *Pre-send checks*, listing each URL with its status code. Text above the rule is sent. Text below it is not. When I review the letter, I mostly read the part that is not sent.

The frontmatter carries an `email_id`, which is the month the letter covers. This one key is what stops a second send: the scheduler finds a broadcast again by it. It also carries `scheduled_for`, the second Tuesday of the month at 09:00 New York time. Never a Wednesday, never a weekend.

## Merging schedules the send

Same trick as the social posts. The card opens a PR. The CI review lints the note, dry-runs the newsletter scheduler, and uploads the rendered email as a build artifact, so I see the email as it will look before anything exists in PostHog. The review also counts the audience.

When I merge, a workflow runs the scheduler script for real. It checks the note, the links, the product name, the UTM tags, the send slot (a weekday, between one hour and 45 days away), and that no earlier broadcast exists for this `email_id`. Then it creates a draft broadcast in PostHog, reads it back and compares it, enables it, sizes the audience, attaches the one-time schedule and verifies it. A batch broadcast sends nothing without a schedule, so the schedule is attached explicitly.

The dedup logic is my favourite part. If a broadcast for the same `email_id` exists at the same time, it is adopted. At another time or already sent, the run fails loudly. Never scheduled, it is archived and made again. So a lost write-back needs only a re-run of the workflow with the same PR number, and nothing goes out twice.

The recipients, the sender and the brand template are not in the note. They live in the project's metadata file, and the newsletter PR never touches them. One less way to email the wrong crowd.

## What it reuses from part 0

The onboarding emails taught the system its email lessons, and the newsletter inherited them all. The copy lives in vault notes with a status track. A sync script pushes approved notes into PostHog templates and writes the template id back. Screenshots for emails are taken in a narrow browser window, because a wide screenshot renders at about 6 pixels high in a 560 pixel column. And a workflow step keeps its own copy of a template, so re-syncing a template does not change live steps. That last one I learned in production, and it is in part 0.

The October and November updates went out through this pipeline. Small list, small numbers, but the letters went out on the second Tuesday without me writing them, and I mostly believe that is why they went out at all.

## What still breaks

- The card stops, by design, when nothing a user would notice reached production in the month. A quiet month means no letter, and no letter two months in a row starts to look like a dead product. I have not solved this; for now the fix is to ship something.
- The letter is only as good as the PR titles and the release hygiene. A month of "fix stuff" commits produces a thin *Fact basis* section, and the card is honest about it.
- The send slot is New York morning, which is evening for me. If the slot passes before I merge, the note has to be moved to the next free Tuesday or Thursday by hand.
- And the audience is still small enough that I recognise the open rates as individuals. I am not sure I recommend knowing your newsletter stats that personally.

## The series, wrapped

Five parts, one idea: marketing as files, agents as the writers, GitHub as the approval gate, and one tired human pressing merge. The vault holds the facts and the voice, the cards do the recurring work, the linters catch what agents reliably miss, and the rollups keep every number honest.

It is not finished. The cards stop when inputs are missing, the pasting is still manual, and the whole thing depends on one person's merge button. But it runs every week while I do my day job, and a year ago my marketing was a guilt feeling. It seems to be an achievement.

If you build something similar, or you tried and it fell apart, pls write to me. The failure stories are the useful ones.
