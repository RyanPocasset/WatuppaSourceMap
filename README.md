# Watuppa Ponds and Pocasset Swamp: pollution sources and land-use legacy (public version)

Interactive map of the state and EPA pollution-source records in and around the Quequechan River watershed (Fall River and Westport, Massachusetts; Tiverton, Rhode Island), sorted by where each site's surface runoff goes: to one of six study units (North Watuppa Pond, the Wilson Road pond-swamp, South Watuppa Pond, Stafford Pond, Sucker Brook and the Pocasset Cedar Swamp), to the Quequechan River below the ponds, or out of the watershed. Of the 526 records in view (426 from the states, 100 from EPA), 96 drain to the six units and 54 to the Quequechan below the ponds.

It also carries each unit's drainage from lidar routing, dashed overland paths from the larger regulated sites to the unit they reach, landfill outlines, waters each state lists as impaired, drinking-water protection areas, monitoring stations, and land use from 1971 to 2020 (Massachusetts 1971, 1985, 1999 and 2005; Rhode Island 1988, 1995, 2003–04 and 2020). Seven stories follow the threads: one watershed in two states, the industrial park at the reservoir's head, the sites that drain past the ponds, the Tiverton side, fifty years of land use, what has been measured, and the two water supplies and a reserve.

The base map is leaf-off imagery (MassGIS spring 2025 and RIGIS March 2026), with USGS 3DEP lidar relief as the alternative.

Produced by **PPLT AGIKS**, Pocasset Pokanoket Land Trust.

**Live map:** https://ryanpocasset.github.io/WatuppaSourceMap/

**Companion map:** the pollution map, https://ryanpocasset.github.io/WatuppaPollutionMap/ (repo `WatuppaPollutionMap`), predicts where soil and peat along the six units are most likely to exceed a residential standard for metals, and carries the sample drawn to test it. The two pages link to each other.

**This public build leaves out** owner names, field records, cultural-resource and burial locations, and records for private homes (5 Massachusetts cleanup sites, 1 use limitation and 27 home heating-oil tank sites in Rhode Island). The Water Quality Portal stations in PPLT's own ArcGIS layer are private, so the map shows the portal's public stations instead.

**A record means a program has a file on a site, not that the site pollutes the ponds.** Check each record's current status with MassDEP or RIDEM before citing it.

## Contents

| Path | What it holds | Files |
|---|---|---|
| `index.html` | The map page | 1 |
| `data.js` | All map layers, stories and summary numbers | 1 |
| `lib/` | Leaflet 1.9.4 script, stylesheet and license | 3 |
| `base/` | Leaf-off base map: an overview and 28 tiles | 29 |
| `relief/` | Lidar relief | 1 |
| `landuse/` | Land use, one image per year and state | 8 |
| `data/` | All 526 records as CSV, GeoJSON and KML, the drainage areas and the study-unit outlines | 5 |
| `LICENSE` | Copyright notice (all rights reserved) | 1 |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | 1 |

About 19.7 MB in total. Everything loads by relative path, Leaflet included, except Google Fonts (the page falls back to system fonts without them).

## Downloads

The Map tab's **Download** section builds files for the records you pick: all records, those that reach the six study units, those draining to one unit, or those draining to the Quequechan below the ponds.

- **Records (CSV):** record type, name, address, agency record number, status, where its runoff goes, overland path length, data source, latitude and longitude.
- **GIS files (ZIP):** the same records as GeoJSON and KML, with the drainage areas, the study-unit outlines and a README.

On GitHub Pages these are ordinary browser downloads. In the claude.ai artifact viewer, each download asks the viewer to confirm. The full set also sits in `data/`.

## Hosting

This repo is the whole site: GitHub Pages serves it from `main` / `(root)` (Settings → Pages → Deploy from a branch), with the empty `.nojekyll` file telling Pages to serve files as they are. The companion link and the address written into downloaded READMEs come from `companion_url` and `self_url` at the start of `data.js`; change them if either repo moves or is renamed.

GitHub's browser uploader takes up to 100 files per commit, and this repo is 51 files, so it fits in one. Drag in the folder's contents with their subfolders (`lib`, `base`, `relief`, `landuse`, `data`) so the paths are kept.

## Embed in ArcGIS StoryMaps

1. Add a block → **Embed** → paste the page URL → choose the interactive **Embed** display, not Card.
2. 650–800 px tall works well. In narrow frames the side panel starts closed, and readers open it with **Layers & info**.
3. In sidecars and guided slides, embed the same page several times with different URL parameters so each slide opens on its own view.

## URL parameters

| Parameter | Values | Effect |
|---|---|---|
| `place` | `huc`, `NW`, `WR`, `SW`, `ST`, `SB`, `PS`, `QR`, `park`, `corys`, `bfi` | Zooms there and shows its numbers |
| `base` | `leafoff`, `relief`, `none` | Base map |
| `ma` | `none`, `ma1971`, `ma1985`, `ma1999`, `ma2005` | Massachusetts land-use year |
| `ri` | `none`, `ri1988`, `ri1995`, `ri2003`, `ri2020` | Rhode Island land-use year (`ri2003` is the 2003–04 map) |
| `only` | `1` | Shows only sites whose runoff reaches the six study units |
| `layers` | Comma list of layer keys | Only these layers start on |
| `story` | Story key | Opens the story, turns on its layers and zooms to it |
| `tab` | `map`, `stories`, `about` | Which panel tab is open |
| `panel` | `0` closed, `1` open | Side panel state |

Where a host passes only the part of a link after `#` (the claude.ai artifact viewer, for one), `#story-<key>`, `#place-<key>` and `#about` do the same jobs.

Place keys: `huc` the whole watershed, `NW` `WR` `SW` `ST` `SB` `PS` the land draining to each study unit, `QR` Fall River below the ponds, `park` the industrial park at the head of North Watuppa, `corys` Cory's Lane Disposal Area in Tiverton, `bfi` the BFI landfill on Airport Road.

Layer keys:

- Where the water goes: `drain` (drainage of each study unit), `paths` (overland paths from regulated sites), `units` (the six study units), `huc` (Quequechan River watershed)
- Cleanups: `c21e` (open Massachusetts cleanups), `aul` (Massachusetts use limitations), `riremed` (Rhode Island remediation cases and land-use restrictions), `cerclis` (EPA Superfund inventory, Rhode Island), `bf` (EPA brownfields)
- Landfills and dumps: `waste` (landfills, dumps and waste facilities), `lfpoly` (landfill and dumping-ground outlines, Massachusetts)
- Industry, chemicals and permits: `tura` (Toxics Use Reduction Act filers), `tri` (EPA Toxics Release Inventory filers, with the chemicals each reported), `lqg` (large hazardous-waste generators and recyclers), `major` (major permitted facilities), `tier2` (hazardous chemical storage), `permit` (discharge permits: MassDEP groundwater permits, RIDEM RIPDES permits and the NPDES permits EPA issues in Massachusetts)
- Fuel tanks: `lust` (leaking underground tanks), `ust` (underground and aboveground tanks)
- Stormwater and listed waters: `outfall` (stormwater outfalls, Rhode Island), `listed` (impaired waters), `dams`
- Drinking-water protection: `prot` (water-supply watersheds and Zone A)
- Monitoring: `mon` (MassDEP stations and Water Quality Portal locations)
- Water and land: `water`, `streams`, `pplt` (PPLT lands), `towns` (town and state lines), `roads`

Story keys: `watershed`, `park`, `below`, `tiverton`, `landuse`, `measured`, `supply`.

Examples, appended to the page URL:

- `?story=park&panel=0` shows the industrial park's sites and their runoff paths into the Wilson Road wetland.
- `?story=tiverton&panel=0` shows the outfalls, tanks and the old dump on the Tiverton side.
- `?place=SW&only=1&panel=0` shows only the records that drain to South Watuppa Pond.
- `?place=huc&ma=ma1971&ri=ri1988&layers=units,huc,roads&panel=0` shows the earliest land-use map from each state.

## How the numbers were made

- **Site records:** every MassDEP and RIDEM record in view as of December 2026 (the list is in the About tab). Points sit where the agencies put them, often at a street address. EPA adds what the state layers leave out: Toxics Release Inventory filers with the chemicals each reported and the years, brownfield properties, and the industrial stormwater, no-exposure, individual and general discharge permits it issues in Massachusetts, all from its Facility Registry Service and Envirofacts (construction-site permits are left out, and permit status wasn't checked). Use-limitation outcomes are spelled out where MassGIS defines the RAO class (A-2, A-3, A-4, B-2); codes the state layers don't define (MassDEP outcome codes PA, TF and TN, and RIDEM tank-case codes such as SRO and AUI) are shown as recorded. Tanks are grouped by site.
- **Where each site drains:** USGS 3DEP 10 m elevation, labelled by priority-flood routing (Barnes and others 2014) from the six study units, with the Quequechan River, Cook Pond, tidewater and the map edge as other outlets. Each site takes the label of its cell, and the dashed lines follow its runoff downhill until it reaches a unit. Checked against the state water-supply watersheds: 7,316 acres to North Watuppa with the Wilson Road wetland (MassDEP 7,385), 9,106 to South Watuppa with Stafford Pond and Sucker Brook (MassDEP 9,561), 1,431 to Stafford Pond (RIDEM 1,297).
- **Land-use legacy:** MassGIS 1971, 1985 and 1999 (21 classes) and 2005, and RIGIS 1988, 1995, 2003–04 and 2020, regrouped into eleven classes and drawn at about 7 m. Woods, wetlands, brush and water are left clear so the photo shows through. Massachusetts mapped 2005 by a different method, so compare it with the earlier years with care. The acreage table counts only land inside the Quequechan River watershed.
- **Imagery:** MassGIS and RIGIS tiles mosaicked and color-matched across the state line, then cut into WebP tiles; nothing in the photos is altered.

**Check before relying on it.** Routing follows the ground surface. It cannot see culverts, storm drains, Fall River's combined sewers or groundwater, so a site on the wrong side of a buried pipe can be sorted wrongly. Whether the Pocasset Cedar Swamp drains to Sucker Brook or to Cook Pond is still unresolved.

Two layers in the ArcGIS source map are not repeated here: MassGIS 2016 land cover and land use, which sorts land by assessor use and does not separate dumps, pits or orchards, and Rhode Island's Land Use 2025 map, a 2006 plan for future land use rather than a record of it.

## Sources and credits

- MassDEP via MassGIS: Chapter 21E Tier-classified sites, activity and use limitations, solid waste disposal sites, TURA, hazardous waste and major facilities, groundwater discharge permits, water quality monitoring stations, surface water supply watersheds and protection zones, land use 1971–2005.
- RIDEM: regulated facilities (site remediation, ELUR, CERCLIS, landfills, solid waste, tanks, leaking tanks, Tier II, RIPDES, power plants, outfalls, dams), stormwater-impaired waters and drinking water supply watersheds; RIGIS land use 1988–2020.
- EPA: Facility Registry Service (Toxics Release Inventory filers, brownfields, Massachusetts NPDES permits) and Envirofacts TRI chemical reports, December 2026; EPA Region 1 response and news records for Nu-Chrome.
- Water Quality Portal (USGS, EPA, NWQMC) monitoring locations; USGS NHD and Watershed Boundary Dataset; MassDEP draft 2024/2026 Integrated List.
- Imagery and terrain: MassGIS 2025 aerial imagery; RIGIS March 2026 orthophotography; USGS 3DEP 10 m elevation and multidirectional hillshade.
- Roads and boundaries: US Census TIGER; PPLT lands from RIDEM tax parcels.
- Leaflet 1.9.4, BSD-2-Clause (`lib/LEAFLET-LICENSE.txt`).

Data layers keep their providers' terms.

Cite as: Pocasset Pokanoket Land Trust, AGIKS. 2026. *Watuppa Ponds and Pocasset Swamp: pollution sources and land-use legacy* [interactive map]. Version of December 2026.

## License

© 2026 Pocasset Pokanoket Land Trust. All rights reserved. You're welcome to use the site, link to it and embed it unchanged with its credit; the code, text and data aren't licensed for reuse without permission. Third-party data and libraries keep their own terms. See [`LICENSE`](LICENSE).
