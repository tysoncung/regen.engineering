# regen.engineering

The [Regen Engineering](https://regen.engineering) manifesto and its website.

> **Knowledge is the asset. Code is the byproduct.**

Regen Engineering is an open methodology for owning software as knowledge: the system's knowledge is the versioned, governed source, and implementations are verified build artifacts that any capable AI can regenerate, at the smallest scope, on any stack.

**Read it: [MANIFESTO.md](MANIFESTO.md), or at [regen.engineering](https://regen.engineering).**

## One source

[MANIFESTO.md](MANIFESTO.md) is the single source of the text. The website renders that same file at build time, so there is no second copy to drift out of date. A manifesto about knowledge drift should not have any.

## Local development

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

Astro renders `MANIFESTO.md` into a single static page. No JavaScript is shipped to the browser.

## Deployment

The site is a Cloudflare Worker with static assets (see `wrangler.jsonc`). Cloudflare Workers Builds builds and deploys `main` automatically, and runs a build check on other branches. `npm run deploy` does the same by hand.

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Output directory | `dist` |
| Node version | `.node-version` (Astro 7.4 needs Node 22.23.4 or later) |

`wrangler` is held at 4.170.0 in the lockfile because 4.171.0 fails this build; see [#15](https://github.com/tysoncung/regen.engineering/issues/15).

## Contributing

The manifesto is a draft (the current version is at the top of [MANIFESTO.md](MANIFESTO.md)) and is meant to be argued with. Open an issue for disagreements, or a pull request for corrections. Substantial changes to the methodology go through the REP (Regen Engineering Proposal) process described in [reps/](reps/README.md).

## Licence

Text is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Site source is MIT.
