# 1. References first

Do not start from a blank page. A first draft invented from nothing tends to look
generic ("too digital", "like every other site"). Start from sites the person already likes.

## Collect

- Ask for 2 to 5 sites, pages or images the person likes. If they have none, search
  for real examples and show them with their original links. Always keep the original link.
- For each one, write down in one line **what** they like and **what they do not**.
  The split matters. Examples from nak.plus:
  - one site: its type treatment and soft colour, but not its main visual motif
  - another: the way it reacts to the mouse, but not its design
  - a third: zooming in reveals more detail; the mechanism, not the look
- Record taste rules that come out of it, and keep them for the whole project.
  Example: no bold, emphasis by larger size instead; sans-serif; muted colour.
- Some sites block automated visits (403). Do not try to get around it; ask the person
  for the real page address or a screenshot.

## Read the real code, not only the screen

A screenshot shows one moment. The code shows every state, with exact numbers.

1. **Read the CSS** (fetch the HTML and every stylesheet): structure, variables,
   media query breakpoints.
2. **Read every file the page loads,** not only the page's own rules: parent and sibling
   rules, state classes (`.scrolled`, `.ready`, `.menu-open`), rules inside `@media`,
   and the scripts and bundled libraries that add those classes. Search the scripts for
   each class name to see who adds it and when.
3. **Measure in a real browser** (Puppeteer or Playwright, `getComputedStyle`) at a
   desktop width (1440) and a phone width (375), and in every state: at the top, scrolled
   past 100 px, at the bottom, hovered. Font size, weight, line height, letter spacing,
   position, width, spacing, colour.
4. **Find the library behind the feel.** On nak.plus, reading a reference site's code
   showed its smooth scroll was Locomotive Scroll v5 running on Lenis, with touch sync on
   and each hero line moving at its own speed (0.15 / 0.1 / 0.05 of the screen height).
   That made it possible to match the feel instead of guessing.
5. **Check you found the right element.** A class name in the code is not proof. Point at
   the element on the real page (position, size) before describing it.

When you promise to "look at" a reference, say what you will look at: the screen,
the code, which states.

## Zero invented numbers

- Every visible value comes from a measured reference, from a rule the person gave, or
  from the person directly. A value with no source is asked about before it is built.
- Where no reference value exists for basic typography (line height of a multi-line
  heading, line length, punctuation), use a written typography rule set as the source,
  not taste.
- Colours come from the person's own images or references (median of the pixels), shown
  as swatches before use.
- Do not add what the reference does not have: no extra arrows, boxes, shadows or hover
  colours "to be helpful".

## Map before building

Write a table first: each block of the reference, and for each one "ours / drop / later".
Things the person does not have (client logos, services) are dropped, and layouts with
no content to fill them are not copied.

Copy **sizes, spacing and layout**, never the reference's font files, images or logos.
If the reference uses a paid font, pick a close one and keep the original name in a
comment; recheck line breaks at phone width, because a different font has different widths.

Put colours, fonts and base sizes in CSS variables in one place (`:root`) so they can be
changed later in one line.

Keep notes of where each borrowed value came from while you work. Before the site goes
public, remove other sites' names from the published code.

## For images

If a reference is an AI-generated image whose page lists its model and settings,
reproduce it with that exact model and those settings. Swapping in another model
to save an install gives a "completely different" result and wastes the person's time.

## Then propose

Combine what the person likes into 2 or 3 short ideas, recommend one, and wait for
their pick before building. Each new direction starts again from references.

Content comes before mood: each part of a site should fit what it is about
(a motion design section looks like motion graphics, an apps section looks digital),
even when the overall taste is "natural".

If two parts of a reference are treated differently (for example looser text in one
place, tighter in another), ask why before calling it a mistake. There is usually a reason.
