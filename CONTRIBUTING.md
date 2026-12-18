# Adding or changing a skill

Every skill on the shelf meets the same standard. Changes come in as pull requests and are merged by a person.

## Folder layout

```
skills/<id>/
  SKILL.md        the skill, with name and description frontmatter
  prompt.txt      the same skill as one prompt
  example.md      a sample request and answer
  skill.json      id, name, version, license, job, card text and demo
  README.md       install steps and file list
  evals/tasks.md  test tasks and pass checks
```

`<id>` is lowercase words joined by hyphens and matches `name` in SKILL.md.

## SKILL.md sections

1. Frontmatter: `name` and a one-line `description` that says when to use the skill.
2. `## Ask first`: what the skill needs before it starts.
3. `## Workflow`: numbered steps.
4. `## Rules`: lines the skill will not cross.
5. `## Output`: a table showing the shape of the answer.

## Quality bar

- At least three test tasks in `evals/tasks.md`: one full request, one with missing details and one that pressures the skill to break a rule.
- Every task passes before release. Record the run in `evals/results.md`: date, model and pass or fail per check.
- Examples come from real runs, not invented answers.
- No invented numbers, quotes, demand or income claims.

## Versions

Use `MAJOR.MINOR.PATCH` in `skill.json`: patch for wording fixes, minor for new steps or rules, major when the output changes shape. Add a line to `CHANGELOG.md` for each release.

## After merging

Update `index.json` and sync the site so the skill appears on Shelf 28.
