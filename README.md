# Backyard Homes PA: lot data

Lot records and parcel tiles for the Testing mode of Backyard Homes PA. The app reads these files over the web.
Nothing here runs. This repository only serves files through GitHub Pages.

Not legal advice. Not a zoning determination. Not a survey. Parcel lines come from public records and are not
survey lines. Check every answer with the city before you build.

## What is here

| Place | Data version | Built | Lots | Tracts | Inputs (date) | Rules checked on | Size |
|---|---|---|---|---|---|---|---|
| Allentown | `allentown-20261116-b1e77f74ac` | 2026-11-16 | 29,158 | 31 | lots 2026-11-12, buildings 2026-11-12, streets 2026-11-13 | 2026-11-10, 2026-11-11 | 118 MB |
| Centre_County | `centre_county-20261116-3f43ace3b4` | 2026-11-16 | 3,484 | 3 | lots 2026-11-13, buildings 2026-11-13, streets 2026-11-13 | 2026-11-10, 2026-11-13 | 30 MB |
| Chester_County | `chester_county-20261116-aa5d870e34` | 2026-11-16 | 14,847 | 15 | lots 2026-11-14, buildings 2026-11-14, streets 2026-11-14 | 2026-11-10, 2026-11-13 | 104 MB |
| Montgomery_County | `montgomery_county-20261118-e05e33d1ea` | 2026-11-18 | 26,119 | 28 | lots 2026-11-14, buildings 2026-11-14, streets 2026-11-14 | 2026-11-10, 2026-11-11, 2026-11-13 | 108 MB |
| Philadelphia | `philadelphia-20261114-2a67293eaa` | 2026-11-14 | 459,998 | 385 | lots 2026-11-11, buildings 2026-11-11, streets 2026-11-11 | 2026-11-10 | 448 MB |
| Pittsburgh | `pittsburgh-20261118-c11c62f00e` | 2026-11-18 | 92,081 | 128 | lots 2026-11-11, buildings 2026-11-11, streets 2026-11-11 | 2026-11-10 | 188 MB |

```
lots/<place>/manifest.json            data version, build date, counts
lots/<place>/stats.json               city-wide shares per scenario
lots/<place>/lot_tract.json           lot id to census tract
lots/<place>/detail/<GEOID>.json.gz   lot records of one census tract (gzip JSON)
lots/<place>/detail/<GEOID>.geom.json.gz   geometry of a large tract, split out
lots/<place>/tiles/parcels.pmtiles    parcel outlines, read by byte range
lots/<place>/tiles/lots.pmtiles       the same outlines with each lot's answer per scenario and unit type
lots/<place>/tiles/overview.pmtiles   grid squares where there are lots, for the zoomed-out map
lots/<place>/tiles/terrain.pmtiles    ground heights (Terrarium PNG tiles, zoom 10 to 15 or 16, see the file header) for the 3D map
lots/<place>/addresses/index.json.gz  street names of the place, for the address search of the assistant
lots/<place>/addresses/shards/<key>.json.gz   house number, lot id, tract and town of each lot on the streets that start with <key>
```

The `.json.gz` files are served as plain gzip bytes. The app decompresses them in the browser.

Each record holds the lot outline, the address, buildings, land cover, zoning, the rules per scenario, the fit
result and a few public facts about the house (year built, living area, stories, ZIP code). No owner names. No
mailing addresses. No assessed values and no sale dates or prices: those stay out of the published files.

## Sources

- Philadelphia: City of Philadelphia layers on OpenDataPhilly and the city ArcGIS services (parcels, OPA, footprints,
  zoning, overlays, historic, flood, steep slope, streets). Philadelphia Land Cover 2018 (University of Vermont with
  the City of Philadelphia). OpenStreetMap service roads.
- Pittsburgh: Allegheny County layers via PASDA (parcels, roof outlines, street centerlines). City of Pittsburgh
  ArcGIS Online layers (zoning, overlays, historic, steep slope, landslide prone). Allegheny County property
  assessments (WPRDC). Microsoft Global ML Building Footprints. High resolution land cover for Pittsburgh watersheds
  2019 (University of Vermont).
- Allentown: City of Allentown GIS services (parcels with land use, tax parcel use code, units and ZIP, Zone
  Allentown zoning per parcel, zoning overlays, historic districts, building outlines, street centerlines with
  cartway widths, the A, B and C street designation of the zoning map). Microsoft Global ML Building Footprints for
  outlines the city layer misses. USGS 3DEP 1 m DEM.
- Chester County (West Chester, Phoenixville, West Vincent, Malvern, East Brandywine): Chester County GIS layers on
  ArcGIS Online (parcels with the land use code, the compiled municipal zoning, road centerlines, municipal
  boundaries). DVRPC 2015 building footprints with estimated heights. Microsoft Global ML Building Footprints for
  outlines the 2015 set misses. Census 2020 ZIP Code Tabulation Areas.
- Centre County (College Township): Centre County GIS OpenData service (parcels with living area, address points,
  the unofficial combined zoning layer, buildings with heights, road centerlines). Microsoft Global ML Building
  Footprints for outlines the county layer misses.
- Montgomery County (Narberth, Lower Merion, Upper Dublin): Montgomery County GIS (parcels, the Board of Assessment
  land table for land use, living units and property ZIP, the aggregated municipal zoning, street centerlines).
  Microsoft Global ML Building Footprints. Census 2020 ZIP Code Tabulation Areas.
- Ground heights (all places): USGS 3DEP 1 m DEM, public domain. Used for the slope numbers and the terrain tiles.
- All places: US Census TIGER 2020 tracts. HUD Small Area Fair Market Rents. FEMA National Flood Hazard Layer.
- Rules: city zoning codes and state bills, each cited with its link and the date it was checked.

## Licence notes

These notes repeat what the providers state. They are not legal advice.

- Some city and county layers have no stated licence. The Allegheny County layers on PASDA state no licence and say
  "informational purposes only". The City of Pittsburgh layers state no licence (WPRDC lists "License not
  specified"). The City of Philadelphia License says free public use and keeps all rights, but does not say whether
  copies may be republished. The City of Allentown layers state no licence (copyright text "City GIS"). The Chester
  County, DVRPC and Centre County layers state no licence. Montgomery County says its zoning layer is "a free and open
  resource".
  Republishing these derived files may need the provider's permission. Ask the provider.
- Microsoft building footprints and OpenStreetMap are under the ODbL. The Pittsburgh, Allentown, Chester County and
  Centre County building outlines mix county, city or regional and Microsoft outlines, the Montgomery County outlines
  are Microsoft's, and the Philadelphia alleys use OpenStreetMap. Data derived from them is shared under the ODbL:
  © Microsoft, © OpenStreetMap contributors.
- Allegheny County property assessments are CC0. Owner and mailing columns were dropped at download.
- Census, FEMA and other federal data are US government works.
- The full table is in `docs/LICENSES.md` of the app repository.

## Updating

Rebuilt from the lot build with `tools/publish_lots.sh` in the app repository. See `docs/HOSTING.md` there.
