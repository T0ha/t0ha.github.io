---
layout: post
locale: en_US
title: "A Social Media Pipeline That Merges Like Code"
description: "My social posts are Markdown files in a vault. Merging their PR schedules them on Publora, and a Thursday job writes the numbers back. The pipeline, with its failures."
image: "/assets/images/posts/camelotai_error_loop.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - ai-agents
  - social-media
status: draft
categories:
  - automation
  - buildinpublic
published: false
---

{% picture "{{page.image}}" --alt A Camelot AI task board card with a long list of agent runs behind it %}

I am not a fan of social media, and I am bad at it. So my social pipeline is built to need me twice a week: once to merge a PR, once to read the numbers. This is part 4 of the series on running marketing from a Markdown vault. Part 1 introduced the vault, part 2 the weekly planning, part 3 the blog pipeline.

## A post is a Markdown file

Every social post is one file in `Logs/Posts/`, bucketed by ISO week. The filename is the schedule slot and the platform: `2026-12-22T08-00-linkedin.md`. The frontmatter carries the project, the status, the platform, the account handles, the scheduled time in UTC, the messaging pillar, the UTM campaign, and an empty `metrics: {}` that a script owns.

The status track is short: `draft`, then `scheduled`, then `published`, with `error` as the honest off-ramp. There is no approval status at all. Merging the PR that adds the post is the approval. This was a deliberate change: an approval flag is one more thing to forget, and the merge button already means "I read it".

## Briefs in, posts out

The posts are not written from inspiration. The weekly plan writes a briefs note, and each row for the posts card gives the exact output path, the account, the angle, the pillar and the UTM campaign. A real brief reads like: founder's voice, the new positioning, use the facts from the business note and no other claims, end with the price line, link the landing with this campaign.

The weekday posts card runs on Friday evening and writes next week's Monday to Thursday posts. The Friday wrap card runs on Thursday evening and writes this week's Friday wrap from the fresh rollups. Main posts land on Tuesday and Thursday; Monday, Wednesday and Friday carry lighter ones. Wednesday has no human engagement at all: its posts go out scheduled, and replies wait until Thursday.

The cards write every post at `status: draft` and open one PR. Then the CI review starts.

## The CI review

A workflow called `vault-pr-checks` reviews every PR. It lints the changed Markdown and dry-runs the scheduler on the changed posts, then posts one review with inline comments. Each comment sits on the line or the frontmatter key it complains about, carries the check code and a fix hint. Errors request changes; warnings only comment; a clean run posts nothing, because every PR comment wakes an agent.

The checks are the unglamorous kind that save me weekly: a Bluesky post over its character limit, a handle that belongs to another project, a banned dash in the body, a scheduled slot that has already passed, a bare `camelotai.tech` link without the `https://`. On every new push the old review is dismissed and collapsed, so only current findings stay visible.

The agent that opened the PR reads the review, fixes each comment and pushes again, until the review is clean. Then the PR waits for me.

## Merging schedules

When I merge the PR into `main`, another workflow runs the scheduler script against exactly the posts that PR added or changed. It lints them once more, refuses any whose slot has passed, resolves each platform through Publora, creates the scheduled post, verifies it, and writes the result back into each file: `status: scheduled` and the Publora id, or `status: error` with the reason. The write-back is committed to `main` by the bot.

The failure modes are designed, not accidental:

- A post whose slot passed is marked `status: error` with the reason, and the rest of the batch continues. Choosing a new slot is a content decision, so the script does not make it.
- A bad API key aborts the whole run instead of marking posts, because the key is wrong for every post equally. A re-run with a working key picks them up untouched.
- A post that already carries a Publora id is skipped, so the script can never schedule the same file twice.
- If the write-back push to `main` fails, the posts are on Publora but `main` does not know. The run uploads the patch, and applying it comes before any re-run, or the posts go out twice.

This script replaced an agent that did the scheduling by hand. Three incidents in two weeks traced to the agent skipping or mis-applying the linter step, so the mechanical part became deterministic Python. The agent's judgement stayed; its clicking did not.

## Thursday closes the loop

Every Thursday, a scheduled run fetches the week's numbers. PostHog stats for the sites, GitHub activity for the repos, and per-post engagement from Bluesky, Mastodon and LinkedIn through Publora. It writes one rollup per platform and per project, and it heals the `metrics:` block of each post file with the real impressions, likes, comments and clicks. The post log doubles as the engagement record.

The run is resilient in the boring ways: retries with backoff, per-post failures captured instead of crashing, a post that is scheduled but not yet published listed as pending rather than as an error. Errors are classified into four sections, so a Publora-side rejection reads differently from a transient network hiccup.

These rollups are the only source of weekly numbers. The Friday wrap card quotes them verbatim, the weekly report reads them, and no agent ever queries a platform live for a number that goes into a text. If a number is not in a rollup, it does not exist for marketing purposes.

## What still breaks

- The pipeline knows five platforms in its filenames, and only three report metrics. Twitter/X posts go out through Publora but their stats are out of scope for now, and ElixirStatus is fully manual: drafted and linted like any post, then submitted by hand.
- A video post cannot schedule from CI, because videos are gitignored. It has not bitten me yet, and it will.
- The week is cut at Thursday 08:00 UTC, so Thursday's own numbers are always partial. The Friday wrap quotes a week that is still warm.
- And the human gate is one person. When I merged late on a Monday, the Monday evening slots simply did not happen. The system is honest about it; the calendar is not forgiving.

## What is next

Part 5 is the last one: the monthly newsletter, where the same merge-schedules-it idea produces the product update email from the month's merged pull requests, sent through PostHog. It follows part 0, the {% post_url 2026-12-15-onboarding-emails-in-posthog %} article, where the email copy moved into the vault in the first place.

If your social pipeline has a better human gate than a merge button, I want to hear about it.
