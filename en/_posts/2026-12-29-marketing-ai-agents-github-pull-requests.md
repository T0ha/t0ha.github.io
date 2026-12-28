---
layout: post
locale: en_US
title: "How I Run Marketing with AI Agents and GitHub Pull Requests"
description: "My marketing for Camelot AI lives in a folder of Markdown notes, run by AI agents and GitHub pull requests. This is the first part of a series on how it works."
image: "/assets/images/posts/camelotai_error_loop.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - ai-agents
  - ai
status: published
categories:
  - automation
  - buildinpublic
published: true
---

{% picture "{{page.image}}" --alt A Camelot AI task board card with a long list of agent runs behind it %}

I don't know why, but social media is boring for me. Marketing even more. Still, [Camelot AI](https://camelotai.tech?utm_source=t0ha.dev&utm_medium=post&utm_campaign=vault-series) is in public beta, and a product nobody hears about is a product nobody tries. So I needed marketing that runs without me sitting in front of it every day.

This post is the first of a series about the setup I ended up with. The short version: all of my marketing lives in a folder of Markdown notes. Agents draft the plans, the posts and the emails. Every change is a pull request on GitHub. I read and merge. That is the whole trick, and the rest of the series is the details.

Part 0 is already live, by history rather than by logic: {% post_url 2026-12-15-onboarding-emails-in-posthog %}. It covers the onboarding emails, where the copy also lives in the vault.

## Why a vault

I am a developer. When a process annoys me, I turn it into files and scripts. It seems to be a reflex at this point.

Marketing for a solo founder has a specific shape. It is a lot of small texts, due at specific times, in a voice that must stay consistent, with numbers that must stay honest. A todo app holds the dates but not the texts. A social scheduler holds the texts but not the reasons. A wiki holds the reasons but nothing ever ships from it.

So I keep everything in one Obsidian vault: the product facts, the voice rules, the agent prompts, the weekly plans, the posts themselves, and the numbers that come back. It is a private git repository. Nothing in it is secret in the spy sense, but it holds my half-formed plans and my honest weekly numbers, so it stays private and I describe it here instead of linking it.

## What is inside

The layout, simplified:

- `Projects/` has one folder per project. Each has a `project.md` with the metadata (hosts, the GitHub repo, the PostHog project id, allowed social accounts), a `business.md` with the product facts and messaging pillars, and a `voice.md` with the slogans and the do and don't table.
- `Prompts/Agents/` holds the role prompts: article writer, SMM post writer, copywriter, marketing specialist and so on. Each one says what the role owns, what it must read first, and where its output goes.
- `.agents/skills/` holds one skill per recurring Camelot AI card. A card's prompt only calls its skill; the skill holds the scope, the inputs, the outputs and the stop rule. To change what a card does, I edit the skill, not the card.
- `Workflows/` has one folder per ISO week: the Friday review page, the human checklist, the briefs for the agents, the promotion file for the week's article.
- `Logs/` is the shared queue and the memory: `Logs/Posts/` for the social posts, `Logs/Emails/` for email drafts, `Logs/Analytics/`, `Logs/GitHub/`, `Logs/Social/` and `Logs/Marketing/` for the weekly rollups.
- `Guides/` and `Maps/` describe how the system itself works: the weekly workflow, the effort estimates, the naming conventions.
- `_scripts/` is stdlib-only Python for the mechanical parts: fetching stats, scheduling posts, linting.

Two design decisions took me a while to get right.

**Person level versus project level.** The voice, the platform conventions and the prompts are written once, at the root, because there is one person behind all of it. The product facts and plans live per project, because they change per product. Every content note carries a `project:` field, so a query never has to parse a path.

**Numbers come from files, never from live queries.** A scheduled GitHub Actions run every Thursday fetches the week's PostHog, GitHub and social stats and writes them as Markdown rollups. Agents quote those files with their week, and never estimate. If a number is not in a rollup, it does not go into a text. This one rule killed a whole class of invented statistics.

## Agents and cards

The recurring work runs as cards in Camelot AI, my own agent harness. Yes, the marketing for the product runs on the product. It seemed like the honest way to find out where it breaks.

Each card is a scheduled task with a small prompt that points at its skill. The weekly report card runs Thursday afternoon, the weekly plan card Thursday evening, the weekday posts card on Friday, the blog article card on Monday, and so on. The card reads its inputs from the vault, writes its outputs as files, lints them, and opens a pull request.

One-time work is different. If no card covers a task, the weekly plan opens a GitHub issue with the full plan in the body: the goal, the steps, the exact output paths, the linter command, and a *Done when* list. I review the issue and approve it with a 👍. Only then does an agent pick it up. This very article series started as such an issue.

## Everything is a pull request

This is the part that makes it calm. No agent writes to `main`. Not in the vault, not in the blog repo, not anywhere.

A card opens a PR. A GitHub Actions workflow called `vault-pr-checks` reviews it: it lints the changed Markdown, dry-runs the scheduler on any posts, and posts one review with inline comments, each with a fix hint. The agent fixes the comments and pushes again, until the review is clean. Then I read it and merge.

Merging is the approval. There is no `status: approved` flip for posts anymore. When a PR with draft posts merges into `main`, another workflow schedules them on Publora and commits the write-back. When a newsletter draft merges, its workflow schedules the broadcast in PostHog. The merge button is the only button.

It sounds heavy for one person. In practice it means I can review a week of marketing on my phone, and nothing goes out that I have not read. The standing rule in my checklist is: never merge a PR with a post you have not read.

## The linter is the real editor

Humans are bad at consistency, and agents are worse. So the vault has a linter, `check_frontmatter.py`, and every agent's contract says the same thing: after every file you write, your very next action is to run it. It checks the YAML shape, the filename patterns, the per-platform length limits, banned dashes in published text, bare issue references, missing `project:` fields. It exits non-zero and the agent fixes and re-runs until it is clean.

There is a separate `check_article.py` for blog articles, which checks what would break the Jekyll build: frontmatter, image files that exist, `post_url` links that resolve, no unresolved markers. The drafts of this very series had to pass it.

I tried the polite version first, where the prompt asked agents to please be careful. It seems asking nicely does not survive contact with a language model. The script version does.

## What still breaks

I want to be honest here, because the series is about the real thing, not the landing page version.

- Cards stop when their inputs are missing. The weekday posts card once stopped because the briefs note was not merged yet. The stop rule worked as designed, but Monday still had no posts until I ran the card by hand.
- The linter catches mechanics, not judgement. A post can be perfectly valid Markdown and still say a boring thing.
- Numbers are a week behind by construction, because the rollups run on Thursday. A launch on Friday does not exist in the data until the next Thursday.
- And the whole system has exactly one merge button operator, who sometimes goes on holiday.

## What is next

The next four parts go one level down each: how a marketing week gets planned by agents, how a blog article goes from draft to promotion, how the social pipeline merges like code, and how the monthly newsletter is assembled from pull requests. One a week, on Tuesdays.

If you run your marketing from something stranger than a vault, pls tell me. I collect these setups now.
