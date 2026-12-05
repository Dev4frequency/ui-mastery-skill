# Merged Claude UI Mastery Skill (`ui-mastery`)

An Agent Skill that makes an AI assistant design and build premium, animated, accessible user interfaces. It doesn't stop at generic layouts: it researches real references, commits to an art direction, builds from a token system and tested component recipes, and refuses to finish until a quality gate passes.

It works in:
- **Claude:** claude.ai with Skills, Claude Code, and the Claude API.
- **Any agent that can read Markdown instructions.**

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | The complete skill in one file. |
| `README.md` | This guide. |
| `LICENSE` | MIT. |
| `NOTICE.md` | Acknowledgements. |
| `ui-mastery.zip` | Ready-to-upload package for claude.ai. |

`SKILL.md` covers:
- **The loop:** research → art direction → tokens → build → verify.
- **Design sources:** 8 art directions, a token system, a motion system, and 13 copy-paste component recipes (mega menu, sliding tabs, sticky storytelling, bento grid, marquee, spotlight cards, count-up, data table and more), all working without an animation library.
- **Checks:** an anti-pattern list and a scored quality gate.

## Install

**claude.ai**
1. Settings → Capabilities: turn on code execution and file creation; Skills need a paid plan.
2. Customize → Skills → **+** → Upload a skill.
3. Choose `ui-mastery.zip`.
4. Switch it on.
5. In a chat, write: *"Use the ui-mastery skill …"* (prompt starters are in §14 of `SKILL.md`).

**Claude Code**
- Copy the folder to `~/.claude/skills/ui-mastery/` for all your projects, or to `<project>/.claude/skills/ui-mastery/` for one project.
- The folder must be named `ui-mastery`.

**Any other agent:** attach or paste `SKILL.md` as instructions.

## Why the skill name isn't the title
The upload format allows only lowercase letters, numbers and hyphens in a skill's `name`, and the name can't contain the reserved words "claude" or "anthropic". So:
- the **title** is *Merged Claude UI Mastery Skill*;
- the **skill id** is `ui-mastery`.

## Tips for the best results
- **Give it the product's truth:** brand colours, fonts, real data fields, and words that must not change.
- **Pick an ambition level** (§1.1): 2 for app screens, 3 for public pages.
- **Ask it to show the design brief and art direction before building.** Correcting direction early saves cycles.
- **Paste a screenshot of the render** and say "run §11 again". Each cycle raises the score.
- **Let it research** in environments with web access; the reference board is where the originality comes from.

## Publishing on GitHub
1. Create a new repository, for example `ui-mastery-skill`.
2. Put `SKILL.md`, `README.md`, `LICENSE` and `NOTICE.md` at the root.
3. Optionally attach `ui-mastery.zip` to a GitHub Release.
4. Replace `[Your Name]` in `LICENSE` with your name.

## Honest limits
- **No guaranteed outcome.** No instructions can promise one. This skill sets a high default and makes its own quality visible: every hand-off ends with a scored gate and a list of what it could not verify.
- **claude.ai artifacts have a restricted runtime.** The skill is written for it (CSS-only motion, no browser storage, font fallbacks), but the exact library list there can change.
