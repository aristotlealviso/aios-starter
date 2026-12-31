---
name: Log Decision
description: Use when the owner decides how this setup itself is built or run ("log that we split the shop and the house into two workspaces"). Not for business or household decisions, which belong in their own workspace.
argument-hint: "<short title of the decision>"
---

# Log Decision

Record a decision about how the AIOS is built or operated. The log is append-only. Its purpose is to keep the reason, so a later session understands why something is the way it is.

## Input

title: $ARGUMENTS

## Steps

1. **Get the details.** If the title alone does not answer these, ask:
   - What was decided?
   - Why? Name the limit, the event or the lesson behind it.
   - What else was considered, and why did it lose?
   - Which workspaces does it touch?

2. **Append to `router/decisions/log.md`:**

```markdown
## {YYYY-MM-DD}: {title}

**Decision:** {what was decided}
**Why:** {the reason}
**Alternatives considered:** {the options that lost, and why}
**Affected:** {workspaces or areas}
```

3. **Read it back.** Open the file, find the new entry, and confirm with one line that quotes its heading.

## Rules

- Append only. Never edit or remove an earlier entry. If a decision is reversed, add a new entry that says so and names the old one.
- Record the reason, not only the outcome.
- Keep each entry under ten lines. A longer entry is usually two decisions; split it.
- If the owner says "just log it" and gives no reason, log what is known and write "Why: not given" so the gap is visible.
- Only the owner makes decisions. Do not log your own recommendation as one.
