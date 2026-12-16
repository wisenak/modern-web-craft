# 5. Verify before saying "done"

Every wrong "it's fixed" costs the person more time than the bug did. Verify, then report
with evidence.

## Where to check

- **The browser the person actually uses,** at their window size. A headless browser
  is a first check, not the last one. Values stored in one browser are not in another.
- **Several widths** after any layout change: 1440, 1024, 768, 430, 375 and a phone held
  sideways (812 wide). Check for horizontal overflow, broken images, script errors and
  missing files at each one.
- **A real phone browser** where possible (the iOS Simulator's Safari is close), and the
  laptop's window height: the whole first screen must fit.
- **The real page,** not only the preview, once a piece is embedded or deployed.

## How to check

- Use a headless browser (for example Playwright) for repeatable stills. Give animated
  pages a test hook such as `?render=1` and `window.renderAt(t)` so any moment of an
  animation can be captured exactly. WebGL in headless Chrome may need a software
  renderer (SwiftShader).
- Compare what is **rendered**, not what the code says. "Values are identical" is only
  true after checking what the browser actually loaded.
- For embedded pieces check: transparent background, nothing cropped (shadows
  included), every element present, same layering and refraction as the original.
- Check frame edges and panel overlap: a control panel covering part of the page once
  made an element look "missing".

- After changing a reference-based page, measure the same spots the same way again and
  put the result next to the reference (hover states included).
- Check every link and file the site uses returns 200, and unknown addresses return 404.
- Lazy-loaded images only appear after scrolling: scroll before taking a full-page shot.
- Chain build and commit commands with `set -o pipefail`, so a failed build cannot be
  hidden by a later command in a pipe, and commit only after the build prints its pass line.

## How to report

- Lead with the result and attach the evidence (screenshot or the exact check).
- Say what could not be checked (for example "motion feel: checked on stills only").
- A guess about a cause is labelled as a guess, never sent as the cause.
- List any values Claude chose itself.
- Never state the state of a device, app or session without checking it first.
