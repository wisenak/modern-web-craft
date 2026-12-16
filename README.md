# modern-web-craft

A Claude skill for building a distinctive, modern website when the person directing
the work is a designer, not a developer.

It is a **method**, not a template. You bring the taste; Claude builds, measures and checks.

**Example built with this method:** [nak.plus](https://nak.plus)

## What it does differently

- **Starts from real references.** You name sites you like and what you like about each.
  Claude reads their actual code and borrows exact values (type sizes, timing, scroll speed),
  not just the look.
- **Uses current code.** Claude's built-in knowledge of libraries is out of date. The skill
  makes it check current versions and official docs before writing code.
- **Gives you sliders, not code.** Every visual is a live preview with a control panel.
  You tune it by hand and press Save. Your saved values are never reset.
- **Verifies before saying "done".** In your real browser, at your window size and on a
  phone size, with evidence.
- **Deploys safely.** One site at a time, never from a stale copy, checked live afterwards.
  Control pages that can change the live site are locked behind a login.
- **Keeps it light and editable.** SVG for anything drawn, AVIF for photos with the
  original as fallback, quality measured rather than guessed.
- **Gets found.** Sitemap, per-page descriptions, link previews, structured data, llms.txt,
  and an audit of the finished code for outdated patterns.

## Install

Claude Code:

```
git clone https://github.com/wisenak/modern-web-craft ~/.claude/skills/modern-web-craft
```

Claude apps (claude.ai, desktop): download this repository as a ZIP (Code > Download ZIP), open your skills list
(https://claude.ai/customize/skills/yours), click Add, and upload the ZIP.
Code execution must be on (Settings > Capabilities).

## Use

Ask Claude to build or redesign a website, landing page or interactive web visual.
The skill starts by asking for your references.

## Contents

```
modern-web-craft/
  SKILL.md
  README.md
  LICENSE
  references/
    01-references-first.md
    02-current-code.md
    03-preview-and-control-panel.md
    04-effects.md
    05-verify.md
    06-deploy.md
    07-images-and-media.md
    08-findable-and-modern.md
```

## License

MIT. See [LICENSE](LICENSE).
