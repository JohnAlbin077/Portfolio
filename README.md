# Albin John — Game Developer Portfolio

A single self-contained `index.html` (HTML + CSS + JS, no build step, no dependencies
beyond Google Fonts). Just open it in a browser — nothing to install.

## Publish it on GitHub Pages (free, public URL)

1. Go to [github.com/new](https://github.com/new) and create a new repository.
   - Name it whatever you like. If you name it exactly `JohnAlbin077.github.io`
     (your GitHub username + `.github.io`), your site will live at
     `https://johnalbin077.github.io` — no extra path. Any other name works too,
     it'll just live at `https://johnalbin077.github.io/repo-name`.
   - Set it to **Public**.
2. Upload `index.html` to the repo:
   - Easiest way: on the repo page, click **Add file → Upload files**, drag
     `index.html` in, and commit.
3. Turn on Pages:
   - Go to **Settings → Pages**.
   - Under "Build and deployment", set **Source** to `Deploy from a branch`.
   - Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
4. Wait ~1 minute, then refresh that Pages settings page — it'll show your live
   URL at the top.

## Or via git command line

```bash
git init
git add index.html
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/JohnAlbin077/YOUR-REPO-NAME.git
git push -u origin main
```

Then follow step 3 above to enable Pages.

## Updating it later

Just replace `index.html` in the repo (upload again, or `git add` + `git commit`
+ `git push`) — GitHub Pages redeploys automatically within a minute or two.
