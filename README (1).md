# City Palace, Udaipur — 3D Viewer

An interactive, browser-based 3D guide to the **City Palace of Udaipur** (Mewar, Rajasthan): the lakeside facade, gates, island palaces and nine interior halls, each labelled with its name and history.

**No build step, no dependencies to install.** It is plain HTML + CSS + ES modules, using [Three.js](https://threejs.org) from a CDN.

## Features
- **Exterior** – Hathi Pol, Bari Pol, Tripolia, Mardana & Zenana Mahal, Kanch Burj, Amar Vilas, Shambhu Niwas, Shiv Niwas, Fateh Prakash, Jag Niwas, Jag Mandir, Lake Pichola.
- **Interior** – Mor Chowk, Manak Mahal, Krishna Vilas, Chini Chitrashala, Moti Mahal, Surya Chopar, Laxmi Chowk (Zenana), Durbar Hall, Crystal Gallery (dolls-house cutaway you can fly into).
- Clickable labels, place list, history panel, guided tour, WASD walking, deep links (`#tripolia`).
- Timeline and glossary of terms.

## Run locally
ES modules need a web server (opening `index.html` by double-click will not work):
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages
1. Create a repository and upload every file in this folder (keep the folder structure, including `.github/` and `.nojekyll`).
2. In the repository go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main`. The included workflow (`.github/workflows/pages.yml`) deploys the site; the URL appears in the *Actions* tab.

(Alternative: Settings → Pages → *Deploy from a branch* → `main` / root.)

## Edit the content
All names and history text are in [`js/data.js`](js/data.js). The 3D geometry is generated in [`js/main.js`](js/main.js).

## Accuracy
The model is a **stylised reconstruction**, not a scan or survey: proportions are simplified and interior rooms are arranged in a grid, not in their real positions. History text summarises commonly published accounts; please verify against museum or scholarly sources before citing. Corrections via pull request are welcome.

## Licence
MIT — see `LICENSE`.
