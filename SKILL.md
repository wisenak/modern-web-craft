---
name: modern-web-craft
description: A method for building a distinctive, modern website with Claude when the person directing it is a designer, not a developer. Starts from real reference sites, checks current libraries instead of trusting Claude's memory, builds live preview pages with a control panel the person tunes by hand, verifies in a real browser, and deploys safely. Use when someone wants to design and build a website, landing page or interactive web visual with Claude.
---

# Modern web craft

A way of working, not a template. It was used to build nak.plus (https://nak.plus),
a portal whose glass tiles, refraction and scroll feel were tuned by a designer who
does not write code. Follow the steps in order. Each step has a reference file with
the details.

## Who does what

- **The person decides.** Look, motion, copy and every value that is visible on the page.
- **Claude builds, measures and checks.** Claude proposes; it never settles a visible
  value silently. Any value Claude picks is reported as "mine" until the person accepts it.
- **The person's eyes judge motion.** Claude can only check still frames. Never call a
  motion "smooth" or "natural" on its own authority.

## The steps

1. **References first** (`references/01-references-first.md`)
   Collect sites the person likes, write down exactly what they like in each one
   (and what they do not), then read the real code of those sites before building.
2. **Current code, not remembered code** (`references/02-current-code.md`)
   Claude's knowledge of libraries and browser features is months or years old.
   Look up the current version and the official docs before writing code that depends on them.
3. **Preview page with a control panel** (`references/03-preview-and-control-panel.md`)
   Every visual is built as a live preview page with sliders. The person tunes it by
   hand and presses Save. Saved values are the source of truth and must never be reset.
4. **Effects and layout** (`references/04-effects.md`)
   Techniques used for glass, refraction, motion, sections, scroll and phone screens,
   with the traps found along the way.
5. **Verify before saying "done"** (`references/05-verify.md`)
   Check in the browser the person actually uses, at their window size and on a phone
   size, with evidence. A guess is labelled as a guess.
6. **Deploy safely** (`references/06-deploy.md`)
   Static site, one deploy per site, never from a stale copy, check the live site after.
7. **Images and media** (`references/07-images-and-media.md`)
   SVG for anything drawn (editable later, animated without GIFs), AVIF with a fallback
   for photos, quality measured, the first image loaded first.
8. **Findable and modern** (`references/08-findable-and-modern.md`)
   Search and AI-answer basics, and an audit of the built code for old patterns.

## Rules that apply to every step

- **Ask once when wording has two readings.** Building the wrong reading costs more
  than one question.
- **Never fake an agreed asset.** If something agreed is not ready, say so. Do not
  substitute a flipped, cropped or rearranged existing piece without asking first.
- **Keep a backup before every change** (`index-before-<change>.html`) so any step can be undone.
- **Talk in the person's tools.** For a motion designer, explain in After Effects terms
  (Displacement Map, Easy Ease influence, wiggle, write-on, Repeat Edge Pixels).
  It makes feedback precise in both directions.
- **One thing at a time.** One question, one change, one result.
- **Write decisions down where the next session will read them** (a status file and a
  lessons file in the repository), with the person's reason. Read them before starting.
