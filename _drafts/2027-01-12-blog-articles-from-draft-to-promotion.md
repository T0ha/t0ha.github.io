---
layout: post
locale: en_US
title: "From Draft to Promotion: Blog Articles with Agents"
description: "A blog article starts as a draft in _drafts/, gets edited and illustrated by an agent card, and goes live when I merge its Publish PR. Here is the pipeline."
image: "/assets/images/posts/camelotai_error_loop.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - ai-agents
  - jekyll
status: draft
categories:
  - automation
  - buildinpublic
published: false
---

{% picture "{{page.image}}" --alt A Camelot AI task board card with a long list of agent runs behind it %}

This blog runs on Jekyll and GitHub Pages, and its articles are now written, edited and illustrated with agents. This is part 3 of the series on running marketing from a Markdown vault. Part 1 covered the vault, part 2 the weekly planning. Part 0 is the {% post_url 2026-12-15-onboarding-emails-in-posthog %} piece, which also went through the pipeline described here.

## Drafts live in `_drafts/`

A new article starts as a file in `_drafts/` of the site repo, named by its intended publish date. Jekyll skips the whole directory in a normal build, so nothing there can reach the live site by accident. `bundle exec jekyll serve --drafts` is how I review one locally.

The frontmatter is plain Jekyll. Two keys matter for the pipeline: `status: draft` queues the article for the weekly article card, and `published: false` keeps it out of the build. The `status:` key is the editorial track: `idea`, then `draft`, then `published`, then `promote`. The `published:` flag is the only one the build cares about.

Three things in that repo are not the agent's: moving a file out of `_drafts/`, flipping `published:`, and committing to `main`. All three happen only through a PR that I merge. The repo is public, so a commit there is a publication.

## The Monday article card

The blog article card runs on Monday evening. It does not choose what to publish. The weekly plan chooses, and writes its pick into the week's briefs note: the draft path, the publish day (a Tuesday or a Thursday), the angle and reader, the search phrase, and the links the plan wants in. If no draft fits the week, or the week has no room, the plan says so and no article goes out. Picking an article is a plan decision, never the card's.

The card then does three passes.

**The edit pass.** Edit, do not rewrite. The draft was written from real work, so the card keeps its claims, its order and its admitted gaps, and brings it to the blog voice: hedged sentences, the non-native English that must not be sanded into marketing prose, no dashes, no hype. Every number needs a source: a PR, an issue, or a rollup in the vault's `Logs/`. A rule I like: the card may never leave an unresolved marker in the text, because merging publishes. Doubts go into the PR description under *Open questions*, with the line.

**The SEO pass.** Title under 60 characters with the search phrase near the start, a description of 120 to 160 characters, a kebab-case slug, tags reused from the published corpus rather than invented. The voice wins over any SEO rule.

**The image pass.** Reuse a fitting image if one exists, else generate one and write a provenance sidecar into the vault with the full prompt. If there is no image key in the runtime, the card removes the image reference, because a missing image breaks the build, and puts the prompt in the PR description so I can make one.

Then the card moves the file from `_drafts/` to its publish folder, sets `published: true` and `status: published`, runs the article linter until it exits clean, and opens the PR.

## The `Publish:` PR

The PR is titled `Publish: <article title>`, and its description starts with the line that matters: *Merging publishes this on t0ha.dev. Merge on Tuesday, not before.* The site has `future: false` and builds only on a push to `main`, so merging before the publish day leaves the article hidden until some later push. The date in the filename is the date.

The description lists what the edit pass changed and why, what the SEO pass did, and the open questions. If there is an open question or a missing image, the PR opens as a draft, so an early merge is harder.

My part is Tuesday: proofread and merge. The effort table gives it 40 minutes to 1.5 hours depending on the article. This is the step the standing rules protect: never merge a PR with a text you have not read.

## Promotion is the week after

An article is promoted the week after it is published, not on the same day. When the next weekly plan runs, it writes a promotion file for the article: one page listing the venues, each with its copy link, its time estimate and a checkbox. The human checklist gets exactly one line pointing at that file, never one line per venue.

The default venue set is small on purpose. Dev.to and Hashnode get cross-posts with a canonical link back. Devtalk gets a rewritten post, and because Devtalk mirrors to the Elixir Forum, an Elixir article reaches both with one submission. ElixirStatus takes Elixir articles only. Topic venues join when the article clearly fits: the {% post_url 2026-12-15-onboarding-emails-in-posthog %} article went to the PostHog community, because it is about PostHog, and to an AI builders' lounge, because most of the setup ran through an agent and an MCP server.

The venues themselves live in a catalog: one note per venue with the canonical facts, written once. A dropped list records what was tried and abandoned, so nobody re-checks Quora every quarter.

On Monday the copies card writes one copy per venue line, at the exact path the promotion file pre-fills. A cross-post copy holds settings only: title, tags, canonical URL. A rewrite copy holds the full text to paste, content first, link last. Then I open the file, open each copy, and paste by hand. The standard pack sums to 40 minutes to an hour, and the venue lines in the file must sum to that range.

Every link carries UTM tags from a fixed campaign list, so the PostHog campaign breakdown does not fragment. Canonical URLs stay clean.

## What still breaks

- The pipeline has a manual heart: the pasting. Copies are pasted by hand into five or so venues, and when a week runs over, the cut order says Medium goes first.
- The card reads the site repo through a fresh clone, and the vault through its own. Two repos, two PRs, and the links between them are by convention.
- A wrong `post_url` link breaks the whole site build. The linter checks the targets, which is why this article's links were checked before you read them.
- And the publish day is a human discipline, not a mechanism. The site cannot stop me from merging on the wrong day; the PR title just begs.

## What is next

Part 4 covers the social pipeline, where the merge does even more: merging the posts PR is what schedules them on Publora, and the Thursday stats close the loop. Part 5 is the monthly newsletter, assembled from the month's merged pull requests.

If you publish with agents too, pls tell me where you keep the human gate. Mine is the merge button, and so far I trust it.
