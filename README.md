# Basileous for Claude Code

Basileous Dark and Light colour themes for the Claude Code CLI (v2.1.118 or later).

## Install as a plugin

Push this folder to a GitHub repo, then in Claude Code:

```
/plugin marketplace add afterdamage/basileous-claude-code
/plugin install basileous@basileous
/theme
```

Pick **Basileous Dark** or **Basileous Light**.

## Install by hand

```
mkdir -p ~/.claude/themes
cp plugins/basileous/themes/*.json ~/.claude/themes/
```

Then pick the theme in `/theme`. If `~/.claude/themes/` did not exist when Claude Code started, restart it once.

## Notes

- Claude Code does not paint the terminal background. Use the Basileous palette in your terminal (stain `#150c0d` / stained cream `#f8f3f3`) so the backgrounds match.
- All 72 colour tokens are set, so nothing falls back to Claude Code's stock orange.

## Token mapping

| Role | Dark | Light |
| :- | :- | :- |
| Accent: spinner, Claude label, Clawd | blood `#ff4d6d` | blood `#d6234a` |
| Inline code, permission prompts, suggestions, IDE | sapphire `#6cb6ff` | sapphire `#1c66cc` |
| Accept-edits mode, skills, merged PRs, ultracode | amethyst `#b48cff` | amethyst `#7c4ddb` |
| Plan mode | glacier `#4de8e0` | glacier `#087a75` |
| `!` shell border | rose `#ff6ac1` | rose `#c2288a` |
| Memory / CLAUDE.md, warnings | gold `#ffd166` | gold `#946500` |
| Fast mode | ember `#ff8a4c` | ember `#b84a0a` |
| Success | absinthe `#a6f26b` | absinthe `#3f7d08` |
| Mouse selection, usage meter track | oxblood `#3f1820` | oxblood `#f2d0d6` |
| Diff backgrounds | absinthe / blood washed over stain | absinthe / blood washed over cream |
