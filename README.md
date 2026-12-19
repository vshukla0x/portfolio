# Vivek’s portfolio

Source for [vivekk.me](https://vivekk.me/), a single-file student portfolio showcasing genuine work by Vivek Shukla: IET Grid, O.A.S.I.S., First Set, and Better Tech.

## Published website

The live website is served from the static `site/` directory:

- `site/index.html` — portfolio markup, styling and vanilla JavaScript interactions.
- `site/assets/*.webp` — actual application screenshots in crisp 16:10 WebP assets.
- `site/CNAME` — custom domain (`vivekk.me`).

No build step or runtime bundler dependencies exist for this version. Legacy Next.js files elsewhere in the repository are not part of `.github/workflows/deploy.yml`, which publishes `./site` directly to GitHub Pages.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8080 --directory site
```

Then open `http://localhost:8080`.

## Interaction & accessibility

- Multilingual entry greeting curtain (once per session, skipped under `prefers-reduced-motion`).
- A numbered project index with real application previews on desktop and compact thumbnails on small screens. Tap a project or press Enter to see its details; with JavaScript off, each row links directly to its repository.
- Masked typography reveals, static/reduced-motion fallbacks, and native `<dialog>` project details.
- The scenery can be paused from the contact dock. Reduced-motion visitors see still images, and the closing video only loads when its scene comes into view.

## Project repositories

- [IET Grid](https://github.com/ThunderKhan/iet-grid) — React, Vite, Python, FastAPI, Supabase, PostgreSQL.
- [O.A.S.I.S.](https://github.com/ThunderKhan/oasis) — Next.js, TypeScript, Tailwind CSS, Python, FastAPI, SQLite, Scikit-learn.
- [First Set](https://github.com/vshukla0x/fit-forge-) — HTML, CSS, JavaScript, localStorage.
- [Better Tech](https://github.com/vshukla0x/better-tech-) — React, TypeScript, Vite, CSS.
