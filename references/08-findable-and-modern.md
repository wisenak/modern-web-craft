# 8. Findable and modern

Two checks that are easy to skip: can search engines and AI assistants understand the
site, and is the code free of old patterns.

## Search and AI answers (SEO and GEO)

Check the live site first, then fill the gaps:

- `robots.txt` that allows crawling, including AI crawlers (GPTBot, ClaudeBot,
  PerplexityBot, Google-Extended) unless the person decides otherwise. Request the site
  with those user agents to confirm the host does not block them.
- A sitemap, with `lastmod` taken from when each page's content file last changed in git.
- One address per page: a `canonical` and `og:url` that agree, and duplicate addresses
  pointing to the first one.
- A title and a description for every page, each written from that page's own text,
  160 characters or less. No shared boilerplate description.
- Link previews: `og:title`, `og:description`, `og:image`, and the image of the page's own
  work, not one site-wide picture.
- Structured data (JSON-LD) with values taken from the site's own text: `WebSite`,
  `Person` or `Organization`, `ProfilePage`, `CreativeWork` for a portfolio piece,
  `SoftwareApplication` for an app (platform, price, category, store link).
- `llms.txt` listing the pages and their descriptions. Its effect is not proven; it costs
  almost nothing.
- `lang` on `<html>`, http to https, www to the main address, real 404s.
- Moved pages get permanent (301) redirects to their new address.
- The person registers the site in Google Search Console and Bing Webmaster Tools with
  their own login. If the domain moves to a new DNS host, copy the verification records.
- Statistics from SEO tools and articles are often weakly sourced. Do not repeat a number
  without its source.

## Is the code current?

Audit the built site's HTML, CSS and JavaScript against current guidance (for example
Google Chrome's modern web guidance and MDN Baseline) and report counts, not opinions.
Things that should count zero:

- jQuery, `document.write`, `XMLHttpRequest`
- inline handlers such as `onclick=`
- float or table layouts, clearfix
- Babel output, polyfills, `core-js`, `eval(`

Current features worth using where they fit: `prefers-reduced-motion`, `:has()`,
`clamp()`, `aspect-ratio`, `svh` / `dvh` units, `loading="lazy"`, `popover`,
`fetchpriority`, `<picture>` with AVIF, CSS `linear()` for spring-like easing,
`BroadcastChannel`, WebGL.

On nak.plus this audit found almost nothing old. The person's own check was the right
one: "these are not really old patterns". Only the image formats were worth changing.

## Deliberate choices are not bugs

Some choices break a generic rule on purpose. On nak.plus the root font size is tied to
the window width (`html{font-size:calc(100vw / 1440 * 10)}`) because every layout is
calculated from it. An accessibility checker will flag it. Write such decisions down,
with the person's reason, so no later session "fixes" them and breaks the design.
