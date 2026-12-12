# A Living Azeroth

Systems design for a WoW Classic+ that reads as inhabited rather than as a static diorama. Four documents on one page: world systems across 92 proposals and 15 sections, all 27 vanilla talent trees rebuilt, ten post-vanilla classes absorbed as talent trees, and the simulation work that tuned them. The site is a single self-contained page; every talent, proposal, and tree renders from the data files it ships with.

This is a design proposal, not a prediction. Blizzard has announced no product called Classic+, and nothing here assumes otherwise.

## Viewing

The site opens on `index.html`, the Forever issue tracker; the design document is `design.html`. Both are served by GitHub Pages. To view locally, serve the folder over HTTP; the page loads its data with fetch and does not work from `file://`.

```bash
python -m http.server 8000
```

## Layout

| Path | What it is |
|---|---|
| `index.html` | the landing page: the Forever issue tracker, a dated snapshot read from `data/forever-tracker.json` |
| `design.html` | the design document, a copy of `DocumentPage.dc.html` |
| `DocumentPage.dc.html` | the working page; after editing it, re-copy to `design.html` |
| `data/` | canonical data. `talent-data.json` is canonical for what a talent does |
| `tools/` | validators, renderers, and the rank audit, with repo-relative paths |
| `assets/`, `icons/`, `_ds/`, `vendor/` | images, talent icons, the design system, vendored React |
| `.image-slots.state.json` | image payloads for the page's six map and reference slots |

The data is canonical for what a talent does; the documents rendered on the page are canonical for why. `data/rank-audit.md` lists what the tooltip data still leaves unbound.

## Forever issue tracker

`index.html` tracks WoW Forever community issues, from the beta through launch, against the team's stated goals, with who on the team each issue lands with. The working copy is a hosted page with a shared database; the site carries a dated snapshot of it. To refresh the snapshot, export the store's `issues`, `goals`, `team`, `premise`, and `meta` collections (one JSON file per document, in `<export>/<collection>/<id>.json`) and run:

```bash
python tools/build_forever_tracker.py <export> --date YYYY-MM-DD
```

## Provenance

Original design writing and data. Talent icons, map plates, and screenshots derive from World of Warcraft, which belongs to Blizzard Entertainment; they appear here as reference in an unaffiliated fan design document.
