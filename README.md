# Naratip Prasert, portfolio

One-page portfolio and résumé. Plain HTML, CSS and JavaScript, with no build step and no backend.

The face in the opening scene is 45,000 dots (18,000 on phones) made from a photo and drawn with three.js. It turns to look at the section you point at. Each project opens into a short case study with something to try.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page: content, styles and interactions |
| `assets/hero.js` | The 3D scene, bundled with three.js 0.170 (MIT) |
| `assets/face-points.bin` | The dots: position, direction and brightness |
| `assets/face-points.js` | The same dots, used only when `index.html` is opened by double-click |
| `images/` | Project screenshots and the internship certificate |
| `resume.pdf` | The file behind "Download resume" |

## Run it

Open `index.html`, or serve the folder:

```
python -m http.server 8000
```

## Publish

GitHub: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
