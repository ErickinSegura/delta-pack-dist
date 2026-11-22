# delta-pack-dist

Public distribution endpoint for the Delta modpack. **Do not edit by hand** — the `gh-pages`
branch is generated and pushed by the `build-pack` workflow in
[`delta-modpack`](https://github.com/ErickinSegura/delta-modpack).

It serves, over GitHub Pages:

- `packages.json` — the package index the launcher reads (`packageListUrl`).
- `delta.json` + `objects/` — the modpack manifest and its content-addressed files.
- `launcher/` — launcher self-update files (optional).

## Setup (once)

Enable GitHub Pages on this repo: Settings → Pages → Source: **Deploy from a branch**,
branch **`gh-pages`** / root. The site is then served at
`https://ErickinSegura.github.io/delta-pack-dist/`.
