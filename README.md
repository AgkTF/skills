# Agent skills

Skills for AI coding agents. Each skill has its own folder.

| Skill | Purpose |
| --- | --- |
| [`review-page`](review-page/) | Open a Markdown file as a page in your browser, comment on it, and send your decision back to the agent. |

## Install

With the [skills CLI](https://github.com/vercel-labs/skills) (needs Node.js):

```bash
npx skills add AgkTF/skills --skill review-page --global --agent claude-code
```

With Git:

```bash
git clone https://github.com/AgkTF/skills ~/agk-skills
mkdir -p ~/.claude/skills
ln -s ~/agk-skills/review-page ~/.claude/skills/review-page
```

To pin a version, clone its tag:

```bash
git clone --branch v1.1.0 https://github.com/AgkTF/skills ~/agk-skills
```

Start a new session after the install. Each skill's README says how to use it.

## Versions

The repository has one version for all its skills, in the tag `v<major>.<minor>.<patch>`. Each
version has a [release](https://github.com/AgkTF/skills/releases) with its notes. Each skill's
`CHANGELOG.md` lists the changes to that skill.

- Major: a change in any skill that breaks a caller. Examples: a reply format that agents parse,
  or a command-line flag removed or changed.
- Minor: a new feature. Examples: a page feature, or a new optional flag.
- Patch: anything else.

## License

[MIT](LICENSE). Vendored files keep their own licenses, next to the files.
