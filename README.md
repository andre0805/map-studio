# Map Studio

A browser-based editor for OpenStreetMap vector maps. Toggle layers, hide or restyle
individual POIs and labels, cherry-pick features into custom groups, change fonts and
colours, and export high-resolution PNGs.

Everything is one self-contained HTML file — MapLibre GL JS is bundled inside it. There is
no build step, no server code and no API key.

- `index.html` — the editor
- `docs/index.html` — the handbook (English and Croatian)

## Publishing on GitHub Pages

1. Create a repository and push the contents of this folder to the default branch.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch
   `main`, folder `/ (root)`. Save.
3. The site appears at `https://<user>.github.io/<repo>/` within a minute or two.
   The handbook is at `.../docs/`.

GitHub Pages serves HTTPS and gzips HTML automatically, so the 1.1 MB page arrives as
roughly 300 KB. Nothing else needs configuring.

### Custom domain

Add a file named `CNAME` containing just the hostname, e.g.:

```
maps.example.com
```

Then point a CNAME record for that hostname at `<user>.github.io` and tick
**Enforce HTTPS** in Settings → Pages once the certificate is issued.

## What the page talks to

| Host | Used for | Notes |
| --- | --- | --- |
| `tiles.openfreemap.org` | vector tiles, glyphs, sprites | free, no API key, no sign-up |
| `nominatim.openstreetmap.org` | the search box only | requested only when you press Go |

Both are called straight from the visitor's browser. Nothing is proxied and nothing is
sent to any server of yours — edits live in the page and in the visitor's own
`localStorage`.

## Attribution

Map data © OpenStreetMap contributors, served by [OpenFreeMap](https://openfreemap.org)
using the OpenMapTiles schema. Rendering by [MapLibre GL JS](https://maplibre.org)
(3-Clause BSD), bundled in the page.

The attribution control stays visible on the map and PNG exports have the credit burned
in by default. Keep both — the ODbL requires attribution on anything you publish.

OpenFreeMap is free for any level of use and asks for no key; if this becomes heavily
used, consider [sponsoring them](https://openfreemap.org) or switching to a commercial
tile provider.
