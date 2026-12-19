# Atharva Babu: engineering portfolio

Static site. No build step: `index.html`, `assets/media/` and `cad/`.

## Media

Put images in `assets/media/`. Names are case-sensitive on GitHub Pages. A missing file shows a "Figure pending" placeholder.

Still to add:

- `injector_dome_fea.jpg`
- `buckeye_cf_chassis.jpg`

Concept study cards stay text-only until they have an image in their `media` list. Everything else is already there. Before adding phone photos, strip their location data.

To edit a project, change its entry in the `PROJECTS` array in `index.html`. `concept: true` marks design proposals; remove it only when the analysis has been run and the numbers are real results.

## Aeolus LOX/methane injector study

`cad/` holds the single coaxial swirl element as a SolidWorks part and a STEP file. The flow images and animation come from a transient Ansys Fluent run of that element.

| Setting | Value |
| --- | --- |
| Method | Large-eddy simulation (WALE), volume-of-fluid, 1 microsecond steps |
| Mesh | 1.0 million cells |
| Chamber pressure | 4.8 MPa |
| Pressure drop | 4.7 MPa LOX, 2.0 MPa methane |
| Densities (fixed) | LOX 1160 kg/m3, methane 36 kg/m3 |

| Result, one element | Simulation | Ideal swirl theory |
| --- | --- | --- |
| LOX flow | 0.111 kg/s | 0.144 kg/s |
| LOX film thickness in the post | 0.29 mm | 0.31 mm |
| Spray half-angle at the exit | 56 deg | 64 deg |
| Methane flow | 0.021 kg/s | not compared |

Cold flow: no combustion, compressibility or surface tension, and the mesh is coarse for large-eddy simulation. The run used 4.8 MPa in the chamber, above the current concept-stage Aeolus target of 3 MPa. The methane inlets (six, 0.8 mm) and the methane pressure drop are assumptions. Do not scale these to a full engine: element count and size differ between Auranos and Aeolus.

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
