# hwarang-skills

Personal Claude Code skill collection. General-purpose skills that aren't tied to a specific project or vault.

## Skills

| Skill | Purpose |
|-------|---------|
| `skill-optimizer` | Autoresearch-style evolutionary loop to evaluate and improve any Claude Code skill via binary evals + mutation + keep-or-discard |
| `review-answer` | Self-critique the previous answer and produce an improved version |
| `ui-polish` | Audit component styling against 12 UI polish techniques and propose fixes |
| `jira-convert` | Convert a Markdown file into Jira Wiki Markup and print it to the chat (no file output) |

## Install

```
/plugin marketplace add https://github.com/JunHyeongLee92/hwarang-skills
/plugin install hwarang-skills
/reload-plugins
```

Skills become available as:
- `/hwarang-skills:skill-optimizer`
- `/hwarang-skills:review-answer`
- `/hwarang-skills:ui-polish`
- `/hwarang-skills:jira-convert`

Or invoke via natural language — each skill's `description` handles intent matching.

## License

MIT
