# 2. Current code, not remembered code

Claude writes the web code it learned in training. Its training stops at a cutoff date,
and much of what it saw was older than that. Left alone it reaches for older patterns,
older library versions and older APIs. The fix is simple: look things up before writing.

## Before using any library

1. Find the library the reference actually uses (step 1), or the one the official docs
   recommend today.
2. Check its **current version** from the source, not from memory:
   - the npm registry: `https://registry.npmjs.org/<package>/latest`
   - the project's GitHub releases page and changelog
3. Read the current README or docs for the API. Option names change between versions.
4. Note the version and licence at the top of the code.
   Example on nak.plus: `/* Lenis 1.3.30, MIT, https://github.com/darkroomengineering/lenis */`

If you cannot reach the source, say the version is unconfirmed. Do not guess.

## Before using a browser feature

Check current support on MDN (look for "Baseline") instead of assuming. Many things
that used to need a library are now built into browsers.

Browser features nak.plus uses directly, no framework:

- **WebGL** shaders for glass refraction, drawn every frame.
- **Canvas 2D** to redraw the page's own text and background so the glass can refract it
  (text positions come from `Range.getClientRects()`).
- **`document.fonts.ready`** before measuring text, so measurements use the real font.
- **`matchMedia`** for `prefers-reduced-motion` (smooth scroll off when asked)
  and aspect-ratio rules for tall screens.
- **`BroadcastChannel`** so a control window and the page stay in sync live.
- **`localStorage`** plus a small server store for saved panel values (step 3).

## Audit what you built

After building, audit the result for old patterns and count them (see
`08-findable-and-modern.md`). Claude tends to write what it saw most in training; an
audit catches it.

## Keep it small

- Plain HTML, CSS and JavaScript in one file per page is enough for a portfolio
  or landing page, and it is the easiest for a non-developer to keep and move.
- For a multi-page site, keep content in plain text files (Markdown with a small header
  for title, description and preview image) and generate the pages with one build script.
  The person edits words; the script owns the HTML. Never edit the generated folder by hand.
- Put colours, fonts and base sizes in CSS variables in one place (`:root`).
- Add a dependency only when it carries the feel (for example smooth scroll),
  inline it with its version and licence note, and keep one copy.
- Live code can beat video: the nak.plus Design visual first existed as an mp4 and was
  replaced by a small canvas drawn at screen pixels times device pixel ratio, which stays
  sharp on big screens and loads faster than a 4K video.
