# Karpon portfolio website

This starter is based on the supplied full-page Figma SVG export (1440 × 10551).
The SVG is retained as the visual source so the exported artwork remains pixel-faithful.
Responsive scaling is handled by the page layout; transparent accessible hotspots provide
navigation to the relevant page sections.

## Preview locally
Open `index.html` in a modern browser. For a local server, run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html`, `README.md`, and the `assets/` folder.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Important
This first codebase preserves the supplied SVG artwork. The artwork is a single exported
canvas, so individual text and project elements are not yet native HTML components.
The contact hotspot currently points to an empty `mailto:` destination; replace it with
your preferred contact address before publishing. Update any social/project links once
their final URLs are known.
