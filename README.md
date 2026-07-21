# claudiajoppert.github.io

Source for my portfolio site: [claudiajoppert.github.io](https://claudiajoppert.github.io). Plain HTML/CSS/vanilla JS, no build step, deployed via GitHub Pages.

The full [GitHub profile README](https://github.com/claudiajoppert/claudiajoppert) is a condensed teaser for this site — this is the canonical version with full architecture diagrams for each project.

## Structure

```
index.html       # all page content
css/style.css     # layout, components, responsive rules
css/animations.css # hero gradient-mesh background, scroll-reveal
js/main.js          # nav toggle, scroll-reveal observer
```

Mermaid diagrams load from a CDN (`cdn.jsdelivr.net`) — viable here since this is a real hosted origin, unlike a sandboxed environment.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
