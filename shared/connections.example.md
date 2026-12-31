# Connections (example)

Copy this file to `connections.md` and keep it current. It lists every outside tool this setup can reach, so a session checks here before it says "I can't do that".

Do not write secrets in this file. Record where a credential is kept, never the credential.

| Tool | Used for | How it is reached | Credential location | Last checked |
|---|---|---|---|---|
| Notion | Project status and the agent log | Notion connector | Managed by the connector | {YYYY-MM-DD} |
| Email | Reading and drafting; never sending without a yes | Mail connector | Managed by the connector | {YYYY-MM-DD} |
| Website host | Deploying the shop's site | `git push` to the site's repository | Host account, owner signs in | {YYYY-MM-DD} |
| Image tool | Product photos for posts | API script you keep in a `shared/scripts/` folder (create it when you need one) | Environment variable set outside the repository | {YYYY-MM-DD} |

## Rules

- A tool that is not in this table is treated as not available. Ask the owner before adding one.
- When a tool fails, say which one and what it answered. Do not switch to another tool without saying so.
- Update "Last checked" when you confirm a tool still works.
