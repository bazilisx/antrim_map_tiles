# Genealogy Map Tiles

Historical map tile sets (XYZ format) hosted on GitHub Pages for display as
**Tile Overlays in Google Earth Web**. Built from National Library of Scotland
(NLS) historical maps exported via QGIS.

Live site: https://bazilisx.github.io/antrim_map_tiles/

---

## Repository structure

Each map set lives in its own top-level folder, containing a standard XYZ tile
pyramid (`{z}/{x}/{y}.jpg`):

```
antrim_map_tiles/
├── .nojekyll          # tells GitHub Pages to serve folders raw (do not delete)
├── README.md
└── Belfast/
    └── {z}/{x}/{y}.jpg   # zoom levels 12–17
```

To add a new area (e.g. Ballymena), create a sibling folder: `Ballymena/{z}/{x}/{y}.jpg`.

### Tile URL pattern

```
https://bazilisx.github.io/antrim_map_tiles/<MapSet>/${z}/${x}/${y}.jpg
```

For Belfast:

```
https://bazilisx.github.io/antrim_map_tiles/Belfast/${z}/${x}/${y}.jpg
```

---

## Displaying a map set in Google Earth Web

1. Open https://earth.google.com/web and sign in.
2. **New Project** (or open an existing one) in the left panel.
3. **Add → Tile Overlay** (menu bar), or the **⋯** overflow menu above the
   feature list → **Tile Overlay**.
4. Fill in the inspector card:
   - **Overlay URL pattern:** the URL above for your map set
   - **Tile size:** `256`
   - **Tile coverage:** the North, South, East and West figures for the set, from the tables under "Map sets" below
5. Click **Done**. It saves to your Google account.

The project **syncs to your Google account**, so it appears automatically on any
machine where you sign in to Google Earth Web — no file to carry between computers.

> **Note on coverage box & rounding:** Google Earth Web only displays one decimal
> place (e.g. `54.6188` shows as `54.6`). This does **not** matter. The coverage
> box does not position or align the imagery — tiles self-align by their
> `{z}/{x}/{y}` coordinates. The box only hints at where to request tiles; a loose
> box just means a few harmless 404s for tiles outside the area.

---

## Adding a new map set (QGIS → GitHub)

### 1. Export tiles from QGIS

- Set project CRS to **EPSG:3857** (Web Mercator).
- Processing Toolbox → **Generate XYZ tiles (Directory)**.
- Key settings:
  - **Tile format:** JPG  *(smaller than PNG; fine for opaque historical maps)*
  - **Tile size:** 256 × 256
  - **Zoom:** min 12, max 17 *(adjust to taste; higher max = many more tiles)*
  - **TMS-convention: OFF**  ← important. Off = standard XYZ (Google/OSM) tiling,
    which is what Google Earth Web expects. On would flip the Y axis.
  - **Extent:** the bounding area of your map.
- Output to a local folder.

Record the extent — convert the EPSG:3857 bounds to lat/lon for the GE Web
coverage box (or just use an approximate bounding box; see rounding note above).

### 2. Add to this repo

Place the exported `{z}` folders **inside a named subfolder** (not at the repo
root), e.g. `Ballymena/12/…`, then commit and push:

```bash
git add Ballymena
git commit -m "Add Ballymena map tiles"
git push
```

Large pushes can fail with an HTTP RPC error. If so, raise the buffer once:

```bash
git config http.postBuffer 524288000
```

GitHub Pages redeploys automatically (~1–2 min). Verify a tile in a browser:

```
https://bazilisx.github.io/antrim_map_tiles/Ballymena/12/<x>/<y>.jpg
```

---

## Why this approach (and what does NOT work in Google Earth Web)

These were learned the hard way:

- **KMZ super-overlays / NetworkLinks / region-based overlays** work in Google
  Earth **Desktop (Pro)** but **not** in Google Earth **Web**. This is why
  desktop overlays never carried over to the browser.
- **GroundOverlay of a single huge image** works in web but loses resolution when
  zoomed in.
- **Native Tile Overlay** (this method) is the reliable way to get high-res tiled
  rasters into Google Earth **Web**.
- **CORS matters:** Google Earth Web fetches tiles cross-origin, so the host must
  send `Access-Control-Allow-Origin: *`. GitHub Pages does this automatically —
  which is why this works. (A custom server that omits the CORS header would fail
  silently in the web version even if the URL loads fine in a browser.)
- The `.nojekyll` file disables Jekyll processing so all folders are served as-is.

---

## Map sets

### Town base maps (QGIS export, `.jpg`)

| Area      | Folder       | Zooms | Tiles | North | South | East | West | Source |
|-----------|--------------|-------|-------|-------|-------|------|------|--------|
| Belfast   | `Belfast/`   | 12–17 | 5,934 | 54.6516 | 54.5609 | -5.8035 | -6.0150 | NLS historical maps |
| Ballymena | `Ballymena/` | 12–17 | 8,933 | 54.9098 | 54.7896 | -6.1633 | -6.4023 | NLS historical maps |

URL pattern: `https://bazilisx.github.io/antrim_map_tiles/<Folder>/${z}/${x}/${y}.jpg`

### House-level maps (cut from the Kerr Historical Atlas, `.png`)

Added 25 December 2026. These are the maps of the Kerr Historical Atlas
(`3_Places/Maps/Historical_Atlas/` in the Genealogy_Data Dropbox folder), cut
into the same kind of tile pyramid as the two sets above. Each folder holds a
`tiles.json` with its bounds, zoom range, tile counts and the sheets it was
made from.

| Folder | Zooms | Tiles | MB | North | South | East | West | Source |
|--------|-------|-------|----|-------|-------|------|------|--------|
| `Goad_1887/` | 12–20 | 2,264 | 45.5 | 54.6053 | 54.5929 | -5.9205 | -5.9348 | Goad fire insurance plans, British Library scans on Wikimedia Commons |
| `Goad_1898/` | 12–20 | 2,160 | 38.5 | 54.6175 | 54.6020 | -5.9070 | -5.9294 | Goad fire insurance plans, British Library scans on Wikimedia Commons |
| `Goad_1898_sheets_53-57/` | 12–19 | 976 | 16.6 | 54.6185 | 54.6057 | -5.8974 | -5.9217 | Goad fire insurance plans, British Library scans on Wikimedia Commons |
| `Goad_1930_Millfield/` | 12–19 | 174 | 4.2 | 54.6055 | 54.5993 | -5.9302 | -5.9369 | Goad fire insurance plans, British Library scans on Wikimedia Commons |
| `Godfrey_Central_Belfast_1931/` | 12–19 | 2,310 | 46.8 | 54.6014 | 54.5870 | -5.9119 | -5.9465 | Alan Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans, own scans |
| `Godfrey_East_Belfast_1902/` | 12–19 | 1,929 | 29.5 | 54.5996 | 54.5853 | -5.8939 | -5.9217 | Alan Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans, own scans |
| `Godfrey_Shankill_1901/` | 12–19 | 2,835 | 34.4 | 54.6158 | 54.6014 | -5.9463 | -5.9841 | Alan Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans, own scans |
| `Godfrey_Oldpark_1901/` | 12–19 | 5,155 | 28.8 | 54.6302 | 54.6119 | -5.9462 | -6.0067 | Alan Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans, own scans |
| `Godfrey_Ballymena_1903/` | 12–19 | 2,864 | 25.1 | 54.8750 | 54.8606 | -6.2482 | -6.2863 | Alan Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans, own scans |
| `Belfast_1959-60/` | 12–19 | 1,339 | 28.0 | 54.6078 | 54.6000 | -5.9216 | -5.9579 | Ordnance Survey plans 130-13NE and 130-13NW, own copies. Sharpened (see notes) |
| `Ballymena_1964-65/` | 12–17 | 194 | 3.0 | 54.8715 | 54.8567 | -6.2460 | -6.2802 | Ordnance Survey plan 67-8, own copy |
| `Belfast_1950s/` | 12–17 | 211 | 4.9 | 54.6249 | 54.5987 | -5.9200 | -5.9541 | Housing Executive plans (Lower Shankill, Lower Oldpark, Tiger's Bay) |
| `Peters_Hill_1969/` | 12–17 | 54 | 0.9 | 54.6046 | 54.5989 | -5.9266 | -5.9417 | Extracts printed in a Queen's University Belfast paper |
| `Peters_Hill_1901/` | 12–16 | 21 | 0.5 | 54.6058 | 54.5988 | -5.9262 | -5.9433 | Extracts printed in a Queen's University Belfast paper |
| `Ballymena_1842/` | 12–16 | 34 | 0.6 | 54.8736 | 54.8601 | -6.2669 | -6.2881 | Ballymena plan of 1842, from an ArcGIS story map |
| `Belfast_street_growth_1600-1900/` | 12–17 | 1,175 | 19.6 | 54.6273 | 54.5784 | -5.8834 | -5.9576 | Street growth map, Royal Irish Academy, Irish Historic Towns Atlas |
| `Belfast_1830/` | 12–18 | 917 | 8.5 | 54.6103 | 54.5902 | -5.9103 | -5.9409 | Belfast about 1830, Royal Irish Academy, Irish Historic Towns Atlas |
| `Goad_key_1898/` | 12–17 | 247 | 4.3 | 54.6251 | 54.5992 | -5.8948 | -5.9375 | Goad key plan of the harbour sheets, British Library scan on Wikimedia Commons |
| `Goad_key_1887/` | 12–18 | 407 | 5.0 | 54.6066 | 54.5907 | -5.9128 | -5.9376 | Goad key plan of the city sheets, British Library scan on Wikimedia Commons |

Total: 25,266 tiles, 344 MB.

URL pattern: `https://bazilisx.github.io/antrim_map_tiles/<Folder>/${z}/${x}/${y}.png`

Notes on these sets:

- **Every tile is named `.png`.** A tile that the map fills completely holds
  JPEG data under that name, because JPEG is much smaller. A tile on the edge
  of a sheet is a real PNG with a clear background, so the map underneath shows
  past the edge. Google Earth Web and browsers read both by content.
- **Deepest zoom.** Each set goes down to the first zoom that holds the full
  detail of its scan: zoom 20 for the Goad plans (about 11 pixels per metre),
  zoom 19 for the Godfrey sheets (about 5.5), zoom 16 to 18 for the rest.
  A deeper zoom would add tiles and no detail.
- **One depth per set.** Every sheet in a folder is cut to the same deepest
  zoom. Goad 1898 sheets 53 to 57 were scanned at half the detail of the other
  1898 sheets, so they have their own folder.
- **`Belfast_1959-60` is sharpened.** The two plans are photographs of paper
  sheets at about 2.5 pixels per metre, grey on grey. Before cutting, the
  picture is doubled in size, its greys are stretched and its edges sharpened
  (`--enhance`), and the set goes one zoom deeper than the photo needs, so
  Earth does not enlarge soft tiles itself. This makes the lines and the
  larger house numbers easier to read. It adds no detail: the small house
  numbers are only as clear as the photo.
- **Missing tiles.** The sets are sparse, so most requests outside a sheet
  get a 404. `404.html` in the repo root keeps that reply to a few bytes in
  place of GitHub's 9 KB page.
- **How they are cut.** `kdb_map_tiles.py` in the private Kerr_Genealogy repo
  (`7_Automation/repo_tools/kerr_database/`) places each sheet with the atlas's
  own position numbers, then halves the picture for each shallower zoom.
  Command: `python3 kdb_map_tiles.py build --atlas <atlas folder> --out <this repo>`.

### What was learned about tile overlays in Google Earth Web (25 December 2026)

- Earth draws every tile overlay **under** every image overlay (a picture added
  from a KML or KMZ file). A picture layer that covers the same ground hides
  the tiles. Lines and pins draw above the tiles.
- Among tile overlays, the one **lower in the list** is drawn on top.
- New tile overlays go into the folder that is selected when you choose
  Add, Tile overlay.
- When you open a project and zoom in past a set's deepest zoom, Earth keeps
  showing the deepest tiles, enlarged. If you add or edit an overlay while
  already zoomed in past its deepest zoom, it stays blank until you zoom out
  once.
- The first time a project loads tiles from this site, Earth asks to allow
  content from `bazilisx.github.io`.
- Earth keeps a layer's **Tile coverage box to one decimal of a degree**. A box
  typed as 54.6019 is stored as 54.6. After the project is reloaded, Earth
  cuts the layer off at the stored box, and a box that rounds to nothing draws
  nothing. So type each edge rounded **outward** to one decimal: for the
  Belfast sets, North 54.7, South 54.5, West -6.0 or -6.1, East -5.8 or -5.9.
  The `Belfast/` base set runs south to 54.5609, so a South edge typed as
  54.5609 is stored as 54.6 and cuts the map off there. Use 54.5.
- What you see right after adding or editing an overlay is not what a fresh
  load shows (the box is not applied yet). Judge a layer only after reloading
  the page.
- With every old picture overlay removed and 21 tile overlays switched on, a
  fresh load sharpens fully. The earlier blur came from picture overlays lying
  over the tiles, and from nothing in the tiles.
