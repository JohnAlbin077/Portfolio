# Albin John — Game Developer Portfolio

Interactive portfolio for a game developer. Live at **https://johnalbin077.github.io/Portfolio/**

A single self-contained `index.html` (HTML + CSS + JS, no build step, no frameworks).
The only external request is Google Fonts.

## Features

- Hero with a procedural pixel-grid background
- **World map** of five projects: click a level to open its details; the "more loading" node shows a note that the campaign isn't finished
- Project titles link to each game's page (itch.io / GitHub)
- Skills section grouped by area
- **VOID**, a small cat in the contact section that says hi on hover
- Downloadable CV (nav bar, hero button, contact section)
- Responsive layout (desktop, tablet, phone) and reduced-motion support
- Favicon plus Open Graph / Twitter tags for link previews

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site |
| `AlbinJohn_CV.pdf` | Resume linked from the "Resume" and "Download CV" buttons |
| `og-image.png` | Preview image shown when the link is shared (1200×630) |
| `README.md` | This file |

Keep `index.html`, `AlbinJohn_CV.pdf` and `og-image.png` in the **same folder (repo root)**.
The links use relative paths, so a missing file means a broken download or preview.

## Run locally

Open `index.html` in a browser. Nothing to install.

## Deploy on GitHub Pages

1. Create a **Public** repo (this one is `JohnAlbin077/Portfolio`).
2. Upload `index.html`, `AlbinJohn_CV.pdf`, `og-image.png` and `README.md` to the repo root
   (**Add file → Upload files**, then commit).
3. Go to **Settings → Pages**, set Source to *Deploy from a branch*, Branch `main`, folder `/ (root)`, then Save.
4. After 1–2 minutes the site is live at `https://johnalbin077.github.io/Portfolio/`.

Or with git:

```bash
git add index.html AlbinJohn_CV.pdf og-image.png README.md
git commit -m "Update portfolio"
git push
```

## Editing content

- **Projects** — the `projects` array near the bottom of `index.html` (name, year, description, tags, bullets, `url`).
- **Social / contact links** — the `.socials` row and `.contact-email` in the contact section.
- **CV** — replace `AlbinJohn_CV.pdf` with a new file of the same name.
- **Colours** — the CSS variables in the `:root` blocks at the top of the `<style>` section (the last block wins; amber `--amber`, teal `--teal`).
- **Share preview** — replace `og-image.png`. Social apps cache previews, so changes can take a while to appear.

## Contact

- Email: ajohn2004077@gmail.com
- GitHub: https://github.com/JohnAlbin077
- itch.io: https://itch.io/profile/albin1885
- LinkedIn: https://www.linkedin.com/in/albin-john-a211022b2/
