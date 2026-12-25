# Two Roses — free static website prototype

## Run locally
Open `index.html` using VS Code Live Server, or serve this folder with any local static server.
An internet connection is required because Three.js is loaded from jsDelivr.

## Free deployment
1. Create a public GitHub repository named `two-roses`.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. GitHub Pages will publish `https://YOUR-USERNAME.github.io/two-roses/`.

## Important prototype notes
- This is a first interactive visual prototype, not the finished 24,000-message build.
- The visual currently uses a starter multilingual phrase list and a small sample of text sprites.
- Before release, expand and review the translation dataset to exactly 117 languages, then implement and validate the exact 12,000 expressions per rose (including 1,000 Kannada expressions per rose).
- Current petal surfaces are 3D meshes with text sprites distributed over them. The next development pass should replace the starter sampling with a batched text-particle/texture-atlas system for visual density and mobile performance.
- No paid API, backend, database, or paid hosting is required.
