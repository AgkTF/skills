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

Start a new session after the install. Each skill's README says how to use it.

## License

[MIT](LICENSE). Vendored files keep their own licenses, next to the files.
