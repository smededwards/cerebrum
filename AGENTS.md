# Agents

## Markdown Workflow

After editing Markdown files, format the changed files with Athena's Markdownlint configuration, then run Athena's Cerebrum checker against the live vault. From the Athena repository:

```sh
npx --yes markdownlint-cli2 --fix --config .markdownlint-cli2.jsonc "$HOME/Obsidian/Cerebrum/path/to/changed-file.md"
python3 .agents/scripts/check-cerebrum.py "$HOME/Obsidian/Cerebrum"
```

Pass each changed Markdown path to the lint command. Review its fixes, then rerun the checker after any resulting frontmatter changes.
