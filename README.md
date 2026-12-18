# The Top Shelf

Free skills for AI agents, from Shelf 28 by Auctus Studios.

A skill is a short set of instructions an agent loads when a task calls for it: when to use it, what to ask first, the steps to follow, the lines not to cross and the shape of the answer.

## Skills

| Skill | Job | What it does |
|---|---|---|
| [Product Scout](skills/product-scout) | Decide | Find a product idea you can test. |
| [Art Director](skills/art-director) | Design | Give your agent a visual brief. |
| [Script Room](skills/script-room) | Explain | Turn a niche into a video script. |

## Use a skill

**Claude Code:** copy a skill folder to `~/.claude/skills/`, so the path reads `~/.claude/skills/<skill>/SKILL.md`.

**Other agents that read skills:** place the folder in that agent's skills directory.

**Any chat:** paste the skill's `prompt.txt` into a new chat.

Every skill can also be downloaded as a ZIP from its page on Shelf 28.

## For agents

`index.json` lists every skill with its description and file paths.

## How skills get on the shelf

Each skill is tested against the tasks in its `evals/tasks.md` before release and versioned in `skill.json`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Use, change and share the skills, including commercially. Keep the license notice in copies.
