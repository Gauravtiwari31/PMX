# PMxFootball

A football analytics site built around the PM Index: one number that rates a team's whole performance in a match, covering attack, defence, midfield control and chance creation.

**Live:** [gauravtiwari31.github.io/PMX](https://gauravtiwari31.github.io/PMX/)

## What's inside

- Home page explaining the PM Index and how it differs from xG
- 2025-26 season pages with fixtures, teams and stats
- Admin screens for fixtures, teams and stats settings
- Light and dark themes

## Run it

There is no build step. React, Babel and Tailwind load from a CDN, so any static server works:

```bash
git clone https://github.com/Gauravtiwari31/PMX.git
cd PMX
python -m http.server 8000
```

Then open http://localhost:8000.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `season-2025-26.html`, `admin.html`, `login.html` | Page entry points |
| `assets/js/components/` | React components |
| `assets/data/seasons/` | Fixture data as JSON |

## Credits

Most of the site was built by [Ujjwal Kumar](https://github.com/Victor-Jnr).
