# Team standards

A Claude skill with our coding standards. Claude uses it to write, document and review code the same way in every project.

It covers:

- **Frontend:** where components, pages, hooks and services go, plus data fetching, errors, money, types and forms
- **Docs and tests:** clear comments, the `docs/` folder and test outlines
- **Review:** checking code against these rules

## Install

### Claude Code: all your projects

Mac, Linux, WSL or Git Bash:

```bash
git clone https://github.com/hassan402-paymentrequired/code-structure-standard.git
mkdir -p ~/.claude/skills
cp -r code-structure-standard/skills/team-standards ~/.claude/skills/
```

### Claude Code: one project, shared with the team

Clone this repo as above. Then, from the root of your project, copy the skill in and commit it. Change the first path to where you cloned this repo:

```bash
mkdir -p .claude/skills
cp -r ../code-structure-standard/skills/team-standards .claude/skills/
git add .claude/skills/team-standards
git commit -m "Add team standards skill"
```

Everyone who pulls the project then gets the skill.

### Claude app

1. Zip the `skills/team-standards` folder.
2. Upload the zip where you manage your skills in Claude. On a work account, your organization's settings may control this.

## Use

Start a new Claude Code session after installing. Claude picks the skill up by itself when the task fits, or you can call it with `/team-standards`. For example:

- "Build the customers page"
- "Review my current diff against our standards"
- "Write the comment and tests for this job"

If a project's own `docs/` folder or `CLAUDE.md` says something different, the project's rule wins.

## Update

From your clone of this repo:

```bash
git pull
rm -rf ~/.claude/skills/team-standards
cp -r skills/team-standards ~/.claude/skills/
```

For a project copy, replace `.claude/skills/team-standards` the same way and commit it.

## Change a rule

1. Agree on the change with the team.
2. Edit the matching file in `skills/team-standards/references/`.
3. Open a pull request so the change is reviewed.

Rules marked as pending are not approved yet. Try them on one feature, review the result and document it before using them elsewhere.
