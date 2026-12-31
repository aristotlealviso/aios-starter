# Decisions

How this setup is built and run, and why. Append only. Newest entries at the bottom. Add entries with `/log-decision`.

## 2026-01-05: Keep the shop and the household in separate workspaces

**Decision:** The bakery and the household each get their own workspace. The router decides which one a request goes to.
**Why:** In one shared folder, a question about "the oven" pulled in both the shop's equipment notes and the kitchen repair history, and a budget summary mixed business and household spending.
**Alternatives considered:** One workspace with subfolders (context still loaded together); two unrelated folders with no router (every session had to be told where it was).
**Affected:** bakery-aios, home-aios, router

*This is a sample entry. Delete it when you log your first real decision.*
