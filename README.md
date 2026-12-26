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

Google Earth asks this site for every tile of every layer in view. When 21
layers were switched on at once, GitHub Pages answered "Rate limit exceeded"
for some minutes and the maps went blank or stayed blurry (seen 25 December
2026). So the Earth project uses **a few merged sets**: in each one the maps
already lie over one another, the sharpest scan on top.

| Folder | Zooms | Tiles | MB | North | South | East | West | Holds, bottom to top |
|--------|-------|-------|----|-------|-------|------|------|----------------------|
| `Belfast_detail_combined/` | 12–20 | 16,829 | 218.6 | 54.6302 | 54.5853 | -5.8939 | -6.0067 | Every house-level Belfast map: 1959–60 Shankill sheet, Godfrey Oldpark 1901, Shankill 1901, East Belfast 1902, Central Belfast 1931, 1959–60 Letitia Street and York Street sheet, Goad 1898 sheets 53–57, Goad 1930 Millfield, Goad 1898, Goad 1887 |
| `Goad_plans_Belfast/` | 12–20 | 5,273 | 97.7 | 54.6185 | 54.5929 | -5.8974 | -5.9369 | Goad fire insurance plans: 1898 sheets 53–57, 1930 Millfield, 1898, 1887 |
| `Godfrey_Belfast/` | 12–19 | 11,611 | 135.5 | 54.6302 | 54.5853 | -5.8939 | -6.0067 | Alan Godfrey Edition sheets: Oldpark 1901 (with the Ligoniel inset), Shankill 1901, East Belfast 1902, Central Belfast 1931 |
| `Belfast_1959-60/` | 12–19 | 1,339 | 28.0 | 54.6078 | 54.6000 | -5.9216 | -5.9579 | Ordnance Survey plans 130-13NE and 130-13NW, own copies, sharpened (see notes). The only maps here that print house numbers on Letitia Street |
| `Belfast_index_maps/` | 12–18 | 1,821 | 23.6 | 54.6273 | 54.5784 | -5.8834 | -5.9576 | Street growth 1600 to 1900 (RIA), Goad key 1898, Goad key 1887, Belfast about 1830 (RIA) |
| `Belfast_extracts_1901-1969/` | 12–17 | 235 | 5.3 | 54.6249 | 54.5987 | -5.9200 | -5.9541 | Low-detail extracts: Peter's Hill 1901, Housing Executive plans of the 1950s, Peter's Hill 1969 |
| `Belfast_1830/` | 12–18 | 917 | 8.5 | 54.6103 | 54.5902 | -5.9103 | -5.9409 | Belfast about 1830, one map (redrawn by the Royal Irish Academy for its town atlas) |
| `Belfast_street_growth_1600-1900/` | 12–17 | 1,175 | 19.6 | 54.6273 | 54.5784 | -5.8834 | -5.9576 | Street growth 1600 to 1900, one map (Royal Irish Academy, drawn over a present-day street map) |
| `Goad_key_1887/` | 12–18 | 407 | 5.0 | 54.6066 | 54.5907 | -5.9128 | -5.9376 | Key sheet of the Goad city plans, 1887 |
| `Goad_key_1898/` | 12–17 | 247 | 4.3 | 54.6251 | 54.5992 | -5.8948 | -5.9375 | Key sheet of the Goad harbour plans, 1898 |
| `Peters_Hill_1901/` | 12–16 | 21 | 0.5 | 54.6058 | 54.5988 | -5.9262 | -5.9433 | Extract, Peter's Hill and Smithfield, 1901 |
| `Belfast_1950s/` | 12–17 | 211 | 4.9 | 54.6248 | 54.5987 | -5.9200 | -5.9541 | Three extracts of Housing Executive plans, 1950s |
| `Peters_Hill_1969/` | 12–17 | 54 | 0.9 | 54.6046 | 54.5989 | -5.9266 | -5.9417 | Extract, Peter's Hill and Letitia Street, 1969 |
| `Godfrey_Ballymena_1903/` | 12–19 | 2,864 | 25.1 | 54.8750 | 54.8606 | -6.2482 | -6.2863 | Alan Godfrey Edition, Ballymena 1903 |
| `Ballymena_1964-65/` | 12–17 | 194 | 3.0 | 54.8715 | 54.8567 | -6.2460 | -6.2802 | Ordnance Survey plan 67-8, own copy |
| `Ballymena_1842/` | 12–16 | 34 | 0.6 | 54.8736 | 54.8601 | -6.2669 | -6.2881 | Ballymena plan of 1842, from an ArcGIS story map |

URL pattern: `https://bazilisx.github.io/antrim_map_tiles/<Folder>/${z}/${x}/${y}.png`

26 December 2026: `Belfast_index_maps/` and `Belfast_extracts_1901-1969/` each lay
several different maps over one another, so in Earth one layer looked like two maps
stitched together. Each of those maps now has its own set (the seven rows from
`Belfast_1830/` to `Peters_Hill_1969/`), and Earth uses those. The two merged sets
stay on the site but are no longer used.

Sources: Goad plans are British Library scans on Wikimedia Commons, except
the four 1930 Millfield sheets, which are small preview pictures that carry
an `oldstreetmaps.co.uk` watermark. Godfrey sheets are own scans of the Alan
Godfrey Edition reprints of the Ordnance Survey 1:1,056 town plans.

**In the Earth project**, folder "Historic Maps" holds four folders. Earth
draws a layer lower in the list on top, so the order is coarse to fine:

1. "1 Town base maps, 1888-1915 (keep on)": `Belfast/` and `Ballymena/`.
2. "2 Small-scale maps, 1830 to 1969 (off)": `Belfast_index_maps/`,
   `Belfast_extracts_1901-1969/`, `Ballymena_1842/`, `Ballymena_1964-65/`.
   They cover the town base, so they are switched off. Being above folder 3
   in the list, they never cover a detailed map.
3. "3 Detailed maps, combined (keep on)": `Belfast_detail_combined/` and
   `Godfrey_Ballymena_1903/`. With folder 1, two layers answer any view of
   Belfast and two any view of Ballymena.
4. "4 Single map types (off, already in folder 3)": `Godfrey_Belfast/`,
   `Belfast_1959-60/`, `Goad_plans_Belfast/`, to look at one map type alone.

Fresh loads timed on 25 December 2026, 3D buildings off, camera about 280 m:
the maps were sharp 14 to 16 seconds after the link was opened, with the
default layers (Letitia Street, Gordon Street) and with all four folders on
(Letitia Street, Gordon Street, Ballymena, three loads within three minutes,
no rate limit). Keep **3D buildings off** (View, Basemap settings): with it
on, today's buildings stand through the old maps and hide them.

Sets replaced by the merged ones and removed from the site on 25 December
2026 (they are in the git history, and `kdb_map_tiles.py build` cuts them
again): `Goad_1887`, `Goad_1898`, `Goad_1898_sheets_53-57`,
`Goad_1930_Millfield`, `Godfrey_Central_Belfast_1931`,
`Godfrey_East_Belfast_1902`, `Godfrey_Shankill_1901`, `Godfrey_Oldpark_1901`,
`Belfast_1950s`, `Peters_Hill_1969`, `Peters_Hill_1901`, `Belfast_1830`,
`Belfast_street_growth_1600-1900`, `Goad_key_1898`, `Goad_key_1887`.

Notes on these sets:

- **Every tile is named `.png`.** A tile that the map fills completely holds
  JPEG data under that name, because JPEG is much smaller. A tile on the edge
  of a sheet is a real PNG with a clear background, so the map underneath shows
  past the edge. Google Earth Web and browsers read both by content.
- **Deepest zoom.** A tile exists at a zoom where at least one map in the set
  has detail for it: zoom 20 for the Goad plans (about 11 pixels per metre),
  zoom 19 for the Godfrey sheets (about 5.5) and the 1959–60 plans. Under a
  Goad tile, a Godfrey sheet that stops at zoom 19 shows enlarged.
- **`Belfast_1959-60` is sharpened.** The two plans are photographs of paper
  sheets at about 2.5 pixels per metre, grey on grey. Before cutting, the
  picture is doubled in size, its greys are stretched and its edges sharpened
  (`--enhance`), and the set goes one zoom deeper than the photo needs, so
  Earth does not enlarge soft tiles itself. This makes the lines and the
  larger house numbers easier to read. It adds no detail: the small house
  numbers are only as clear as the photo.
- **Missing tiles.** The sets are sparse, so requests outside a sheet get a
  404. `404.html` in the repo root keeps that reply to a few bytes in place
  of GitHub's 9 KB page.
- **How they are made.** `kdb_map_tiles.py` in the private Kerr_Genealogy repo
  (`7_Automation/repo_tools/kerr_database/`). `build` places each sheet with
  the atlas's own position numbers and halves the picture for each shallower
  zoom. `merge` lays finished sets over one another, the last on top, and
  copies a tile's bytes unchanged where one map fills it.

### Redrawn vector map (pilot, 25 December 2026)

`Vector_map_pilot/` (zooms 15–21, 1,178 tiles) is a redrawing, not a
scan. Building outlines, street edges, street names, house numbers and
business names are traced from the scans and drawn in one style, so the map
looks the same everywhere and stays crisp at every zoom. The pilot covers two
blocks: Gordon Street from Goad sheet 11 of 1887, and Letitia Street from the
Ordnance Survey plan of 1959 to 1960 (rough, because that photo is soft; its
house numbers are doubtful readings and are drawn in grey). The data behind
it and the tool (`kdb_vector_map.py`) are in the Kerr_Genealogy repository.

A third part was added later on 25 December 2026: Peter's Hill, Old Lodge Road,
California Street, Upton Street, Alton Street, Sidney Street, Kildare Street,
Park Street, Upper Library Street, Kent Street and North Street, from the
sharp close photo of the 1959 to 1960 plan. Its 211 house numbers and names
were read twice, by two readers who did not see each other's reading.

Corrected 25 December 2026 (evening): the drawing was audited against the
printed sheets, because it held lines and shapes that the print does not have
(printed crosses through buildings, hydrant circles, lettering and block
numbers traced as walls, stains on the faded 1898 sheets). The tracer was
corrected, every sheet was looked through piece by piece beside its original,
and what was still wrong was taken out. The set now holds 13,581 tiles (zooms
15–21, 28.9 MB) from 22 Goad sheets of 1887 and 1898 (sheets 2 to 14, 42, 44
to 47 and 49) and the two parts of the 1959 to 1960 plan. Eleven harbour, dock
and railway sheets (43, 48, 50 to 57) are held back until their drawing is
clean. Where a made-up line was taken out, a real line beside it can have a
short gap, and some large faded mills have lost part of their outline.

Later the same evening the real walls that the corrections had taken out with
the faults were drawn again from the print (about 1,370 m: thin printed lines
that are straight for 2.5 m and join the drawing), and tinted shapes left
without an outline round lettering were removed. Some gaps remain where the
printed line is too faint or too broken to find.

House numbers, 25 December 2026 (late evening): 2,395 printed house numbers of
eight Goad sheets (6, 7, 11, 12, 14, 42, 44, 47) are drawn at their place on
the frontage. Each was read twice from the scan by readers who did not see
each other's reading; where the two differed the print was looked at a third
time. A number still in doubt is drawn in grey.

Later the same night the numbers of eleven more Goad sheets (2-1, 3, 4, 5, 8-1,
9, 10-1, 13, 45, 46, 49) were added the same way: 2,050 more, so 4,445 printed
house numbers from 19 sheets are now drawn.

26 December 2026: the whole sheet of the 1959 to 1960 plan (Letitia Street,
Peter's Hill, York Street) is drawn, with its kerbs as dashed lines, where
before only two parts of it were. The plan prints a 100 m grid, lettering on
buildings and a light shading on streets and courts; each was drawn as walls
or buildings at first and was taken out. Where a Goad sheet covers the same
ground the Goad drawing is shown, because the house numbers were read from it.
64 street names and 29 building names of the plan were added from two
readings. The set now holds 18,078 tiles. Known faults: 64 places where a
printed wall, kerb or tint is missing, and a strip about 35 m wide on the west
edge of the sheet where the photograph is washed out.

URL: `https://bazilisx.github.io/antrim_map_tiles/Vector_map_pilot/${z}/${x}/${y}.png`,
box north 54.7, south 54.6, east -5.9, west -6.0.

### Line map, second version (26 December 2026)

`Line_map_v2/` (zooms 15–21, 27,457 tiles, 127 MB) is the redrawn map made a
new way for the two sheets of the Ordnance Survey plan of 1959 to 1960. The
picture is cleaned to black and white, lettering, numbers and specks are
taken out, and what is left is turned into straight lines of one width:
blocks and their divisions, buildings in one light tint, kerbs as dashed
lines. The Shankill sheet is drawn for the first time (9,532 buildings), and
the Letitia Street, Peter's Hill and York Street sheet is drawn again the
same way (4,474 buildings). The 22 Goad sheets and all house numbers are the
same as in `Vector_map_pilot/`, which stays as it was for comparison. The
Shankill sheet has 141 street names and 39 building names from two readings;
its house numbers are not read yet. Known faults, from a sample check of 12
places on the Shankill sheet: about 9 faults per 100 m square, mostly a solid
kerb at a gateway or corner drawn as a wall, a kerb with a piece missing, or
a faint wall missing. The tool is `kdb_clean_sheet.py` in the Kerr_Genealogy
repository.

URL: `https://bazilisx.github.io/antrim_map_tiles/Line_map_v2/${z}/${x}/${y}.png`,
box north 54.7, south 54.5, east -5.9, west -6.0.

### Sharp close photos of the 1959 to 1960 plan (25 December 2026)

`Belfast_1959-60_sharp_photos/` (zooms 15–20, 245 tiles, 4.5 MB) lies over
`Belfast_1959-60/` where a close photo of the same plan is sharper than the
whole-sheet photo: Peter's Hill, Carrick Hill and California Street, and
Smithfield, Winetavern Street and Gresham Street (about 0.06 square km). The
close photos were taken at an angle, so each was fitted to the whole sheet
from matching points and straightened onto its grid. Only the parts in focus
are kept, and the tiles are clear everywhere else. The house numbers printed
on the plan can be read here. The tool (`kdb_photo_fit.py`) and the fits are
in the Kerr_Genealogy repository.

URL: `https://bazilisx.github.io/antrim_map_tiles/Belfast_1959-60_sharp_photos/${z}/${x}/${y}.png`,
box north 54.7, south 54.6, east -5.9, west -6.0.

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
- Two things made the maps blurry or blank on 25 December 2026: old picture
  overlays lying over the tiles, and the rate limit below.
- **Rate limit.** GitHub Pages answers "Rate limit exceeded. Please wait a
  few minutes before retrying your request." when one address asks for too
  much at once. Two all-layers-on loads of 21 tile overlays within two
  minutes were enough. While it lasts, every tile layer from this site is
  blank, or stays at whatever zoom it had reached. Keep the number of layers
  that are switched on small.
