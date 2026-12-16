# 4. Effects and layout

Techniques used on nak.plus, each with the trap that was found while building it.
Use them as patterns; the look itself comes from the person's references.

## Glass that really refracts the page

- A WebGL canvas sits over the page. Each frame, the page under it (background,
  other canvases, and every word using `Range.getClientRects()`) is redrawn into a
  2D canvas, uploaded as a texture, and bent through the glass shape in a shader.
  Without this the "glass" is only a blur and does not read as glass.
- **Overlapping glass:** draw one piece per pass into two framebuffers in turn
  (ping-pong), so each piece refracts the page and the pieces below it.
- **Same glass everywhere:** keep refraction index, distortion, shadow offset and
  shadow formula identical across sections, or the site looks stitched together.
- **No rainbow edges** unless the person asks; colour separation reads as cheap.
- **Cross-origin iframes cannot be refracted** (their pixels are not readable). Draw the
  content yourself in a canvas, or load it as data (for example a `posts.json` with CORS
  headers) and draw it.
- **Glass must stay inside its own frame.** If a glass piece in an iframe moves past
  the frame edge it is cut by a straight line. Check the frame edges at the person's
  real window size.

## Motion that feels right

- **Easing:** strong influence at both ends (for example 85/95) makes the middle
  shoot ahead at many times the average speed. Check peak speed before raising both
  ends. On nak.plus, Easy Ease 33/33 over 2.75 s was the accepted feel.
- **Loops:** build seamless loops from sums of sine waves whose periods divide the
  loop length, so the first frame equals the last (like an AE wiggle that loops).
- **Write-on text:** to look really written, mask each stroke separately so crossing
  strokes never show early. A simple left-to-right reveal looks fake.
- **Morphing letter weights:** interpolate outlines (fonts of one family usually share
  point counts; split curves where they do not). Never step between weights.
- **Graphic, not realistic,** when the person says so. A mouse ripple on nak.plus had to
  be clean white rings (centre dot, one solid ring, dotted rings), not a water simulation.

## Scroll

- Smooth scroll with a current version of Lenis (`syncTouch: true`), off when the
  visitor prefers reduced motion.
- Parallax by layer: each line moves at its own fraction of the screen height and fades
  by the block's scroll progress. Values came from reading the reference's code (step 1).
- Section text can fade in word by word and move a little slower than its picture.
- Let text rise over a fixed time rather than tied to scroll speed, or fast scrolling makes
  it jump. Compute the arrive and leave motion in the same frame so they never fight.
- Snap to a section only after the wheel has stopped (about 0.2 s), aiming at where the
  scroll would have come to rest, and only when most of the section (for example 90%)
  is already on screen.
- Moving lines and thin rules shimmer on phones when positions are rounded to whole
  pixels; move them by fractions of a pixel, or avoid hairlines on moving content.

## Phones and tall screens

- Treat every tall window (for example `max-aspect-ratio: 4/5`) like a phone, not only
  narrow ones.
- Do not stretch desktop compositions. Keep the desktop shape and scale it, or move
  the visual above the text at full width.
- Never crop a section's visual left and right. Fade edges with a soft mask instead of
  a hard cut.
- Check at real phone sizes (for example 390 x 844) after every layout change.

## Live content

A section can show live content from another site (latest posts, app cards) by having
that site publish a small JSON file with CORS headers for the main domain, with a local
fallback copy if it cannot be reached.
