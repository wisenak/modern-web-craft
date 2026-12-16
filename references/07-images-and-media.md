# 7. Images and media

Pick the format by what the picture is, then make it as light as it can be without a
visible loss. The person judges quality by eye; Claude measures.

## Vector first

- **Drawn things are SVG:** logos, icons, marks, interface pictures, badges, screenshots of
  simple interfaces. They stay sharp on every screen and can be edited later (a colour,
  a word, a size) without redrawing.
- **Text inside an SVG becomes shapes** (outlines), so it looks the same without the font.
- **Redraw instead of embedding a bitmap.** On nak.plus, app screenshots saved as 660 px
  JPEGs were blurry on retina screens; they were measured from the originals, redrawn as
  SVG and compared pixel by pixel before going up. An official badge that only came as an
  Illustrator file was converted to SVG.
- **Animation is vector too, never GIF.** Animate the SVG with CSS (or SMIL). Keep one
  source of truth: the shapes and a timeline. An app that cannot play an animated SVG draws
  the same shapes in code with the same timeline.
- **Keep the SVG's `<style>` block.** Some export or transfer steps strip it and the
  animation silently stops. Open the delivered file and check that it moves.
- A link preview image (`og:image`) must be a bitmap. When a page has only SVG, render a
  PNG for the preview.

## Photos and video frames

- **Serve AVIF with the original as the fallback:**
  `<picture><source type="image/avif" srcset="x.avif"><img src="x.jpg" width height alt></picture>`.
  Keep the original JPEG or PNG; never delete it.
- **Measure, do not guess, the quality.** On nak.plus AVIF at quality 80 kept SSIM at
  0.99 or above at about half the bytes of the JPEG (one photo: 564 KB to 203 KB), and a
  100% side-by-side showed no difference. Show the side-by-side to the person before going live.
- **Skip what does not gain:** if the AVIF is not at least 10% smaller, serve the original.
- **Transparent PNGs stay PNG** unless you have checked the alpha survives conversion
  (on nak.plus it did not).
- **Large opaque PNGs** (video frames saved as PNG) become high-quality JPEG first;
  on nak.plus that took the image weight from 35 MB to 11 MB with no visible change.
- WebP was not added on nak.plus: almost every browser that reads WebP also reads AVIF,
  and the original is the fallback for the rest. Decide this for your own audience.
- Use whatever encoder is already on the machine if it is good enough (macOS `sips`
  writes AVIF); ask before installing new tools.
- Wrapping images in `<picture>` can change layout; `picture{display:contents}` keeps the
  image where it was. Compare positions before and after at desktop and phone widths.

## Loading

- The first large image a visitor sees gets `fetchpriority="high"` and no lazy loading.
  Only one per page; marking many cancels the effect.
- Every other image below the first screen gets `loading="lazy"`.
- Every `<img>` has `width`, `height` and `alt`, so the page does not jump while loading.

## Moving pictures

- No GIFs. Use animated SVG for drawn motion, and a muted looping MP4 (or live canvas
  code) for footage. Open each GIF first to check whether it actually moves.
- Long videos go to a video host (for example YouTube) instead of the site's own files.
- A live canvas drawn at screen pixels times device pixel ratio can replace a heavy video
  for code-made motion: sharper on large screens and much smaller.
