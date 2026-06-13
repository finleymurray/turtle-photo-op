# Turtle Sculptures — 3D Viewer

Interactive 3D viewer for the two turtle sculpture concepts. Individual views for each
model plus a combined "Both" view, on a clean white stage. Auto-rotates on load; drag to
rotate, scroll to zoom, and "View in space" (AR) on phones/tablets.

Live: https://design.immersivecore.network

## Contents
```
index.html              ← the viewer
models/
  ├── green-turtle.glb    ← Tourist turtle
  └── yellow-turtle.glb   ← Snorkeller turtle
CNAME                    ← custom domain for GitHub Pages
.nojekyll                ← serve files untouched
```

The 3D engine (`<model-viewer>`) loads from a CDN, so the page needs internet access.

## Run locally
```bash
python3 -m http.server 8000   # from this folder
# open http://localhost:8000
```
(Double-clicking `index.html` won't load the models — browsers block local file reads.)
