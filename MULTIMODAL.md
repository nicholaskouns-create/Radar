# Grid × Radar multimodal observatory

## Interfaces

- [Radar live instrument](https://nicholaskouns-create.github.io/Radar/doppler/)
- [Grid live instrument](https://nicholaskouns-create.github.io/Identity/grid/radar/)
- [Grid integrated map](https://nicholaskouns-create.github.io/Identity/grid/)
- [Synthetic complex-I/Q atlas](https://nicholaskouns-create.github.io/Radar/optical-radar-atlas/)
- [E47 spectral radar bridge](https://nicholaskouns-create.github.io/E47-Kartekeya/interfaces/e47-radar-bridge/)

## Source boundary

**Five independent overlays share the map but not their measurement physics.**

| Layer | Publisher | Evidence class | Field |
|---|---|---|---|
| MRMS | NOAA/NWS | LIVE request | observed precipitation radar reflectivity; dBZ colors |
| Quakes | USGS | LIVE request | earthquake coordinates and magnitude, last 24 hours |
| Fires | NIFC WFIGS | LIVE request | published wildfire incident points |
| Severe alerts | NWS API | LIVE request | mapped warning polygons |
| Aurora | NOAA SWPC OVATION | LIVE request / FORECAST | model forecast sampled to map points |
| Generating plants | WRI + EIA historical inventory | PUBLISHED | historical nameplate capacity, coordinates |

The Doppler page title is an inherited application label. MRMS reflectivity **does not provide radial Doppler velocity** in this integration. None of these public geographic feeds supplies raw complex ADC/IQ. The phase, gradient, curvature, coherence, CFAR and E47 analyses are independently represented in the **synthetic educational atlas** and Radar Python research modules.

## Multimodal models

### Facility-event proximity

Geodesic great-circle distance on the sphere (Earth radius 6371 km):

d = 2R asin(sqrt(sin²(Δφ/2) + cos φ₁ cos φ₂ sin²(Δλ/2))).

The instrument computes **plant-event pairs within a user-set radius** for mapped USGS earthquakes and NIFC fires. Each unique plant is counted once for the deduplicated plant total, while pair counts may count multiple nearby events. MW means **historical nameplate capacity**, not current dispatch or at-risk generation.

### NWS warning intersections

For Polygon/MultiPolygon geometry, browser-side point-in-polygon ray crossing, excluding interior holes, counts generating-plant coordinates inside mapped NWS warning polygons. A single plant may intersect more than one warning. The result is geographical exposure screening and carries no outage, damage or causal inference.

### Persistence and exports

Preset name, independent layer switches, proximity radius and map center/zoom are persisted in localStorage on that particular browser/origin. No server-side configuration storage, credentials, or user data write is made. Exported JSON contains source labels, counts, selected settings and retrieval annotations, not the full underlying datasets.

## Provenance and conceptual references

The source registry, normalizers and fetchers come from `Identity/grid/live/sources.js`; the base MRMS overlay comes from `Identity/grid/live/radar.js`. The multimodal implementation is `Identity/grid/live/multimodal.js`; Radar links to the same module without cloning the publisher integration.

The source-focused research survey also consulted the Google Drive documents **KKP-RADAR Technology Concept Proposal Package**, **TECHNICAL MANUAL: PQSPI-ETNS INTEGRATED ONTOLOGICAL RADAR**, and **ARCHIVAL COMPILATION: PQSPI-ETNS INTEGRATED ONTOLOGICAL RADAR**. The concept proposal's feature families are energy/coherence, spatial gradient, curvature, phase and anomaly scoring. They are not claimed as measured outputs of this geographic instrument. The archived papers include claims and illustrative data that require separate empirical evaluation; no operational detection effectiveness is inferred.

For measured ADC: `Radar/src/e47_radar/calibrated_fmcw.py` implements physically calibrated range–Doppler processing and CA-CFAR, and `Radar/src/e47_radar/spectral.py` implements the E47 operator. These paths are **linked**, not executed against the NOAA pixel imagery.

## Tests and limitations

- Deterministic JS geometry, polygon containment, source parser and tile URL tests: `Identity/tools/grid/test_multimodal_radar.mjs`.
- CI source checks: `Identity/.github/workflows/grid-multimodal-radar.yml`.
- Each public feed is fetched only when its option is enabled; disabled and unreachable feeds report their status without synthetic substitution.
- Browser-level live rendering, publisher freshness and GitHub Pages deployment must be checked separately from source commits.
- The repository survey examined twelve accessible GitHub repositories and their tree/file references. This was **not** an end-to-end execution of all twelve repositories.

## Satellite × multi-sensor extension (2026-12-03 UTC)

The two standalone observatories and the integrated Grid map mount the same [sensor module](https://github.com/nicholaskouns-create/Identity/blob/main/grid/live/sensors.js). Imagery uses NASA GIBS WMS capabilities (GOES, VIIRS, MODIS, IMERG, aerosol and HLS browse, where advertised) plus USGS imagery/3DEP and FEMA flood hazard raster requests. Raster imagery is inserted above the basemap and below MRMS. Provider-advertised default time, browser retrieval time and actual pixel acquisition are distinct; a successful tile response does not prove coverage. Imagery controls are independent of the original saved views. SWPC and CelesTrak telemetry and Open-Meteo model samples are on-demand. HLS CMR discovery is not raw COG decoding. CelesTrak records are orbital elements, not SGP4 pass predictions. Open-Meteo requires attribution and its free service has usage restrictions; individual upstream CORS and coverage remain subject to runtime verification.

[Snapshot workflow](https://github.com/nicholaskouns-create/Identity/actions/workflows/grid-sensor-snapshots.yml) runs twice hourly, independently fetching NOAA HMS smoke, USGS nine-site sample gauges, GOES ABI/GLM inventory metadata, FIRMS VIIRS thermal detections, NASA DONKI and EIA hourly balancing-authority region data. [Static public files](https://github.com/nicholaskouns-create/Identity/tree/main/grid/data/sensors) are requested from the raw repository with Pages fallback so scheduled commits do not depend on a Pages rebuild. FIRMS_MAP_KEY, NASA_API_KEY and EIA_API_KEY are repository Actions secrets only; missing credentials and upstream failures produce explicit statuses. The GOES inventory does not decode GLM or ABI measurements. HRRR/Zarr, Sentinel-1 SAR COG rendering, NLDI flowlines and SGP4 propagation are not implemented in this increment. No fabricated observations or operational reliability inference.

First snapshot run [47041733194](https://github.com/nicholaskouns-create/Identity/actions/runs/47041733194): 77 smoke features, 17 gauge measurements, four GOES product inventories; FIRMS/DONKI secrets absent; EIA HTTP error. Source contracts [47041881645](https://github.com/nicholaskouns-create/Identity/actions/runs/47041881645) passed before the HLS/raw snapshot follow-up. Actual individual browser requests and public Pages deployment remain separate checks.

## Local Earth library and expanded telemetry

- [Local archive viewer](https://nicholaskouns-create.github.io/Identity/grid/data/earth/viewer.html) and [repository archive](https://github.com/nicholaskouns-create/Identity/tree/main/grid/data/earth).
- [Earth acquisition script](https://github.com/nicholaskouns-create/Identity/blob/main/tools/grid/earth_library.py) and [successful run](https://github.com/nicholaskouns-create/Identity/actions/runs/47042937048).
- First public metadata traversal: 1,325 documents, 1,190 collection entries, zero failed requests, zero remaining links. This is metadata only, not a mirror of Google's proprietary basemap or the underlying multi-petabyte datasets.
- Actual local imagery: Sentinel-2 512 × 512 four-band uint16 raster, 10 m grid, Grand Canyon landscape; regional NASA VIIRS browse PNG. SHA-256 values and source timestamps in the manifest. Raw digital numbers require source scale and offset before scientific reflectance calculations.
- New [snapshot run](https://github.com/nicholaskouns-create/Identity/actions/runs/47043133105) published 776 NOAA buoy records, 2,542 CONUS METAR records, and seven CO-OPS water-level observations. CO-OPS heights are relative to station-specific MLLW. The shared Grid Radar sensor panel exposes all three.
- Local archive viewer makes only same-origin asset requests, while full Grid Radar retains optional external basemap and live requests. No browser live-feed verification or full worldwide offline imagery coverage is asserted.

## Advanced Earth telemetry — deferred browser instrument

[Shared module](https://github.com/nicholaskouns-create/Identity/blob/main/grid/live/earth-feeds.js) loads only when the final Advanced Earth telemetry disclosure is opened. Each of ten feeds loads only on selection or refresh; closing the disclosure stops periodic refresh and removes its overlays. Live requests use the map center; bounded snapshots provide independent fallback and disclose scope/time. Public STAC scene footprints and optional Planetary Computer browse imagery for SAR/DEM/Landsat; NASA CMR granule metadata and optional GIBS browse for SMAP/GRACE; GEDI/ICESat-2 metadata (not decoded LiDAR values); HRRR native GRIB2 temperature samples; NOAA GLM decoded flash centroids; OISST sampled analyzed temperatures. [All ten snapshots](https://github.com/nicholaskouns-create/Identity/tree/main/grid/data/earth-feeds) published successfully in [run 47044184534](https://github.com/nicholaskouns-create/Identity/actions/runs/47044184534). Static workflow runs twice hourly. Catalog counts do not constitute physical observations; individual browser CORS, browse coverage and public Pages deployment remain to be tested.

## Global ground observation portals

The shared Grid/Radar sensor panel now ends with a collapsed **Global ground cameras · disaster observation portals** disclosure. [ground-cameras.js](https://github.com/nicholaskouns-create/Identity/blob/main/grid/live/ground-cameras.js) is dynamically imported on expansion. Its 23 publisher links are searchable by region and hazard; links open the original publisher, not a rehosted stream. Direct still-image views are loaded only after selection and stop on closure. No image recording, identification, private cameras or access-control bypass. Fintraffic road-weather metadata and 11 current GeoNet volcano views provide the inline image option.

[Acquisition run 47044869860](https://github.com/nicholaskouns-create/Identity/actions/runs/47044869860) parsed 807 Fintraffic stations with 2,269 published presets, and all eleven GeoNet image endpoints returned HTTP 200. Station/preset counts are metadata, not individually tested images. Daily [Fintraffic metadata](https://github.com/nicholaskouns-create/Identity/blob/main/grid/data/cameras/finland.json) is a static fallback; images remain upstream. Publisher observation time is distinct from retrieval time. No automatic evacuation or emergency routing recommendation is made from a camera image. Pages deployment and per-browser image rendering remain unverified.

Scale reference: [WorldEye October 2026 index](https://worldeye.app/live-camera-index), 91,266 catalogue cameras, 115 countries, 273 publisher networks; external directory counts, not imported feeds or redistribution rights.

## Global observation atlas — four-scale expansion

The shared browser sensor panel now ends with a collapsed **Global observation atlas · satellite / atmosphere / surface / ground / relief** disclosure. [observation-atlas.js](https://github.com/nicholaskouns-create/Identity/blob/main/grid/live/observation-atlas.js) is dynamically imported only on expansion. It provides 42 searchable publisher portals across the four observation scales and humanitarian relief, nine independently requested public JSON services with static snapshot fallback, and three on-demand Open-Meteo model sample adapters (CAMS air quality, marine waves, and GloFAS river discharge). These complement rather than replace existing instruments, including the independently deferred camera panel. Publisher portals are links, not claims of inline integration.

NASA GIBS WMS capabilities are discoverable and searchable in the browser, with optional requested date/time and individually selected imagery. [Repository snapshot directory](https://github.com/nicholaskouns-create/Identity/tree/main/grid/data/observations) contains 1,614 advertised Web Mercator imagery layers and 1,202 additional records (EONET 100, GDACS 375, GeoNet quakes 100, GeoNet volcanoes 12, USGS volcanoes 161, USGS streamflow 100, NOAA coastal station metadata 303, SWPC alerts 51, NHC active storms 0). All ten acquisition paths succeeded in [run 47045331424](https://github.com/nicholaskouns-create/Identity/actions/runs/47045331424). The [snapshot script](https://github.com/nicholaskouns-create/Identity/blob/main/tools/grid/observation_survey.py) runs twice hourly, with bounded requests and no credentials. The browser requests data only on selection and removes atlas overlays and aborts pending requests when closed.

This is a surveyed, expandable directory, not an exhaustive enumeration of every public database. Catalog records, event alerts, model output, and observed measurements remain distinct. GIBS advertised layers are not individually tested tiles; satellite source defaults do not establish acquisition time. The three point model adapters and public Pages rendering have not been independently tested in a live browser. Some publisher services have access or usage constraints; no keys, private images, or restricted datasets are copied. No new runtime backend is introduced; pre-existing Grid relay services remain unchanged.

## Satellite raster science · measured fields and E47

The shared sensor panel ends with a collapsed **Satellite raster science · vegetation / burn / water / change / E₄₇** disclosure. [raster-science.js](https://github.com/nicholaskouns-create/Identity/blob/main/grid/live/raster-science.js) is imported only on expansion. It supports a repository-resident measured pair, map-center public Sentinel-2 C1 L2A STAC scene discovery and selected-pair COG window reads via the locally bundled GeoTIFF/proj4 decoder, and import/export of calibrated pair JSON. The live COG path requires publisher CORS and a common UTM grid; the browser path has not been end-to-end network tested. HLS catalogue results are separate; no authenticated HLS assets were retrieved in this execution.

The [Texas pair](https://github.com/nicholaskouns-create/Identity/blob/main/grid/data/raster-analysis/texas-pair.json) uses the prior receipt center (-102.06176785454835, 33.496526082273405). It includes two Sentinel-2 L2A dates (2026-11-05 and 2026-11-30), five calibrated bands red, green, NIR, SWIR16, SWIR22, on a common 100 × 100 grid at 20 m; 10,000 common valid pixels. Quality uses SCL classes 4,5,6 and nodata exclusion. Scale/offset are sourced from individual STAC assets. Contains modified Copernicus Sentinel data. NDVI, NBR, dNBR, MNDWI, candidate new-water threshold, NDMI, delta NDMI, delta NDVI and delta NIR are numerical screening products, not confirmed hazards or crop diagnoses. The pair is not the ten HLS catalogue records from the prior browser receipt.

E47 uses an explicit row × column × band embedding of a fully valid 5 × 5 × 5 measured patch in the spin-2 triple tensor carrier, RMS normalization, Casimir C, K=(C−6I)(C−30I), G=I−K²/99144, and 220 contractions compared with the Lagrange projector. Python builds C using angular momentum matrices and independently diagonalizes it. Browser JS implements the same C by ladder action and P by polynomial. The rank is 47; normalized Python residual 9.47e−13, JS residual 9.55e−13, retained squared-norm fraction 0.1019911009176. This is a mathematical encoding, not evidence of physical spin or sensor accuracy. Ψ nonlinear evolution and α reinitialization are not separate implemented stages in this instrument.

[Acquisition run](https://github.com/nicholaskouns-create/Identity/actions/runs/47047659781) and [Python receipt](https://github.com/nicholaskouns-create/Identity/blob/main/grid/data/raster-analysis/texas-validation.json); [JS CI](https://github.com/nicholaskouns-create/Identity/actions/runs/47047902616) passed 11/11 tests, including seven independent field statistics, measured E47 and trace 47. Numerical receipt export and map overlay are implemented in source; production Pages and interactive browser rendering remain unverified.
