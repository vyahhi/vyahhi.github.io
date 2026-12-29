# Data and methods — public research preview

Snapshot: `arlington-2026-12-28`. See [`public/data/manifest.json`](../public/data/manifest.json) for actual source URLs, dates, byte counts and hashes. Native state archives and federal point-cloud responses remain in ignored local storage.

Rendering in the current Medford fork: the [20-house Freeman Street pilot](freeman-pilot.md) uses seven dated, attributed 2019 Mapillary reference photos and two accepted 2021 LiDAR roof profiles. The [automated town-wide pass](automatic-accuracy.md) now applies 836 compatible profiles in total, withholds 168 incompatible cases, and adjusts inferred floor lines under fitted eaves. The [Center appearance pass](center-pilot.md) additionally covers five structures near the unchanged opening point. It includes a separately attributed OSM/USGS church tower component omitted by the older MassGIS roofprint; no Center main roof is an accepted gable fit. Other facades and unsupported roof forms remain upstream illustrations. Within it, exact windows, porch dimensions, compound roof details and hidden elevations remain illustrative. The measurement pipeline described below is separate from which profiles the current Walk draws.

## Source choice

The initial research found 18,500 town structure records, with a probable roof-elevation interpretation for `TopHeight − BaseElev`. A 24-location comparison supported elevation in feet. The first release used state/federal data. The current release incorporates the public municipal building and tree layers following the owner's explicit instruction to use them. Original source metadata, dates and attribution are retained; a blank source license field is not converted into a named license grant.

MassGIS native polygons and assessor tables are ingested separately. Only `FEE`/`TAX` parcel polygons are drawn. Their 12,592 identities are unique in this snapshot; condominium/other assessor addresses remain multiple associations with their original parcel. A structure links to parcels through measured polygon overlap, not a one-building/one-lot assumption.

Source geometry is Massachusetts State Plane Mainland meters (EPSG:26986), transformed to a local EPSG:2249 US survey foot grid. The drawing origin is `(746000, 2977000)`; coordinates are rounded to tenths of a foot for compact rendering. Original structure IDs, snapshot and source row are retained. Source imagery dates are not treated as construction dates. Most state outlines retain 2011 dates, with selected updates through April 2025; May 2026 is the package revision date.

## Heights

The federal project is `MA_CentralEastern_2021_B21`, work unit `MA_CentralEastern_1_2021`, spring 2021. It is read through the USGS public Entwine Point Tiles mirror. EPT horizontal coordinates are Web Mercator and are transformed to NAD83(2011) UTM 19N for measurements; source Z values are meters. All hierarchy ancestor levels through depth 10 are included, not just leaf nodes. The depth limit implies approximately 0.93 m nominal horizontal sample spacing locally, not full-density processing. Source point distribution remains nonuniform.

For each state outline:

1. Use class-6 building returns within a 0.5 m inset (the original polygon when the inset would disappear).
2. Use class-2 ground returns in the 1–5 m exterior ring.
3. Subtract median ground elevation from the 99th percentile roof elevation.
4. Require 20 roof returns, 10 ground returns, at least 0.5 sampled roof returns per square meter, and a height between 1 and 80 meters. Otherwise keep a reason and no displayed height.

13,491 state structures meet these rules. The original baseline had 1,695 without accepted LiDAR estimates. Municipal data now fills 986 of those gaps and adds 3,194 supported native outlines, yielding 17,671 heights among 18,380 structures (96.14%; 99.68% for structures at least 650 sq ft). The 709 remaining unknowns stay flat outlines. This is evidence coverage, not an independently established accuracy percentage.

## Municipal building integration

`scripts/fetch_town.py` pages the public Arlington Structures layer in object-ID order with count and uniqueness checks, requesting only geometry and an explicit attribute allowlist. `scripts/town_data.py` preserves the original state geometry, 13,491 accepted LiDAR heights and all state IDs so existing links and fitted roofs remain valid. Municipal height is `TopHeight − BaseElev`, interpreted as feet; raw base/top, town object/building IDs, structure class, source-data value and edit date are retained.

11,435 state structures have a town match with at least 75% polygon overlap in both directions. The best reciprocal match is selected; ambiguous partial overlaps do not transfer heights. Of these matches, 986 fill existing unknown heights. Among 10,432 pairs with both estimates, town minus LiDAR has median 0.03 ft, median absolute difference 0.59 ft and p95 absolute difference 3.98 ft. This is source agreement, not independent field accuracy or proof of a particular acquisition date.

3,194 town outlines have less than 15% of their area represented by state polygons and are added with native town geometry and height. Other overlapping town outlines are not drawn again. The combined catalogue therefore differs from simply concatenating the two inventories. Town outlines use their documented 2018 imagery baseline, while edit dates are recorded separately and do not establish roof measurement dates. See `public/data/town-validation.json` for counts and rules.

Limitations: no field/plan validation or local registration correction; classification errors, trees over roofs, additions/demolitions between the outline and lidar dates, and sloping ground can affect results. The 32-record CSV is a stratified numerical sample, not a completed survey review. A very tall roof feature can affect p99. Most building masses remain flat-topped; windows and other facade details are generic illustrations.

## Simple pitched roofs

`scripts/derive_roofs.py` reuses the same cached, sampled 2021 class-6 returns. It considers single-part outlines of 45–600 square meters with no holes and rectangularity at least 0.86. Coordinates are transformed into the local EPSG:2249 foot grid. A robust two-plane gable is fitted along both axes of the minimum rotated rectangle and candidate ridge positions. A fifth of returns are held out.

Accepted models require at least 80 returns, 25 on each side, slopes of 0.2–1.5, median absolute residual at most 0.6 ft, p90 residual at most 1.5 ft, held-out p90 at most 1.7 ft, and a substantial improvement over a flat model. Additional rise and eave-height bounds reject implausible results. Of 8,326 candidates, 1,004 pass; other structures retain their existing mass. The original p99 building height is retained as ridge height. Roof faces are split at the fitted ridge and clipped to the original footprint; walls meet their roof edges.

These profiles do not reconstruct dormers, hips or complex roof sections. Held-out residuals measure fit to the same acquisition, not independent accuracy. Quantized parameters and per-structure support ship in `roofs.json` and the atlas; method thresholds and rejection counts ship in `roof-validation.json`. They remain attached to original MassGIS geometry; municipal height additions do not acquire an invented roof profile.

## Terrain and georeferencing

The terrain export is restricted to the 2021 project. A 1025-pixel raster is sampled to a 257-square display grid and converted separately from meters to US survey feet. Pixel-center bounds are preserved. The request explicitly sets `adjustAspectRatio=false`; the service otherwise expands a rectangular bounding box when asked for a square image, which would misregister the hills. A coarse 257-pixel request also fell outside the pinned project's usable mosaic scale and returned empty pixels; the builder rejects missing data.

The corrected terrain agrees with the 24 independent-endpoint federal samples to a median absolute 0.39 ft (largest 3.71 ft). Across all structures with ground measurements, the lidar-ring ground versus the smoothed DEM has median absolute difference 0.43 ft and 95th percentile 2.50 ft. These check units and registration, not roof accuracy. See [validation.json](validation.json). Building bases follow the smoothed display terrain; the measured height is retained.

## Canopy and landscape

18,555 source canopy peaks come from class-5 high-vegetation returns on a 10 ft grid, taking local maxima in a five-cell neighborhood and excluding mapped buildings plus a 4 ft buffer. The renderer filters implausible height differences against the terrain. These are canopy samples, not individual verified trees; crowns/trunks are illustrative and species are unknown for anonymous peaks.

The separate municipal public shade-tree layer contains 11,406 records. We include 10,927 with `SpaceStatus=Planted` and no `RemovedDate`, excluding 457 other statuses and 22 conflicting Planted/removal-date records. Runtime attributes are explicitly limited to public tree identity, location, taxon, dimensions, site class/material and dates; owner, staff, adoption, contact and free-text notes are omitted. 10,912 have accepted recorded heights (1–180 ft); valid trunk diameter is retained in inches. Missing heights remain null and the renderer labels its 24 ft display size as illustrative in the record card. Tree crowns are generic; inventory status does not establish current survival.

4,768 anonymous peaks within 28 ft of inventory positions are suppressed, leaving 13,787 background samples alongside the 10,927 inventory trees. This reduces duplicate crowns without claiming an exact inventory-to-crown match. Source canopy files remain unchanged. Inventory trees have a separate layer toggle, instance-to-record picking, source cards and share links.

OSM ways supply streets and paths. Multipolygon relations are assembled with outer and inner members so Spy Pond and other complex water/park features are present. Geometry is context-clipped around the town. With the Town layer enabled, 683 confidently matched road sections use recorded Arlington pavement widths and direction-aware left/right sidewalk widths; the OSM graph stays fixed. Else explicit OSM width tags are used when parseable, with illustrative class defaults. See [street-data methods](https://github.com/vyahhi/open-arlington/blob/main/docs/arlington/street-data-pass.md). OSM lane count, one-way and sidewalk tags constrain the display. Two-way lane paint is illustrated only on classified streets with an explicit lane count. Exact edges and paint are not surveyed. Coverage can be incomplete. The OSM object remains separately identified and ODbL licensed.

Walk derives sidewalk extents from matched Town widths, separately mapped OSM sidewalks, or an illustrative fallback. These are not surveyed polygons; native building footprints and road surfaces are excluded. Recorded zero-width sides suppress generated sidewalks. Town inventory locations replace regularly spaced generated lamps, with pole models and heights still illustrative. Address-street inference changes 1,507 selected building fronts and preserves photo-supported fronts, native footprints, source heights and main roofs. Material colors, siding/brick patterns, windows, doors, roof trim, awnings, parked vehicles and canopy lobes are also illustrative. Missing facade details remain illustrative; public business names/categories have their own pinned source records and structure matches. Street surfaces are draped on the display terrain; curb bands follow slope. Sky/clouds, glass and ground finishes are procedural and make no external requests. Nearby details are batched and rebuilt after movement; canopy tiles use distance-based detail and frustum culling. Sun shadows update after movement rather than redrawing at idle.

## Verification scope

Window and door details now follow supported whole-building house styles on 8,155 plans, with traditional styles retained on newer Colonial/Cape homes. Eighteen mapped OSM entrances are drawn at projected native-wall positions on 13 buildings. Porch dimensions respect available aggregate assessor OFP totals and estimated sidewalk/step clearance. These are inferred elevations, not assessor-sketch reconstructions; no town-wide mapped window dataset or accessible bulk sketch geometry was found. Existing photo overrides, source years, native body geometry and main roofs are preserved. See [facade-opening methods](https://github.com/vyahhi/open-arlington/blob/main/docs/arlington/facade-openings.md).

The offline checks validate complete identities, address and overlap references, measurement support, missing-height behavior, privacy field allowlists, plausible terrain and independent endpoint registration. Browser checks cover source cards, searches, shared view restoration, layers and walking in desktop and phone-size Chromium. Actual phone hardware, independent roof accuracy, current zoning, live transit and detailed facade correctness have not been verified.

No live municipal service is required at runtime. This remains a dated research visualization, not a survey or regulatory determination.
