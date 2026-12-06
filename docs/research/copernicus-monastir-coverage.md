# Do Copernicus Marine cells cover the Bay of Monastir farms?

Ticket: [#32](https://github.com/mc2068/tunisia-fishfarm-ai/issues/32) · Researched: 2026-12-06

## Question

Do the Copernicus Marine Mediterranean model cells cover the Bay of Monastir farms, and how far is each farm from the nearest sea cell?

Scope, from the ticket:

- where the Bay of Monastir farms are;
- which 1/24° cells of the physics (`MEDSEA_ANALYSISFORECAST_PHY_006_013`) and biogeochemistry (`MEDSEA_ANALYSISFORECAST_BGC_006_014`) products are sea and which are land-masked over the farm zone;
- the distance from each farm to the nearest sea cell, and the depth levels available there, near the ~5 m cage-probe depth and down to the seabed;
- whether the 1/100° SST L4 product (`SST_MED_SST_L4_NRT_OBSERVATIONS_010_004`) and the 100 m HR ocean-colour product (`OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205`) have valid pixels over the farms, and how often they are cloud-free.

## Summary

- **The farms lie in an arc on the outer edge of the bay, 5–8 km offshore.** The IUCN 2021 case study gives 11 productive farms out of 13 licences, 569 ha of concessions, at 30–45 m depth [[1]](#s1). Its text gives no coordinates. A GFCM zoning map reproduced in it shows 13 grey "licensing aquaculture area" parcels in 11 sites. Digitised from that map, they run from 35.82 N, 10.96 E (west of the Kuriat Islands) to 35.59 N, 11.10 E (east of Bekalta). All positions in this file are approximate (about ±0.3 km). The farms are not inside the shallow bay between Khniss and Teboulba. They sit beyond it, along the 25–40 m depth band.
- **Every farm falls inside a sea cell of both models. No cell over the farm zone is land-masked.** The 11 sites map to 9 distinct 1/24° cells. Each farm is 0.2–2.9 km from the centre of the cell that contains it. The nearest land-masked cell is 4.6–15.9 km away. The model does not represent the Kuriat Islands as land. This was settled without a login, from the static mask files that Copernicus publishes [[4]](#s4)[[5]](#s5).
- **Depth levels are adequate near the surface but shallow at the bottom for some cells.** Both models put level 3 at 5.46 m (layer 4.30–6.67 m), which is the level to compare with a 5 m cage probe. The model seabed under the farm cells is 16.8–40.0 m. Seven to thirteen wet levels are available, and the deepest level centre is at 16.3–37.9 m. Two southern cells (S2, S5) are only 17–18 m deep in the model, shallower than the 30–45 m the farms are said to occupy.
- **The satellite grids are fine enough, and the farms lie within their coverage.** The SST "1/100°" dataset is served on a 1/120° grid (about 0.75 × 0.93 km). Each farm has its own pixel, 5–8 km from the coastline. The HR ocean-colour grid is about 100 × 120 m, and the farms lie well inside its 20 km coastal strip [[8]](#s8). Whether those pixels hold valid values could not be checked without a login. For SST it is very likely, because the product is gap-free and the pixels are far from land. For ocean colour it depends on cloud.
- **Cloud-free frequency, from Sentinel-2 scene classification:** in 2024–2025, the farm pixels were clear water on 64–70% of Sentinel-2 acquisitions. That is about 55–60 clear scenes a year per farm, with a median gap of 5 days and a worst gap of 20–30 days. Summer (June–September) is clear on 71–93% of acquisitions. December to May is clear on only 25–40%. This is an upper bound for valid HR ocean-colour pixels.
- **What needed a login:** `copernicusmarine open_dataset` and `subset` stop at a username prompt, so no model or satellite values were read. `describe`, the STAC metadata, the ARCO coordinate arrays and the static mask, bathymetry and coordinate files all worked anonymously.

## Findings

### 1. Farm locations

**What the IUCN case study states** [[1]](#s1):

- "Number of farms in 2020: 11 productive farms out of 13 granted licences." Concessions range from 24 to 80 ha, and total 569 ha (p. 4).
- "All farms operate at a depth ranging between 30 to 45 meters." Each farm has 10–50 cages of 22–40 m diameter, about 300 cages in total (p. 8).
- Two farms were relocated during the GFCM work on an allocated zone for aquaculture (AZA) in 2016–2018, after monitoring showed high suspended matter and phosphorus (p. 10). Fishing is forbidden inside the aquaculture area and 500 m around it (p. 10).
- The text gives no coordinates. It also does not describe the farm zone as "between Khniss/Teboulba and the Kuriat Islands". Khniss and Teboulba appear only as place names on the maps.

**What the maps show.** Two maps in the case study carry a UTM grid:

- **p. 9, "Spatial analysis and parameters used to delineate AZA in the Bay of Monastir © GFCM."** Grid ticks are every 10 km, from 650000 to 690000 E and from 3940000 to 3970000 N. The legend shows bathymetry bands (0–20, 20–25, 25–30, 30–50, >50 m), "Licensing aquaculture area" (grey) and "Beaconing aquaculture area" (dashed). It also shows the 2018 relocated sites, so it dates from 2018 or later.
- **p. 10, "Relocation of two farms in the Bay of Monastir."** It shows two "Old concession area (2008)" polygons near the coast east of Monastir, and two "New concession area (2018)" polygons offshore to the north-east.

**Method (inferred coordinates).** The p. 9 map image was extracted from the PDF at native resolution (about 21 px per km). The axis ticks were located, and the grid was read as WGS 84 / UTM zone 32N (EPSG:32632). The map names no projection; zone 32N is inferred because the tick values match it. Three checks support this reading:

- the projected positions of Grande Kuriat, Monastir and Teboulba fall on or next to their map symbols and labels;
- the p. 10 map, georeferenced the same way, puts the two 2018 relocated polygons within about 100 m of the same polygons on p. 9.

The centroid of each grey polygon in the sea was then converted to latitude and longitude. The positions are **approximate**. Reading error is about ±50 m, and georeferencing error is a few hundred metres. They mark licensed concession parcels, not individual cage positions. Which 2 of the 13 licences were not productive in 2020 cannot be told from the map.

| Site | Location (from map) | Lat N (approx.) | Lon E (approx.) | Distance to coastline¹ | Depth at centroid² |
|---|---|---|---|---|---|
| N1 | West of Kuriat, relocated 2018 | 35.823 | 10.958 | 6.5 km | 37 m |
| N2 | West of Kuriat, relocated 2018 | 35.813 | 10.956 | 6.2 km | 36 m |
| N3 | West of Kuriat, beaconed | 35.796 | 10.937 | 6.5 km | 35 m |
| N4 | North-east of Monastir | 35.763 | 10.922 | 7.1 km | 22 m |
| E1 | East of Kuriat | 35.775 | 11.117 | 6.9 km | 38 m |
| E2 | East of Kuriat, 2 parcels | 35.745 | 11.089 | 6.9 km | 34 m |
| S1 | South-east of Kuriat | 35.707 | 11.077 | 8.3 km | 29 m |
| S2 | Off Teboulba | 35.687 | 11.046 | 5.1 km | 19 m |
| S3 | Off Teboulba | 35.668 | 11.104 | 6.6 km | 29 m |
| S4 | East of Bekalta | 35.611 | 11.138 | 8.1 km | 39 m |
| S5 | East of Bekalta, 2 parcels | 35.590 | 11.103 | 5.5 km | 27 m |
| *O1* | *Old 2008 site, relocated* | *35.758* | *10.872* | *2.8 km* | *22 m* |
| *O2* | *Old 2008 site, relocated* | *35.752* | *10.893* | *4.8 km* | *19 m* |

¹ Shortest distance to the OpenStreetMap coastline, mainland or island [[12]](#s12).
² EMODnet Bathymetry REST `depth_sample` at the centroid. In this area the service reports `GEBCO2024` as the reference grid, so these are GEBCO depths, not survey soundings [[11]](#s11).

- **Farm zone (approximate):** 35.58–35.83 N, 10.92–11.14 E. The farms form an arc around the shallow inner bay (mostly under 20 m deep, with Posidonia meadows). The arc runs from west of the Kuriat Islands, round their eastern side, and south to offshore of Bekalta.
- **Depth check:** eight of the eleven centroids have GEBCO depths of 27–39 m, consistent with the stated 30–45 m. N4 (22 m) and S2 (19 m) are shallower. The cause may be centroid error, or GEBCO smoothing on a coast with few soundings. On the GFCM map they sit at the edge of the 20–30 m bands.
- **Other primary sources:** no published coordinate list for the farms was found. Damak et al. (2020) sampled sediments around three Monastir Bay cages [[16]](#s16). The article is paywalled and was not read, so whether it gives station coordinates is unknown.

### 2. Model cells: physics `006_013` and biogeochemistry `006_014`

**Source files.** `copernicusmarine describe` (toolbox 2.5.2, no login) lists a static dataset for each product: `cmems_mod_med_phy_anfc_4.2km_static` and `cmems_mod_med_bgc_anfc_4.2km_static`, version `202611`, with parts `bathy`, `coords` and (physics only) `mdt` [[2]](#s2)[[3]](#s3). The NetCDF files at the "original-files" URLs it returns downloaded over plain HTTPS without a login [[4]](#s4)[[5]](#s5):

- `MED-MFC_006_013_mask_bathy.nc` and `MED_MFC_006_014_mask_bathy.nc`: `mask` (depth × lat × lon), `deptho` (model sea-floor depth) and `deptho_lev` (number of wet levels);
- `MED-MFC_006_013_coordinates.nc` and `MED_MFC_006_014_coordinates.nc`: cell sizes `e1t` and `e2t`, and layer thickness `e3t`.

**Grid.** Both grids step 1/24° (0.04167°) in latitude and longitude, and their cell centres coincide over the bay. At the farms a cell measures about 3.76 km east–west by 4.63 km north–south (`e1t`, `e2t`). The physics grid has 141 levels and the biogeochemistry grid 125. The ARCO data stores use the same grids: the latitude, longitude and depth arrays of `cmems_mod_med_phy-temp_anfc_4.2km-3D_PT1H-m_202611` and `cmems_mod_med_bgc-bio_anfc_4.2km_P1D-m_202611` match the static files exactly [[6]](#s6). In the ARCO physics store the vertical coordinate is named `elevation` and is negative downward.

**Sea and land mask over the bay** (physics; model depth `deptho` in metres, `---` = land-masked; rows north to south):

| Lat \ Lon | 10.833 | 10.875 | 10.917 | 10.958 | 11.000 | 11.042 | 11.083 | 11.125 | 11.167 | 11.208 |
|---|---|---|---|---|---|---|---|---|---|---|
| 35.854 | 46.7 | 50.8 | 48.6 | 43.7 | 38.3 | 31.3 | 31.7 | 37.2 | 42.3 | 42.1 |
| 35.812 | 33.3 | 41.7 | **40.0** | **34.3** | 20.9 | 13.4 | 14.5 | 22.8 | 26.4 | 31.4 |
| 35.771 | --- | 26.2 | **29.0** | 20.2 | 10.0 | 13.6 | 24.4 | **38.8** | 47.1 | 52.4 |
| 35.729 | --- | 11.3 | 13.1 | 8.9 | 8.2 | 19.2 | **33.7** | 45.5 | 52.2 | 58.6 |
| 35.688 | --- | --- | 6.7 | 6.7 | 7.0 | **16.8** | **29.9** | 42.4 | 48.9 | 57.3 |
| 35.646 | --- | --- | --- | --- | --- | --- | 18.3 | 34.7 | 45.0 | 55.6 |
| 35.604 | --- | --- | --- | --- | --- | --- | **17.8** | **34.9** | 47.2 | 58.9 |
| 35.562 | --- | --- | --- | --- | --- | --- | 26.5 | 39.2 | 49.0 | 57.3 |

Bold cells contain at least one farm. The biogeochemistry mask is identical over this window, and its `deptho` differs by at most about 3 m.

- **No land-masked cell lies over the farm zone.** Land-masked cells are only the mainland west of about 10.85 E and the Teboulba–Bekalta coast (35.65 N and south, west of 11.06 E).
- **The Kuriat Islands are not land in the model.** Their cells are sea, 10–21 m deep.
- The inner bay is represented by cells 6.7–13 m deep. These are the cells a naive "nearest point to the town" query would pick, and they do not represent the farm water.

**Per farm** (the cell containing the farm is its nearest sea cell in every case; both products give the same cells):

| Site | Containing cell (lat, lon) | Distance to cell centre | Model depth phy / bgc | Wet levels phy (deepest level centre) | Nearest land-masked cell |
|---|---|---|---|---|---|
| N1 | 35.8125, 10.9583 | 1.1 km | 34.3 / 35.8 m | 12 (33.8 m) | 12.6 km |
| N2 | 35.8125, 10.9583 | 0.2 km | 34.3 / 35.8 m | 12 (33.8 m) | 12.0 km |
| N3 | 35.8125, 10.9167 | 2.6 km | 40.0 / 39.9 m | 13 (37.9 m) | 9.7 km |
| N4 | 35.7708, 10.9167 | 1.0 km | 29.0 / 31.8 m | 11 (29.9 m) | 8.1 km |
| E1 | 35.7708, 11.1250 | 0.9 km | 38.8 / 39.9 m | 13 (37.9 m) | 15.9 km |
| E2 | 35.7292, 11.0833 | 1.8 km | 33.7 / 35.8 m | 12 (33.8 m) | 11.8 km |
| S1 | 35.6875, 11.0833 | 2.2 km | 29.9 / 31.8 m | 11 (29.9 m) | 7.5 km |
| S2 | 35.6875, 11.0417 | 0.4 km | 16.8 / 17.8 m | 7 (16.3 m) | 4.6 km |
| S3 | 35.6875, 11.0833 | 2.9 km | 29.9 / 31.8 m | 11 (29.9 m) | 6.1 km |
| S4 | 35.6042, 11.1250 | 1.4 km | 34.9 / 35.8 m | 12 (33.8 m) | 8.8 km |
| S5 | 35.6042, 11.0833 | 2.4 km | 17.8 / 17.8 m | 7 (16.3 m) | 5.8 km |

Distances are great-circle distances to cell centres. The biogeochemistry wet-level counts match physics, except where its `deptho` is a little deeper. `deptho_lev` matches the count of wet levels in the 3D `mask`.

**Depth levels near the surface** (identical in both products; layer bounds from `e3t` at the N1/N2 cell):

| Level | Centre | Layer |
|---|---|---|
| 1 | 1.02 m | 0–2.07 m |
| 2 | 3.17 m | 2.07–4.30 m |
| **3** | **5.46 m** | **4.30–6.67 m** |
| 4 | 7.92 m | 6.67–9.21 m |
| 5 | 10.54 m | 9.21–11.91 m |
| … | … | … |
| 11 | 29.89 m | 28.02–31.80 m |
| 12 | 33.77 m | 31.80–34.32 m (partial bottom cell) |
| 13 | 37.85 m | wet only where `deptho` > ~35 m |

- **For a probe at about 5 m, use level 3 (5.46 m).** Its layer spans 4.30–6.67 m.
- **For the seabed**, the physics product also has a `bottomT` (sea-floor temperature) variable in the same hourly dataset as `thetao` [[6]](#s6). That avoids picking the last wet level by hand.
- **Cross-check (Open-Meteo marine API, 2026-12-06):** with `cell_selection=sea`, Open-Meteo moved the farm points 2.0–11.7 km to cells of its own grid (centres 1/12° apart). All of those cells returned non-null SST [[13]](#s13). This is a different upstream model (see [public-ocean-data.md](public-ocean-data.md)). Copernicus does not move the points, because each farm already sits in a sea cell.

### 3. Satellite pixels

**SST L4: `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004`** [[7]](#s7)

- The product description gives nightly gap-free L4 maps at 1/16° (HR) and 1/100° (UHR), from 2008 onwards [[7]](#s7). The UHR dataset is `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004_c_V2` (version `202311`).
- **The UHR grid is 1/120°, not 1/100°.** In the ARCO store, the latitude and longitude arrays step 0.008333° (1890 × 6525 points), although the global attributes still say 0.01° [[7]](#s7). At the farms one pixel is about 0.75 km east–west by 0.93 km north–south.
- Every farm has its own pixel, centred within about 0.5 km of the farm (for example N2 → 35.8125 N, 10.9542 E; S4 → 35.6125 N, 11.1375 E). Being 5–8 km from the coastline, they are about 5 to 11 pixels offshore.
- The dataset carries a time-varying `mask` variable ("sea/land/lake/ice field composite mask") alongside `analysed_sst` (kelvin) and `analysis_error` [[7]](#s7). Reading its value at the farm pixels needs a login (see section 4). Inferred: the pixels are sea and valid on every day, because the product is gap-free over sea and the pixels are well away from land. This is not verified.
- The L4 field is an analysis interpolated from L2 swaths (SLSTR, VIIRS, AVHRR, SEVIRI) [[7]](#s7). A pixel near the farm is therefore not a direct observation on a given night.

**HR ocean colour: `OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205`** [[8]](#s8)

- Sentinel-2/MSI at 100 m "for a 20km coastal zone", with turbidity (FNU), SPM and chlorophyll-a. NRT delivery takes 24 hours to 3 days [[8]](#s8). The ARCO dataset `cmems_obs_oc_med_bgc_tur-spm-chl_nrt_l3-hr-mosaic_P1D-m` (version `202107`) holds daily mosaics of `CHL`, `SPM` and `TUR` from 2020-01-01 to 2026-12-04 [[8]](#s8).
- Grid: 1/1080° in latitude (about 103 m) by 1/756° in longitude (about 120 m at 35.7 N). Each farm parcel of 0.3–1 km spans several pixels. The farms are 5–8 km from the coast, inside the 20 km strip.
- Whether those pixels hold valid values on a given day depends on cloud, sun glint and the processor's own quality flags. Counting valid values needs a data read, and so a login.

**Cloud-free frequency (measured independently).** The Sentinel-2 L2A scene classification layer (SCL, 20 m) was sampled at each farm centroid (3 × 3 pixels). The source was the Earth Search STAC catalogue of the public Sentinel-2 COG archive on AWS, which needs no key [[14]](#s14). The sample covers MGRS tile 32SPE from 2024-01-01 to 2025-12-31: 172 acquisitions, one of them with no data over the farms. SCL class 6 is water; classes 3, 8, 9 and 10 are cloud shadow, medium- and high-probability cloud, and thin cirrus [[15]](#s15). Only classes 6, 8, 9 and 10 occurred at the farm pixels.

- **Per farm, clear water** (all nine pixels class 6) on 64–70% of acquisitions: 110–119 of 171, or about 55–60 a year. The median gap between clear acquisitions was 5 days, the 90th percentile 10 days, and the maximum 20–30 days.
- **By month** (two years combined), the share of acquisitions clear at all 11 farms at once was:

  | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
  |---|---|---|---|---|---|---|---|---|---|---|---|
  | 36% | 33% | 31% | 40% | 25% | 71% | 93% | 79% | 86% | 41% | 53% | 25% |

- These are **upper bounds** for valid HR ocean-colour pixels. The HR-OC processor also masks sun glint, adjacency effects and other failures, and floating cages can affect the 100 m pixels over a parcel. The scene classification uses the Sentinel-2 L2A cloud mask, not the HR-OC flags.

### 4. What worked without a login

| Step | Result without an account |
|---|---|
| `copernicusmarine describe` (product and dataset listing, service URLs, coordinates) | Works [[2]](#s2)[[3]](#s3) |
| STAC product metadata (`stac.marine.copernicus.eu`) | Works [[7]](#s7)[[8]](#s8) |
| Static `mask_bathy` and `coordinates` NetCDF files (original-files service) | Download over plain HTTPS [[4]](#s4)[[5]](#s5) |
| ARCO Zarr metadata and coordinate arrays (latitude, longitude, depth, time) | Readable [[6]](#s6)[[7]](#s7)[[8]](#s8) |
| `copernicusmarine open_dataset` and `subset` (toolbox 2.5.2) | Stop at "Copernicus Marine username:" with a pointer to the registration page [[10]](#s10) |
| Model values (`thetao`, `o2`, `chl`) at the farm cells | **Needs a login.** Not read |
| SST `mask` and `analysed_sst` at the farm pixels | **Needs a login.** Not read |
| HR-OC `CHL` and `TUR` valid-pixel counts at the farms | **Needs a login.** Not read |

The ARCO object store also answered anonymous HTTP requests for the data stores' `.zmetadata`. However, the Copernicus Marine licence ties access to a personal login ("Login and password are personal to the signatory") [[9]](#s9). So no data values were read from the store. Only metadata, coordinate arrays and the published static files were used.

## Implications for this project

- **Map each farm to its containing cell, with no nearest-sea-cell search.** Every site already sits in a sea cell of both models, 0.2–2.9 km from the cell centre. Nine cells cover all eleven sites. The ocean-forecast specialist can store one (lat, lon) cell per farm in the farm register and record the farm-to-cell distance in its evidence, as [public-ocean-data.md](public-ocean-data.md) recommends.
- **Use model level 3 (5.46 m) for comparison with the 5 m cage probe, and `bottomT` for the sea floor.** Do not assume the model's bottom matches the farm's depth. At S2 and S5 the model sea floor is about 17 m, against 30–45 m reported for the farms, so model bottom values there describe shallower water.
- **Some cells are shared, and they are regional values.** S1 and S3 share a cell, as do N1 and N2. A 3.8 × 4.6 km cell cannot tell neighbouring farms apart. Anomaly rules should treat model values as a regional context and prior, as already planned.
- **SST at about 1 km is a per-farm signal.** The UHR L4 pixels are distinct for each site and gap-free. That makes satellite SST a better per-farm surface temperature than the model, with the caveat that it is a nightly interpolated analysis.
- **HR ocean colour is a summer-strong, winter-weak signal.** About one usable scene every 5 days on average, but gaps of up to a month, concentrated from December to May. The satellite specialist must allow for missing evidence, and should not raise "no data" as an anomaly in winter.
- **A login is needed for the next step.** Account creation is a human step. It unlocks `subset`, the value checks listed under Open questions, and the planned ingestion. The account should be created by the project owner, not by an automated agent.
- **The farm register needs real coordinates.** The positions here come from a digitised map, with about ±0.3 km error. That is enough to choose model cells and SST pixels, but not to choose HR-OC 100 m pixels reliably. Coordinates from the farms or from the licensing authority (DGPA) should replace them before production.

### Open questions (not verified here)

- Whether the SST UHR `mask` flags the farm pixels as sea on every day, and whether `analysed_sst` is non-null there. Needs `copernicusmarine subset` with an account over 35.58–35.83 N, 10.90–11.15 E.
- How many HR-OC daily mosaics have valid `CHL` and `TUR` at each farm, per month. Needs `subset` with an account over the same box for 2024–2025, compared with the Sentinel-2 clear-sky counts above.
- Whether model values are non-null at all levels of the nine farm cells, as the static mask implies. Needs one `subset` with an account.
- Exact farm and cage coordinates, and which 2 of the 13 licensed parcels were not productive in 2020. Sources to try: DGPA (Direction Générale de la Pêche et de l'Aquaculture), the GFCM AZA report for Monastir, and the farms themselves. Damak et al. (2020) may list station coordinates for three cages, but it is paywalled [[16]](#s16).
- Whether the p. 9 GFCM map uses WGS 84 or another datum for UTM 32N. The georeferencing checks agree to within a few hundred metres, but the map does not state its datum.
- Real seabed depths at the farms. EMODnet returns GEBCO 2024 here, not survey data. Farm operators or INSTM may hold soundings.

## Sources

1. <a id="s1"></a>IUCN (2021). Tunisia case study: Offshore Finfish Cage-Farming and the Marine Protected Area of the Kuriat Islands in Monastir Bay. Case study n° 2, Worldwide Catalogue of Case Studies on Aquaculture and Marine Conservation. Gland: IUCN. Facts table p. 4, aquaculture section p. 8, GFCM AZA map p. 9, relocation map p. 10. https://iucn.org/sites/default/files/2022-09/01-aquamarin-tunisia-v04-final_0.pdf
2. <a id="s2"></a>Copernicus Marine — `MEDSEA_ANALYSISFORECAST_PHY_006_013`, dataset listing via `copernicusmarine describe` (toolbox 2.5.2, 2026-12-06) and STAC product metadata. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_PHY_006_013/product.stac.json
3. <a id="s3"></a>Copernicus Marine — `MEDSEA_ANALYSISFORECAST_BGC_006_014`, dataset listing via `copernicusmarine describe` and STAC product metadata. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_BGC_006_014/product.stac.json
4. <a id="s4"></a>Copernicus Marine — physics static files, version 202611: `MED-MFC_006_013_mask_bathy.nc` and `MED-MFC_006_013_coordinates.nc`. https://s3.waw3-1.cloudferro.com/mdl-native-12/native/MEDSEA_ANALYSISFORECAST_PHY_006_013/cmems_mod_med_phy_anfc_4.2km_static_202611/
5. <a id="s5"></a>Copernicus Marine — biogeochemistry static files, version 202611: `MED_MFC_006_014_mask_bathy.nc` and `MED_MFC_006_014_coordinates.nc`. https://s3.waw3-1.cloudferro.com/mdl-native-12/native/MEDSEA_ANALYSISFORECAST_BGC_006_014/cmems_mod_med_bgc_anfc_4.2km_static_202611/
6. <a id="s6"></a>Copernicus Marine ARCO metadata — `cmems_mod_med_phy-temp_anfc_4.2km-3D_PT1H-m_202611` and `cmems_mod_med_bgc-bio_anfc_4.2km_P1D-m_202611` (coordinates and variable list only). https://s3.waw3-1.cloudferro.com/mdl-arco-geo-033/arco/MEDSEA_ANALYSISFORECAST_PHY_006_013/cmems_mod_med_phy-temp_anfc_4.2km-3D_PT1H-m_202611/geoChunked.zarr
7. <a id="s7"></a>Copernicus Marine — `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004`, STAC product description, and ARCO metadata of `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004_c_V2_202311` (coordinates and attributes only). https://stac.marine.copernicus.eu/metadata/SST_MED_SST_L4_NRT_OBSERVATIONS_010_004/product.stac.json
8. <a id="s8"></a>Copernicus Marine — `OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205`, STAC product description, and ARCO metadata of `cmems_obs_oc_med_bgc_tur-spm-chl_nrt_l3-hr-mosaic_P1D-m_202107` (coordinates and attributes only). https://stac.marine.copernicus.eu/metadata/OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205/product.stac.json
9. <a id="s9"></a>Copernicus Marine Service — Service Commitments and Licence. https://marine.copernicus.eu/user-corner/service-commitments-and-licence
10. <a id="s10"></a>Copernicus Marine Toolbox documentation. https://toolbox-docs.marine.copernicus.eu/en/stable/
11. <a id="s11"></a>EMODnet Bathymetry — REST `depth_sample` service (queried 2026-12-06; reference grid reported as GEBCO2024). https://rest.emodnet-bathymetry.eu/
12. <a id="s12"></a>OpenStreetMap contributors — `natural=coastline` ways for 35.45–35.98 N, 10.70–11.30 E, via the Overpass API (ODbL). https://overpass-api.de/
13. <a id="s13"></a>Open-Meteo — Marine Weather API documentation, and live response with `cell_selection=sea` (2026-12-06). https://open-meteo.com/en/docs/marine-weather-api
14. <a id="s14"></a>Element 84 Earth Search STAC (`sentinel-2-l2a` collection), over the Registry of Open Data on AWS "Sentinel-2 Cloud-Optimized GeoTIFFs". https://earth-search.aws.element84.com/v1 and https://registry.opendata.aws/sentinel-2-l2a-cogs/
15. <a id="s15"></a>SentiWiki — Sentinel-2 processing, Level-2A scene classification values (Table 3). https://sentiwiki.copernicus.eu/web/s2-processing
16. <a id="s16"></a>Damak, M., Fourati, R., Elleuch, B., Kallel, M. (2020). Environmental quality assessment of the fish farms' impact in the Monastir Bay (eastern of Tunisia, Central Mediterranean): a benthic foraminiferal perspective. *Environmental Science and Pollution Research* 27, 9059–9074. https://doi.org/10.1007/s11356-019-07523-7
