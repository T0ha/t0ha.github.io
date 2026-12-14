---
layout: post
locale: en_US
title: "Onboarding Emails in PostHog: What I Got Wrong First"
description: Notes from setting up onboarding reminder emails for Camelot in PostHog, with the copy kept in my vault. What worked, what broke, and what the first send looked like.
image: "/assets/images/posts/onboarding-emails-in-posthog/hero.png"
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

{% picture "{{page.image}}" --alt One of the Camelot onboarding emails, rendered at email width %}

[Camelot](https://camelotai.tech) has about fifteen real users. Almost nobody got to the end of setup.

Setup is four steps: connect GitHub, add an API key for the agent, create a project, create a task. The app already sends an event to PostHog for each step. So I decided to send the reminders from PostHog too. No new tool.

It took longer than I thought. Here is what I did, in order, and where I hit the bugs.

<!-- TODO(human): I wrote this in your voice from the session. Read it once as yourself and fix anything that is not how it happened. -->

## Events first

The app sends `user_signed_up`, `github_installation_linked`, `claude_token_added`, `project_created` and `task_created`. It also sets a person property, `onboarding_next_step`, with the first step a user has not done yet. So "stuck at GitHub" is a filter on one property. No joins.

The catch: anybody who registered before tracking started has none of this. Seven of my fifteen had no events at all, because they were imported or signed in before the events existed.

I fixed it with one `$set` event per user from the production database, with the user id as `distinct_id`. I did not send fake sign-up events. The workflow starts on `user_signed_up`, and I did not want it to fire for everybody at once.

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

## Not finished

The workflow is still a draft. I want to send a real test to myself first, and retake two screenshots. People who are halfway through setup also will not get anything until they sign in again, because the workflow starts on a sign-in.

<!-- TODO(human): check the workflow status before publishing and update this section. Also check what happened with the first broadcast (replies, unsubscribes) if you have numbers by then. -->

The process is going on. If you send onboarding emails from PostHog too, pls tell me what I missed.
