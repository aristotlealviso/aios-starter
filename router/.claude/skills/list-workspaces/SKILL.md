---
name: List Workspaces
description: Use when the owner asks which workspaces exist, what each one owns, or says "list workspaces".
---

# List Workspaces

Show every workspace, its state and what it owns.

## Steps

1. From the AIOS root, list the folders whose names end in `-aios`.
2. For each, read the first 30 lines of its `CLAUDE.md` to get its title and what it owns.
3. Work out its state from what is on disk:
   - **Active:** has a `CLAUDE.md`, at least three files in `context/`, and something in `outputs/` from the last 30 days
   - **Set up:** has a `CLAUDE.md` and context, with no recent output
   - **Stub:** the folder exists with little or nothing in it
4. Compare the folders with the table in `router/CLAUDE.md`. Report any folder missing from the table and any table row with no folder.
5. Print:

```
WORKSPACES

bakery-aios   Active   menu, orders, suppliers, staff, website
home-aios     Set up   budget, bills, calendar, maintenance

Not in the router table: (none)
Latest output: {date and file of the newest file in any outputs/ folder}
```

Report what the files show. Do not mark a workspace Active because it ought to be.
