# Art Director

Use when a rough request needs to become a clear design brief for a screen, thumbnail or flyer.

| | |
|---|---|
| Job | Design |
| Version | 1.0.0 |
| License | [MIT](../../LICENSE) |
| Page | Shelf 28 |

## Files

- `SKILL.md`: the skill your agent loads
- `prompt.txt`: the same skill as a single prompt, for chats without skill support
- `example.md`: a sample request and the kind of answer to expect
- `evals/tasks.md`: test tasks and what counts as a pass

## Install

**Claude Code:** copy this folder to `~/.claude/skills/art-director/`, so the path reads `~/.claude/skills/art-director/SKILL.md`.

**Other agents that read skills:** place the `art-director` folder in that agent's skills directory.

**Any chat:** paste `prompt.txt` into a new chat, then describe your project.

Results depend on the model.
