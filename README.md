# Lukas Urbsys — Portfolio

Portfolio website of **Lukas Urbsys**, graphic designer & video director based in Tokyo.

**Live site:** https://legendmetallukas.github.io/lukas-urbsys-portfolio/

## What's inside

A single-page site written in plain HTML, CSS and JavaScript, with no build step and no frameworks. The design was made in Figma (`WEB_Portfolio`) and coded from it.

- **Loading screen:** the head bounces around like a DVD logo and changes face on every hit. The name turns blue when the site has loaded and is pressed to enter.
- **Homepage:** project wall with Graphic Design / Video Projects filters, plus a video preview when you hover a project.
- **Project pages** (`#nafh`, `#kinem`, `#sissi`, `#margins`, `#saknys`, `#mudec`, `#aqua`):
  - about / concept / team text;
  - an "some inspo" collage;
  - gallery with captions and a picture viewer;
  - a carousel of the other projects.
- **About Me pop-up:** hover (or tap) a picture to read about it. It has separate desktop and phone layouts.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and scripts |
| `assets/` | Pictures (`.webp`), videos (`.mp4`) and the stop-motion `.gif` |
| `favicon.png`, `apple-touch-icon.png` | Browser tab and home-screen icons |
| `og-image.png` | Preview picture shown when the link is shared |

## Running it locally

Any static file server works. For example:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Hosting

Published with GitHub Pages from the `main` branch (root folder). A custom domain can be added later in **Settings → Pages**.

© Lukas Urbsys. All rights reserved. The pictures, videos and design may not be reused without permission.
