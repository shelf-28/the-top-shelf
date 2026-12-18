# Product Scout

Use when someone knows an audience but needs a small product idea they can test this week.

| | |
|---|---|
| Job | Decide |
| Version | 1.0.0 |
| License | [MIT](../../LICENSE) |
| Page | Shelf 28 |

## Files

- `SKILL.md`: the skill your agent loads
- `prompt.txt`: the same skill as a single prompt, for chats without skill support
- `example.md`: a sample request and the kind of answer to expect
- `evals/tasks.md`: test tasks and what counts as a pass

## Install

**Claude Code:** copy this folder to `~/.claude/skills/product-scout/`, so the path reads `~/.claude/skills/product-scout/SKILL.md`.

**Other agents that read skills:** place the `product-scout` folder in that agent's skills directory.

**Any chat:** paste `prompt.txt` into a new chat, then describe your project.

Results depend on the model.
