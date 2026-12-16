# 6. Deploy safely

nak.plus is a group of static sites (a landing page plus separate sites for design,
apps and blog), each deployed on its own to Cloudflare Workers with `wrangler`.
The same rules apply to any static host.

## Before deploying

- **Pull first,** right before the deploy command (`git pull --rebase`). Never deploy from a stale copy: a deploy replaces the whole site, so an
  old copy silently removes newer work.
- **Build with a check.** The build script ends with a self-check and must print that it
  passed before anything goes up.
- **Deploy only the site you changed.** One config file per site; never deploy them all
  out of habit.
- **Generate, do not hand-copy.** A script turns the approved preview into the site files
  (removes the panel, sets the saved values as defaults, copies assets). Rerun it after
  every preview change.
- **Ask before the first deploy.** Publishing is outward-facing. After the person gives a
  standing OK, small approved changes can go straight up, still with the check below.

## On the live site

- Values on the live site are the page defaults (and the site's own store if it has one),
  not whatever is in someone's preview browser. Make defaults equal the last Save.
- Ignore old preview values left in visitors' browser storage, so a stale value never
  hides a new upload.
- Old paths that moved get permanent (301) redirects.
- Keep secrets, account ids and personal details out of the repository.

- Turn off temporary preview addresses you do not use, and check the host tool's
  required runtime version before the first deploy.
- Pages that can change the live site (a control page, a save endpoint) are locked
  before or right after they go live (see `03-preview-and-control-panel.md`).

## Moving an existing site

1. Back up everything on the old host (pages, images, files) and check the copy is complete
   (a list of every media file, compared byte for byte).
2. Move the content as it is to the new host first; redesign later on top of the same
   content files.
3. Before moving the domain, copy every DNS record (site, mail, verification records) to
   the new DNS host and compare with the old host's own DNS screen. Write down how to roll back.
4. Switch, check every address and mail, then cancel the old host.

## After deploying

- Wait about 20 seconds (new files take a moment to reach every edge), then compare the
  live files with the built files.
- Open the live site in the person's browser and on a phone size, and check the parts
  that changed.
- Commit and push, with a short status note of what went live and when.
- If a deploy fails, stop after two more tries and report the exact error.
