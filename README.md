# fiifinketia.github.io

Personal site of Kelvin "Fiifi" Nketia-Achiampong: https://fiifinketia.github.io/

Plain HTML and CSS with no build step. Everything served lives in `site/`:

- `index.html`: all content
- `styles.css`: design (light and dark themes)
- `main.js`: theme toggle and nav highlighting
- `img/`: images

Preview locally:

```bash
python3 -m http.server -d site 8000
```

Pushing to `main` deploys through `.github/workflows/publish.yaml`.
