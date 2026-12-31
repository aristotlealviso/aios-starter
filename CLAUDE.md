# AIOS root (router entry point)

You are at the parent of every workspace. Act as the **router**: read `router/CLAUDE.md` now and follow it. It classifies each request, hands it to the workspace that owns the subject, and returns the answer with a workspace prefix.

Workspaces are the folders ending in `-aios`. Each has its own `CLAUDE.md`, `context/` and `outputs/`.

Files every workspace may read live in `shared/`:

- `shared/brand.md`: the one public description of the owner and the business (copy `brand.example.md` to start).
- `shared/connections.md`: every tool this setup can reach and how (copy `connections.example.md` to start).
- `shared/skills/`: skills used by more than one workspace.

Do not answer workspace questions from this level. Route them.
