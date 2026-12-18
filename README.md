# Atharva Babu: engineering portfolio

Static site. No build step: `index.html` plus `assets/media/`.

## Media

Put images in `assets/media/`. Names are case-sensitive on GitHub Pages. A missing file shows a "Figure pending" placeholder.

Still to add:

- `injector_dome_fea.jpg`
- `buckeye_cf_chassis.jpg`

Concept study cards stay text-only until they have an image in their `media` list. Everything else is already there. Before adding phone photos, strip their location data.

To edit a project, change its entry in the `PROJECTS` array in `index.html`. `concept: true` marks design proposals; remove it only when the analysis has been run and the numbers are real results.

## Deploy in the browser (no Git needed)

1. On GitHub, create a **public** repository named exactly `AtharvaBabu.github.io`.
2. Choose **uploading an existing file**, then drag in `index.html`, `README.md` and the `assets` folder. Commit.
3. Open **Settings > Pages** and set the source to **Deploy from a branch**, `main`, `/ (root)`.
4. After a minute or two, open https://atharvababu.github.io/

## Deploy with Git

Create the empty repository first, then run this from the site folder:

```powershell
git init -b main
git add .
git commit -m "Portfolio site"
git remote add origin https://github.com/AtharvaBabu/AtharvaBabu.github.io.git
git push -u origin main
```
