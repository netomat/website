# netomat website (www.netomat.io)

Hugo site using [PaperMod](https://github.com/adityatelange/hugo-PaperMod) with the
[netomat-theme](../netomat-theme) brand layer on top.

## Local development

```bash
git clone --recurse-submodules git@github.com:netomat/website.git
hugo server -D          # serve with drafts at http://localhost:1313
hugo                    # production build into public/
```

## Updating the shared theme

```bash
git submodule update --remote themes/netomat
git add themes/netomat && git commit -m "Bump netomat theme"
```

Never override layouts locally — visual changes belong in the netomat-theme repo.

## Deployment (Cloudflare Workers Builds)

Every push to `main` builds and deploys the site:

- Build command: `hugo --gc --minify`, output directory `public/`
- `wrangler.jsonc` serves `public/` as Workers static assets; its `name` must match
  the Worker name in Cloudflare.
- Pin the Hugo version with the build variable `HUGO_VERSION`.

Submodules are cloned automatically (netomat-theme resolves relative to this repo's
GitHub owner, so it must exist at `github.com/netomat/netomat-theme`).

This repo is maintained from the steward project `website-all`: how the sites run on
that installation (domains, versions) is in its `docs/operations.md`, open items in
its `TODO.md`.
