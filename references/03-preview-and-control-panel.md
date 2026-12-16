# 3. Preview page with a control panel

A designer cannot tune a page by reading numbers in code. Give them sliders.
Every visual on nak.plus (landing, glass tiles, sphere, logo, caret, ripple) was built
as a live preview page with a control panel, and the final values are the ones the
designer set by hand.

## The panel

- One panel per preview page, grouped by element (for example GLASS INTRO, RIPPLE, WORDS).
- A slider or picker for every visible value: size, speed, delay, easing, colour,
  blur, refraction strength, shadow.
- Play / Stop / Replay buttons for anything that animates.
- A key to hide the panel (H) and a button to view the original without effects.
- Name controls in the designer's words (AE names where they fit), not code names.
- Label values Claude chose as its own until the designer accepts them.

## Save, and never lose a value

This is the rule that matters most. Losing values someone tuned by hand is the
fastest way to lose their trust.

- **Persist from the first version.** Panel values are kept in the browser
  (`localStorage`) on every change, before any republish.
- **Save button.** Save writes the current values to a store Claude can read
  (a small database or key-value store) as `settings/current`, plus a timestamped
  history copy. Claude reads the saved values directly instead of asking the person
  to paste them.
- **The last Save is the single source of truth.** Every browser loads it. Stale
  values left in one browser's storage must never override it. Only edits made by hand
  in this browser after the last Save win.
- **Before republishing,** make the page's defaults equal the last Save, keep a
  copy as a file (`settings-<date>.json`), and keep a backup of the page.
- **When a value's meaning changes,** migrate stored values with a settings version
  number instead of resetting them.

## A control page for the real site

Once the site is live, the same panel can live on a separate page showing the live page
on one side and the panel on the other, synced through `BroadcastChannel`. Save writes
to the site's own small store (on nak.plus: a key-value store behind the site's own
Worker, `GET` to read, `PUT` to save), and the live site reads it.

**Lock it.** Anyone who finds the address of an unlocked control page can change the
live site.
- Put the control page behind a login at the host level, not a password field in the
  page. On nak.plus it sits behind Cloudflare Access with an email one-time code; opening
  it without a session redirects to the login.
- The save endpoint accepts writes only from the site's own origin; requests from any
  other origin are refused (403).
- Test it: open the control address in a private window (should ask for login), and send
  a save from another origin (should be refused).
- Keep test keys out of the store, or delete them after testing.

**The control page starts from the live site's values,** never from values left in that
browser, and a Defaults button returns every tab to what the live site is showing now.
Otherwise an old browser state can be saved over the live site by accident.

## Embedding confirmed pieces

When a confirmed visual is placed inside another page (for example a section
visual inside the landing), generate the embedded copy with a script from the
preview page (no panel, transparent background) instead of editing two copies by hand.
Rerun the script whenever the preview changes.
