---
name: Log Agent
description: Use at the end of any session that did real work, or when the owner says "log it". Writes one handoff row to a Notion database so the next session, or another assistant, can see what was done and what comes next.
argument-hint: "[Type] [what happened]  (optional; drafted from the session if empty)"
---

# Log Agent

Sessions forget. This skill leaves one row per task in a Notion database, so work done here is visible to the next session and to any other assistant that reads the same log.

It needs a Notion connector (or MCP server) that can query a database, create a page and update a page.

## Set this up once

Create a Notion database called anything you like (for example "Agent Log") with the properties under "Fields", and connect it to your Notion integration. Then fill in the values below. Until you do, the skill stops and tells the owner it is not set up.

- Agent Log database: `YOUR_AGENT_LOG_DATABASE_ID`
- Projects database (optional): `YOUR_PROJECTS_DATABASE_ID`
- Agent name written on each row: `YOUR_AGENT_NAME` (for example "Claude Code, laptop")

## Input

input: $ARGUMENTS. An optional Type and short description. If empty, draft the row from what this session did.

## Fields

Use these exact names. Do not add others.

| Property | Type | What goes in it |
|---|---|---|
| `Entry` | Title | A short name for what was done. Add "(for {who})" when it is a handoff. |
| `Date` | Date | The day the work was done |
| `Agent` | Select | The agent name from the setup section |
| `Type` | Select | Completed, Progress, Decision, Blocked or Handoff |
| `Project` | Relation | One row in the Projects database (optional) |
| `Summary` | Text | One to three sentences. Facts only: what happened, not what is planned. |
| `Next step` | Text | Who does what next. Empty only when nothing is left. |
| `Link` | URL | Where the result lives (a page, a live site, a repository). Optional. |

How to pick the Type:

- **Decision** only when the owner made the call. Never for your own recommendation.
- **Handoff** when someone else should continue. Name them in Next step.
- **Blocked** when the work cannot move until the owner acts.

## Project map

Map each workspace to its row in the Projects database. Replace the placeholders.

| Work | Projects row |
|---|---|
| `bakery-aios` | `YOUR_BAKERY_PROJECT_PAGE_URL` |
| `router`, the setup itself | `YOUR_SETUP_PROJECT_PAGE_URL` |
| `home-aios` | none. See Privacy. |

If the work fits no row, leave Project empty. Never create a Projects row from this skill.

## Steps

1. **Privacy gate.** Decide whether this work may be logged at all, and at what level of detail. See Privacy.
2. **Draft the row** from the session: what changed, where it lives, who is next. Use the owner's own words where they gave them.
3. **Look for today's row on the same task.** Query the log for rows where `Date` is today and `Agent` is this agent. If one covers the same piece of work, update that row. One row per task, not one per step.
4. **Write it.** Create the page in the Agent Log database, or update the existing row.
5. **Update the project** only if its status or open items really changed.
6. **Read it back.** Fetch the row you wrote and quote its Entry and Next step in your reply, with the link.

## Privacy

- Never log passwords, keys, tokens, account numbers, balances, amounts owed, health details or family details.
- **Private workspaces** (here, `home-aios`) are not logged by default. If the owner asks, log one generic row such as "Household admin session; details are local", with Project empty and nothing specific.
- People: a first name and a role is enough for a business contact. No contact details.
- Money: tool and subscription costs are fine. Business or household finances are not.
- When unsure, log less and point to the local file.

## When to run

- Once at the end of any session that changed files, published something or handed work off. Skip sessions that only answered questions.
- When the owner says "log it".

## Before you say it is logged

Fetch the row again and quote the saved Entry. If the Notion tools are not available or the write failed, say so plainly and give the owner the row text to paste. Never report "logged" because you meant to.
