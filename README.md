# Jefferson Paque: Portfolio

My portfolio site: projects, experience, skills and how I work.

Plain HTML, CSS and JavaScript in a single `index.html`. There is no framework and no build step.

## Run it locally

```bash
node serve.js 4321
```

Then open http://localhost:4321.

## Deploy (Cloudflare Pages)

- **Build command:** leave empty
- **Build output directory:** `/`

`_headers` sets the security headers. If the site address changes, update the canonical, `og:` and JSON-LD URLs at the top of `index.html`.

## Notes

- Heavy effects start only after the page has loaded, so they don't slow the first paint on phones.
- Animations are turned off for visitors who prefer reduced motion.
