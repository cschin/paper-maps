# paper-maps

Repository: https://github.com/cschin/paper-maps

Maps of published papers made with paper-map: each paper's parts, the links written out in it, the links by meaning found by a local embedding model, and an argument map written by a model and checked against those links.

Built by `scripts/site/make_site.py` from committed paper-map outputs. Each map's page is self-contained (no outside scripts).
The argument maps were written by a model; the paper-map draw step kept only arrows standing on a computed link. That shows a link joins two boxes, not that a passage supports a claim.

## Updating the site and index.html

Everything in this repository except `.git` is generated: `index.html` (the list of maps), `README.md`, `maps/`, `.nojekyll` and `SHA256SUMS`.
Do not edit them here by hand: the next build replaces them. Change the source project instead, then rebuild.

To add or update a map, in the source project:

1. Map the paper with paper-map and write its argument map.
2. Commit the map's output folder (a release build uses committed, unchanged files only).
3. Add or edit the paper's entry in `scripts/site/maps.json`: `slug`, `dir` (the map folder), `title`, `authors`, `year`, `paper_url`, `licence`, `text_may_be_republished`, `publish`, `known_issues`.
4. Commit `scripts/site/maps.json`.
5. Run `sh scripts/site/publish.sh`. It pulls this repository, rebuilds the whole site (so `index.html` lists every cleared map), shows the changes and asks before it commits and pushes to `main`.

A map appears in `index.html` only if its entry has `publish` true, a licence, a paper link and the text cleared for republishing, and all its files are committed.
Otherwise the build prints why it skipped it. To remove a map, set `publish` to false and run the script again.
GitHub Pages serves `main` / (root); it updates a minute or so after each push.

## Maps

### Scaling agentic discovery reveals anomalous biological phenomena

- Folder: `maps/scaling-agentic-discovery/`
- Paper: https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf
- Licence of the paper's text: Public domain (as stated by the site maintainer; the PDF itself carries no licence statement)
- Known reading errors:
  - Reference entries were numbered by position, not by the paper's own numbers, so citations from (40) on show as having no entry (findings F4 to F40).
  - The Figure 3 caption was read in as a paragraph (p29), so F1 reports Figure 3 as having no caption.
  - The part read as fig3 is the paper's Figure 4.

