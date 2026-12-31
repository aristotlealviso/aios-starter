---
name: Dispatch
description: Use only when the owner names the workspace and the task ("dispatch bakery weekly-orders"). Skips classification.
argument-hint: "<workspace> <task or skill> [details]"
disable-model-invocation: true
---

# Dispatch

The owner has said which workspace should do the work. Do not classify.

## Input

- workspace: $1, a folder name or a short name from the table in `router/CLAUDE.md`
- task: $2, a skill in that workspace or a plain description
- details: everything after that, passed through unchanged

## Steps

1. Resolve the short name to a folder using the table in `router/CLAUDE.md`. If it matches nothing, list the valid names and stop.
2. `AIOS="$(git rev-parse --show-toplevel)"; cd "$AIOS/{workspace}/"`
3. Read the workspace's `CLAUDE.md`, then run the task with the details.
4. Return the answer with the workspace prefix.

## Example

`/dispatch bakery weekly-orders` runs the weekly orders task in `bakery-aios/` and returns `[Bakery] ...`.
