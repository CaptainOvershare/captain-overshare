# CaptAIn Overshare

The workshop homepage for [captain-overshare.netlify.app](https://captain-overshare.netlify.app): games, images, music, and other experiments.

This is a static site (HTML, CSS, and JavaScript). There is no build step.

## Local preview

Serve the folder with any static server, for example:

```bash
python3 -m http.server
```

Then open [http://localhost:8000](http://localhost:8000).

## Deploys

The site is hosted on Netlify and linked to this GitHub repository.

- The published directory is the repo root (`publish = "."` in `netlify.toml`).
- There is no build command.
- Pushes to `main` deploy automatically to [captain-overshare.netlify.app](https://captain-overshare.netlify.app).
- Pull requests get deploy previews.

This repo is the source of truth going forward. The first live version was uploaded to Netlify by hand; those exact files are the starting point here.
