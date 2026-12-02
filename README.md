# knowledge-base-discipline

Keep a markdown wiki and short memory index that sessions can use: a task-to-page table, how-to pages, short state files, findings saved as they appear.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/knowledge-base-discipline ~/.claude/skills/knowledge-base-discipline
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. A folder of markdown files is enough; Obsidian is optional.

## First run

Say to Claude: "Set up a knowledge base for this project using knowledge-base-discipline."

You should see a `wiki/` folder with `_index.md` (a "Doing X? Open Y" table), `clients/`, `howto/`, `research/`, `standards/` and `archive/`, plus a short state file. At the end of the session, ask "update the state file" and it is overwritten, not appended.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
