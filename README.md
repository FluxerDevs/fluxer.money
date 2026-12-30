# fluxer.money

A proposal for a central bank that runs community economies on Fluxer: one shared reserve, verified
communities, and a public limit on new money. This repository is its website, a static Astro site.

## Development

Needs Node 22.12 or newer.

| Command                 | What it does                               |
| ----------------------- | ------------------------------------------ |
| `npm install`           | Installs the dependencies                  |
| `npm run dev`           | Starts the dev server                      |
| `npm run check`         | Checks the types                           |
| `npm run build:preview` | Builds the site and serves it from `dist/` |

Every push to `main` publishes the site to GitHub Pages.

The look of the site and the reasons behind it are in [DESIGN.md](DESIGN.md), including how the site
uses Cookie's signature.

---

<a href="https://cookie.fluxer.name"><img src="public/cookie.png" width="24" height="24" align="center" alt=""> made by Cookie</a>

Baked by the community, for the community. This project is not run by, endorsed by, or affiliated with Fluxer Platform AB.
