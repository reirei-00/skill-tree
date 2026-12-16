# skill-tree

A growing set of [Claude Code](https://claude.com/claude-code) skills. Each folder is one skill: a `SKILL.md` file with frontmatter (`name`, `description`) and instructions that Claude loads when the task fits.

## Skills

| Skill | What it does |
| --- | --- |
| [readable-prose](readable-prose/SKILL.md) | Writes or revises prose, including technical documentation, so people can read it on the first pass. It avoids the seven constructions that make AI-generated text hard to process. |

## Install

Clone the repo into your personal skills folder:

```bash
git clone git@github.com:reirei-00/skill-tree.git ~/.claude/skills
```

Or copy a single skill folder into `~/.claude/skills/` (personal) or `.claude/skills/` in a project.

## Adding a skill

1. Make a new folder named after the skill, in kebab-case.
2. Add a `SKILL.md` with `name` and `description` in its frontmatter.
3. Add a row to the table above.

## Credits

`readable-prose` is based on Thomas Hikaru Clark, Matias B. Martin and Kyle Mahowald (2026), [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162) Examples marked *(paper)* in that skill are the authors' own illustrations from the paper; the other examples were written for the skill.

## License

[MIT](LICENSE)
