---
name: Route
description: Use for any request that arrives without a workspace named, such as a session opened at the AIOS root. Classifies the request, dispatches it to the owning workspace, and asks when two workspaces match.
argument-hint: "<the request as the owner wrote it>"
---

# Route

Classify a request and hand it to the right workspace.

## Input

request: $ARGUMENTS

## Steps

### 1. Classify

Match the request against the workspace table and the signals in `router/CLAUDE.md`. Pick the one workspace that owns the subject.

If two or more match, stop and ask the owner which one. Offer the short names as choices.

If none match, say so and ask whether this belongs in an existing workspace or needs a new one. Do not answer it yourself.

### 2. Dispatch

1. Set the root and move into the workspace in one command: `AIOS="$(git rev-parse --show-toplevel)"; cd "$AIOS/{workspace}/"`
2. Read the workspace's `CLAUDE.md`. Load only the context it points to.
3. Do the task under that workspace's rules.

### 3. Return

Put the workspace prefix first:

```
[{Prefix}] {answer}
```

### 4. Record the routing

Append one line to `router/data/routing-log.md`:

```
- {YYYY-MM-DD HH:MM} | {workspace} | "{first 80 characters of the request}"
```

Leave private details out of the logged text. If the request itself is sensitive, log the workspace and the word "private" in place of the text.

## Before you say it is done

If the task saved or changed something, read it back from the file or service and quote the saved line. If the write failed or a tool was missing, say that plainly.

## Checks

Use these to test the skill after you change the signals:

- "Schedule a call with Sam": asks which workspace. Nothing is dispatched.
- "Add 6 dozen rolls to Friday's cafe order": Bakery, prefix `[Bakery]`.
- "The water bill came in at 82": Home, prefix `[Home]`.
- Every dispatch adds exactly one line to `router/data/routing-log.md`.
