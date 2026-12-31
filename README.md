# AIOS starter

A folder layout for running several businesses or parts of your life with Claude Code, without one area's context leaking into another.

"AIOS" here means an AI operating system in the loose sense: a set of plain files that tell an assistant who you are, what each area owns, and where work goes. There is no app to install. It is Markdown, folders and a few skills.

## The idea

One assistant with one giant instruction file gets worse as you add to it. It loads everything for every question, mixes up which "client" or "budget" you mean, and can carry private details into public work.

This starter splits things up:

- A **workspace** is one area you run: a business, a side project, your household. It has its own instructions, context and outputs.
- The **router** sits above them. It reads a request, decides which workspace owns it, hands it over, and returns the answer with a label. It does not answer workspace questions itself.
- **Shared** files hold the few things every workspace needs: your public facts, the list of tools you can reach, and skills used in more than one place.

```
you: "add 6 dozen rolls to Friday's cafe order"
        |
     router         classifies: this is the bakery's
        |
   bakery-aios      reads its own context, does the work
        |
"[Bakery] Added. Friday's wholesale total is now 20 dozen."
```

## Layout

```
aios-starter/
├── CLAUDE.md                     entry point: tells a session to act as the router
├── router/
│   ├── CLAUDE.md                 the workspace table, routing signals and rules
│   ├── .claude/skills/
│   │   ├── route/                classify a request and dispatch it (the default)
│   │   ├── dispatch/             go straight to a named workspace
│   │   ├── list-workspaces/      show what exists and what is in use
│   │   └── log-decision/         record why the setup is built the way it is
│   ├── decisions/log.md          append-only decision log
│   └── data/routing-log.md       one line per routed request
├── shared/
│   ├── brand.example.md          your public facts, voice and "never publish" list
│   ├── connections.example.md    every outside tool and how it is reached
│   └── skills/log-agent/         write a handoff row to Notion at session end
├── bakery-aios/                  example business workspace
│   ├── CLAUDE.md
│   ├── context/
│   └── outputs/
└── home-aios/                    example private workspace
    ├── CLAUDE.md
    ├── context/
    └── outputs/
```

The two workspaces are invented examples. They show one business area and one private area, because the boundary between those two is the part most worth getting right.

## Setup

You need [Claude Code](https://code.claude.com). Notion is optional and only used by the log skill.

1. **Copy the starter** into a new private repository of your own.
2. **Rename the workspaces.** Change `bakery-aios` and `home-aios` to your own areas, keeping the `-aios` ending. Add more by copying a folder.
3. **Edit the router table.** In `router/CLAUDE.md`, update the workspace table, the short names, the prefixes and the routing signals. This table is the only way the router knows what exists.
4. **Write each workspace's `CLAUDE.md`.** Say what it owns, what it does not, which context file to read first, and its rules. Keep it short. Put facts in `context/` files and load them only when a task needs them.
5. **Fill in the shared files.** Copy `shared/brand.example.md` to `shared/brand.md` and `shared/connections.example.md` to `shared/connections.md`, then replace the example content. The `.gitignore` leaves both real files untracked by default.
6. **Make the skills available.** Claude Code loads project skills from `.claude/skills/` in the folder a session starts in. Either start sessions in `router/`, or link the skill folders into a `.claude/skills/` folder at the root and in each workspace:

   ```bash
   mkdir -p .claude/skills
   ln -s ../../router/.claude/skills/route .claude/skills/route
   ln -s ../../shared/skills/log-agent .claude/skills/log-agent
   ```

7. **Optional: set up the log.** Open `shared/skills/log-agent/SKILL.md`, create the Notion database it describes, and replace the placeholders.

## Daily use

Start Claude Code at the root and ask in plain words. The router picks the workspace:

```
> what wholesale orders are still unconfirmed for Friday?
[Bakery] Two of four accounts have not confirmed...
```

When you already know where something goes, skip the classification:

```
> /dispatch home list the bills due this week
```

To work inside one area for a whole session, start Claude Code in that workspace's folder. The router is skipped and only that workspace's instructions load.

Other things worth doing:

- `/list-workspaces` now and then, to see which areas are in use.
- `/log-decision` whenever you change how the setup works, so the reason is kept.
- Read `router/data/routing-log.md` once a month. Where the router guessed wrong, fix the signals.
- `/log-agent` at the end of a working session, if you set up the Notion log.

## Rules the starter is built on

1. **The router routes.** It never answers on behalf of a workspace.
2. **No bleed.** Context from one workspace stays out of another unless you ask for a combined answer.
3. **Private stays private.** A private workspace's contents do not go into business work, public posts, shared databases or outside services unless you ask for exactly that.
4. **Unclear means ask.** One short question beats an answer from the wrong workspace.
5. **Nothing leaves without a yes.** Sending, posting, ordering and paying wait for you.
6. **Read it back.** Nothing is reported as saved until it has been read back from where it was written.

## Before you put your own copy on GitHub

Your filled-in version will hold business details and may hold personal ones. Keep that repository private. Never commit secrets; record where a credential is kept, not the credential. If you ever want to share your setup publicly, copy the structure into a fresh repository and rewrite the examples, the way this starter was made.

## License

MIT. See `LICENSE`.

Built by Ace Alviso, [Jubilee AI Solutions](https://jubilee-solutions.com).
