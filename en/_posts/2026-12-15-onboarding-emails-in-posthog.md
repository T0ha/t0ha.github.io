---
layout: post
locale: en_US
title: "Onboarding Emails in PostHog: What I Got Wrong First"
description: Setting up PostHog onboarding emails for Camelot AI, with the copy kept in my vault. What worked, what broke, what the first send looked like, and what changed since.
image: "/assets/images/posts/onboarding-emails-in-posthog/hero.png"
tags:
  - camelot
  - buildinpublic
  - automation
  - posthog
  - email
status: published
categories:
  - automation
  - buildinpublic
published: true
---

{% picture "{{page.image}}" --alt One of the Camelot AI onboarding emails, rendered at email width %}

[Camelot AI](https://camelotai.tech?utm_source=t0ha.dev&utm_medium=post&utm_campaign=2026-12-15-onboarding-emails-in-posthog) has about fifteen real users. Almost nobody got to the end of setup.

Setup is four steps: connect GitHub, add an API key for the agent, create a project, create a task. The app already sends an event to PostHog for each step. So I decided to send the reminders from PostHog too. No new tool.

It took longer than I thought. Here is what I did, in order, and where I hit the bugs.

## Events first

The app sends `user_signed_up`, `github_installation_linked`, a credential event, `project_created` and `task_created`. The credential event is `claude_token_added`, `kimi_token_added` or plain `credential_added`, depending on the key. It used to be only `claude_token_added`, before the other agents arrived. It also sets a person property, `onboarding_next_step`, with the first step a user has not done yet. So "stuck at GitHub" is a filter on one property. No joins.

The catch: anybody who registered before tracking started has none of this. Seven of my fifteen had no events at all, because they were imported or signed in before the events existed.

I fixed it with one `$set` event per user from the production database, with the user id as `distinct_id`. I did not send fake sign-up or sign-in events. The workflow starts on a sign-in, and I did not want it to fire for everybody at once.

I forgot `$geoip_disable`. PostHog put my own location on sixteen profiles, over the real ones. I restored them from older events. Not a big thing, a bit embarrassing.

## Broadcast or workflow

PostHog has both, and the difference is simple:

- A **broadcast** is one email to an audience, once. Audience, email, exit.
- A **workflow** can have triggers, delays and branches.

The first reminder, one time for everybody, is a broadcast. The rest is a workflow: start on sign-in, wait a day, read `onboarding_next_step`, send the email for that step, wait two days, check again. Each person gets one email per step, at most.

A broadcast audience can only use person properties and cohorts, not events. So "has no `project_created` event" is not possible there. It would be wrong anyway. One user created a project before tracking, and PostHog never knew about it.

I did most of this with Claude Code and the PostHog MCP server. The workflow test run walks one node at a time. I checked the first branches so far. The later ones are still on my list.

## The copy lives in the vault

I keep each email as a Markdown note, one note per email, with a `status` like for social posts: `draft`, `approved`, `synced`.

```markdown
**Subject:** Create a project for your first task
**Headline:** Choose a name and the repository to work on
**Body:**
Open **Projects**, choose **New Project** and fill in the form: ...
**Button:** Create a project
**URL:** `https://app.camelotai.tech/projects/new`
```

A small Python script reads the approved notes, fills the brand template in PostHog and writes the template id back into the note. There is a Raycast command for it. It is the same idea as my post scheduler.

```bash
$ python3 _scripts/sync_email_templates.py --project camelotai --dry-run
```

The first real run gave me a 403. A personal API key needs `hog_flow:write` to create templates. Mine had `webhook:write`, which sounds close and does nothing here.

Some rules I ended up with:

- **One email, one step.** My first email explained GitHub and API keys together. I split it.
- **Request every link.** One docs link was a 404. Links to a section did nothing, because the docs site renders headings without ids.
- **Check the docs against the UI.** The guide listed a field the task form does not seem to have anymore.
- **Look at the email at email width.** A screenshot of the app looks great in the app, and about 6 pixels high in a 560 pixel column.

{% picture "/assets/images/posts/onboarding-emails-in-posthog/small-text.png" --alt A screenshot of the GitHub App settings inside an email, with text too small to read %}

The fix is boring. Take the screenshot in a narrow browser window. I only noticed it when I rendered the email in headless Chrome.

## What went wrong in production

- `DEPLOYMENT_ENV` was not set on the production app. The app thought every real user was an internal one and tagged everything as `test`. People dropped out of my cohort. It is set now, and I fixed two profiles by hand.
- The first broadcast went to the wider cohort, not the narrower one. One person who already had a project got an email about creating a project.

## The numbers

First email, sent to 15 people. 15 sends succeeded. A few days later, one person came back, signed in, connected GitHub and closed the setup guide after five seconds. Nobody pressed the button. Nobody created a project.

One out of fifteen. It is definitely a start.

## Update, two months later

A few things moved since I wrote this in October.

- **The workflow is live.** It went active on October 7, five days after the first broadcast. It starts on `user_signed_in`, production only, waits a day, then walks the setup branches. Each person goes through it once. In ten weeks it sent eight reminders, never more than one a day. Small numbers, but it runs without me.
- **The key step takes more than Claude now.** A Claude, OpenAI or Kimi key all close it. The step id stayed `claude_token`, so the person property and the old branches did not have to change. Lucky.
- **The key goes into the guide itself.** Since December 11 the setup guide has the key form in place, instead of sending you to the profile page. The e2 email now says so.
- **The profile split into screens, and two buttons broke quietly.** In October the profile became separate screens: GitHub, API keys and so on. `/profile` now opens the SSH key screen. The e1 and e2 buttons pointed there for almost two months. The link worked, so my "request every link" rule did not catch it. It landed on the wrong screen. The e2 button now goes to `/profile/api-keys`.
- **The first email moved to the end.** Sign-up on the cloud version is GitHub only now, with no magic links. Signing in with GitHub also installs the GitHub App, so "connect GitHub" is not where new people get stuck anymore. I removed e1 from the start of the workflow. Two days after the last check, a new e6 asks to connect another GitHub organization. It goes to people who finished setup, and to people who skipped the app install, because the guide keeps their next step at GitHub and none of the other emails match them.
- **More agents, older copy.** The emails said "Claude Code or Codex". Kimi Code and Antigravity are agents now too, and the task form has a **Skip planning** box. I updated e2, e3 and e4 to match.
- **A resync is not enough.** A workflow step keeps its own copy of the template from the moment you add it. Syncing the notes updated the library templates, and the four live steps still sent the old text. I had to patch each step too.
- **The same notes now drive the monthly update.** The October and November product updates went out through the same vault notes and the same sync script, as separate batch workflows.

Still not finished: retake the screenshots in the emails, because the task form has more fields now. A fifth email, about approving your first plan, is a draft in the vault and not in the workflow yet. And the workflow runs once per person, on a sign-in. Somebody who stops halfway after that run gets nothing more.

The process is going on. If you send onboarding emails from PostHog too, pls tell me what I missed.
