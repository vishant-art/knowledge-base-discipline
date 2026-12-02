---
name: knowledge-base-discipline
description: Keep a markdown wiki (Obsidian or plain folders) and a short memory index working across Claude Code sessions. An index with a "Doing X? Open Y" table, a how-to page for any job done twice, one short state file per client or project that is overwritten each session, dated research files, and findings saved as soon as they appear. Use for "save this to the wiki", "where did we note that", "start of session", "end of session", "set up a knowledge base".
---

# Knowledge base discipline

Claude Code forgets everything between sessions. What carries over is what you write down and where you put it. This skill keeps that written record small enough to read at the start of every session and complete enough that the next session does not repeat old mistakes.

## When to use

- Setting up a knowledge base for agency or project work.
- Start of a session: deciding what to read before acting.
- During a session: a finding, decision or data pull worth keeping.
- End of a session: updating state so the next session can start cold.
- When the wiki has grown and sessions keep reading too much of it.

Pair it with the [`verify-before-claim`](https://github.com/vishant-art/verify-before-claim) skill, whose step 2 reads what this skill writes.

## The layout

```
wiki/
  _index.md              # open first: "Doing X? Open Y" table + folder map
  clients/
    <client>-STATE.md    # current state, about 50 lines, overwritten each session
    <client>-history.md  # long history, appended, rarely read
  howto/                 # step-by-step methods for repeated jobs
  research/              # dated findings: 2026-01-15-<topic>.md
  standards/             # rules and the mistakes behind them
  archive/               # old pages, with their own index
memory/
  MEMORY.md              # the map: one line per topic, points into the wiki
```

The memory index (the file Claude Code loads every session: your `CLAUDE.md`, or `MEMORY.md` if you use Claude Code's auto memory, which keeps it under `~/.claude/projects/<project>/memory/`) is a map. It is never the store. Each line names a topic and points to the page that holds it.

Why: the memory index is loaded into every chat, so every line costs tokens in every session. Long notes there crowd out the work. Pages in the wiki cost nothing until opened.

## Method

### Start of session

1. Open `_index.md`. Find the task in the "Doing X? Open Y" table.
2. Open only the pages that row names. For client work, the client's state file comes first.
3. If the task is not in the table, search the wiki (grep) for the client, product or tool name before asking the owner anything.

Why: reading the whole wiki burns context and still misses things. One row in a table points to the one page that matters. And asking the owner a fact the wiki already holds is the fastest way to lose their trust.

### During the session

- **Save when it appears.** When a data pull, a decision or a research result exists, write it to the wiki right away. Do not wait for the end of the session.
- **Save agent results before replying.** When a sub-agent returns research, write it to `research/<date>-<topic>.md` first, then summarise it in chat.
- **Correct pages in place.** If you find a page is wrong, fix it and note the date of the fix. Do not add a contradicting note somewhere else.

Why: sessions end without warning (context limits, crashes, the user closes the window). Findings kept only in chat are lost. Owners notice when they have to ask "you are saving this, right?".

### How-to pages

When a job has been done twice, write `howto/<job>.md`:

- What it is for, in one line.
- The exact steps, commands and scripts, with the traps found so far.
- The checks that prove it worked.

Add a row for it in the index table. Next time, the agent follows the page instead of improvising.

Why: the most expensive repeat mistakes come from re-inventing a method that already worked, for example trying a new way to connect a store when a working method was already written down.

### State files

One state file per client or project, about 50 lines, **overwritten** at the end of every session:

```markdown
# <client> state (updated 2026-01-15)
Scope: which accounts, campaigns and markets are ours to touch
Target: store sales / ad spend 5.0 (example)
Delegation: ad changes delegated / propose first
Now: what is running, key numbers for 7d and 3d
Changed this session: object id, before, after, why
Held and why
Open items: what the brand team owes, what we owe
Next check: date, what to look at, conditions waiting on data
```

Long history goes in `<client>-history.md`, appended. The state file links to it.

Why: an appended state file grows to thousands of lines and nobody reads it. Overwriting keeps it current and short; the history file keeps the record.

### Research files

Name them by date and topic: `research/2026-01-15-competitor-reels.md`. Put a one-paragraph summary at the top. Link from the index or the relevant client page.

### Archive

When a page is no longer current, move it to `archive/` and add one line to `archive/index.md` saying what it was and why it was retired. Do not delete.

Why: old pages left in place get read and followed. Deleted pages lose the reason behind a past decision.

### End of session

1. Overwrite the state file(s) you touched.
2. Add any new how-to page and its index row.
3. Add a line to the memory index only if a new topic exists that future sessions need to find.
4. If the session was long, write a short handoff: what was done, what is open, what to read first.

## Privacy rules

- A private wiki that sits inside a repo with a shared remote must never be committed. Add it to `.gitignore`, or keep it outside the repo. A wiki holds commercial notes, disputes and client data.
- No keys or tokens in the wiki or the memory index. Store them in env vars or a password manager and write down only where they live.
- Take a backup before reorganising: `tar czf wiki-backup-<date>.tar.gz wiki/`.
- Before publishing anything derived from the wiki, run the [`client-data-leak-scan`](https://github.com/vishant-art/client-data-leak-scan) skill over it.

## Common traps

- Memory index used as a notebook. It grows past what loads cleanly and buries the rules.
- Appending to a huge sprint or log file instead of the short state file.
- Saving only at the end of the session, after the context has already been cut.
- Two pages that say different things about the same rule. Fix one, archive or redirect the other.
- An index table that points to pages that moved. Check links when you reorganise.

## Worked example

Task: "Run today's ad round for a client."

1. `_index.md` row: "Any client ad work: open `clients/<client>-STATE.md`, then `howto/meta-ad-round.md`."
2. State file says: target 5.0 (example), ad changes delegated, last round raised two ad sets, check both today.
3. Round runs. Mid-session, a stock pull shows a hero product sold out. Written to the state file's open items at once.
4. A sub-agent returns competitor research. Saved to `research/2026-01-15-competitor-offers.md` before the chat summary.
5. End: state file overwritten with today's changes and the next check. Round details appended to `<client>-history.md`. No new memory line needed.

## What good output looks like

- A new session can start client work by reading two pages.
- The memory index stays short (a page or two), with one line per topic.
- Every repeated job has a how-to page and an index row.
- State files are current, dated and about 50 lines.
- Nothing private is in a repo that has a shared remote.
