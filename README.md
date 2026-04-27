# mend-claude-skills

Claude Code skill for the Mend Platform design system — tokens, components, and layout patterns.

## What's in here

| File | Purpose |
|---|---|
| `SKILL.md` | The Claude Code skill file (slash command) |
| `reference/tokens.css` | Full CSS variable set, drop into `:root` |
| `reference/components.md` | HTML/CSS for every component pattern |
| `reference/frames.md` | Detailed descriptions of the three reference screenshots |

## Installing the skill

Copy `SKILL.md` to your Claude Code commands directory:

```bash
cp SKILL.md ~/.claude/commands/mend-design-system.md
```

Then invoke it in any Claude Code session:

```
/mend-design-system Build a KPI tile showing total findings with a delta pill
```

## Contributing

Edit the files in `reference/` for token or component changes, and keep `SKILL.md` in sync with any additions. Open a PR for review.
