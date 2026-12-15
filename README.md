# FinalScope

A responsive, private, local-first finals calculator and semester grade planner. No backend, API keys, libraries, accounts or build step required.

## Features

- Track up to 150 classes locally with individual final weights and target grades.
- Enter a current coursework average or two/three equally weighted grading periods.
- Calculate the minimum **whole-number** final score needed, attainable semester range and predicted result.
- Flag secured and unreachable goals; rank reachable targets by exam difficulty.
- Test scores interactively with a graph and target tables.
- Choose strict or nearest-whole-number semester rounding.
- Save data locally; export CSV and JSON backups, and import backups.
- Use light, dark or system theme. Hosted app supports offline use after the initial successful service-worker install; installation availability varies by browser.

## Run locally

Open `index.html` in a browser for the core calculator, or serve the folder over localhost for the full offline app:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000.

## Publish with GitHub Pages

1. Create a new public repository named `finalscope` at https://github.com/new.
2. Upload the contents of this folder (not the enclosing folder) to the `main` branch and commit. Ensure `index.html` is in the repository root.
3. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/(root)`, then click **Save**.
5. After deployment completes, use the URL displayed in Settings → Pages, typically `https://YOUR-USERNAME.github.io/finalscope/`.

### Optional Git command-line workflow

Create the empty repository on GitHub first, then run in this folder:

```sh
git init -b main
git add .
git commit -m "Initial FinalScope release"
git remote add origin https://github.com/YOUR-USERNAME/finalscope.git
git push -u origin main
```

## Calculation

Raw semester grade = coursework average × (1 − exam weight / 100) + exam score × exam weight / 100.

The strict target uses the raw grade. Optional rounding assumes half-up rounding to a whole number, so a target of 90 has a raw cutoff of 89.5. Required exam scores are rounded upward to the next whole number. A zero exam weight means the coursework average determines the result. Exempt courses can be modeled with weight zero. All grades must be 0–100. The default final weight (15%) is editable; confirm your institution's actual formula, weighting and rounding policies. Dashboard averages are unweighted and do not represent GPA.

## Privacy

Grade data is stored in your browser using localStorage; it is not transmitted to a server by the app. A public repository contains only the code and fictional sample data. Don't commit a personal grade backup. Local storage is device- and browser-specific and can be cleared. Export JSON to move data between browsers.

## Files

- `index.html`: standalone interface and calculator logic
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: web app metadata and icons
- `sw.js`: offline support on HTTPS/localhost
- `.nojekyll`: direct GitHub Pages static deployment
- `LICENSE`: MIT license
