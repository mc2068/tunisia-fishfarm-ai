# Which public data can watch a Tunisian bay?

Ticket: [#3](https://github.com/mc2068/tunisia-fishfarm-ai/issues/3) · Researched: 2026-12-05

## Question

Which public data sources can watch the water around a Tunisian sea-cage farm, and how good and how accessible are they?

Scope, from the ticket: for Copernicus Marine Service (Mediterranean physics and biogeochemistry analysis and forecast), Sentinel-2 and Sentinel-3, Open-Meteo marine and weather APIs, EMODnet, NOAA SST and marine-heatwave products, and Tunisian national sources (INM, INSTM), establish:

- variables and units, spatial and temporal resolution, update latency, forecast horizon;
- coverage of the Bay of Monastir, Hergla and Bizerte coastlines (near-shore gaps);
- access method, authentication, rate limits;
- licence and attribution terms for a public portfolio and a commercial product.

## Summary

- **Copernicus Marine Service is the backbone.** Its Mediterranean physics and biogeochemistry forecasts are the only public sources found that forecast water temperature, currents, dissolved oxygen and chlorophyll-a together. They run on a 1/24° (about 4 km) grid, are updated daily and forecast about ten days ahead. Its satellite products add observed SST at 1/100°, chlorophyll at 300 m, and chlorophyll and turbidity at 100 m within 20 km of the coast. Access is free with a login. The licence allows derivative products for any purpose, as long as the credit names the source and gives the product DOIs.
- **Near-shore detail is the main gap.** Model grids of 4 to 8 km cannot resolve a shallow bay. The Open-Meteo marine API moved test points off Monastir, Hergla and Bizerte to sea cells 8.5 to 14.3 km away. Only the Sentinel-2-based high-resolution ocean-colour product (100 m) sees the farm scale. It sees only the surface, only on cloud-free overpasses, and only for chlorophyll, turbidity and suspended matter.
- **Dissolved oxygen has no observation source at the farm.** The only public oxygen values are model output (Copernicus biogeochemistry, daily, about 4 km). Satellites do not measure oxygen. The one Tunisian oxygen archive found, INSTM's CTD profiles, has access restricted or by negotiation. Cage sensors stay essential for oxygen.
- **Licensing splits by use.** Copernicus Marine, Sentinel, EMODnet and NOAA data allow commercial reuse with attribution, or have no copyright restrictions. Open-Meteo's free API is non-commercial only, so a commercial product needs a paid Open-Meteo plan or a direct upstream source. Tunisian national sources (INM, INSTM) publish no machine-readable open data that this research could find.

## Findings

### 1. Copernicus Marine Service — Mediterranean analysis and forecast models

**Physics: `MEDSEA_ANALYSISFORECAST_PHY_006_013`** (DOI [10.48670/mds-00359](https://doi.org/10.48670/mds-00359))

- It is a coupled hydrodynamic and wave model of the whole Mediterranean, tides included. It runs NEMO v5.0.1 on a 1/24° grid (about 4 km, listed as 0.042°) with 141 vertical levels, and assimilates temperature and salinity profiles and satellite sea-level anomaly with OceanVar 2.0 [[1]](#s1)[[2]](#s2).
- Variables include sea water potential temperature, salinity, eastward, northward and upward velocity, sea surface height, mixed-layer thickness, and bottom temperature [[1]](#s1)[[2]](#s2). Surface temperature is `thetao` in °C [[3]](#s3), and currents are `uo` and `vo` in m s⁻¹ [[4]](#s4). Both come hourly as 2D (surface) datasets.
- Datasets are offered as 15-minute instantaneous fields (currents and sea surface height), hourly means (2D and 3D), daily means and monthly means [[2]](#s2). The currently listed version suffix is `_202611`. The temperature dataset ID uses `temp` in `_202611` (for example `cmems_mod_med_phy-temp_anfc_4.2km-2D_PT1H-m_202611`) and `tem` in the earlier `_202511` version, so check IDs against the catalogue before scripting [[2]](#s2).
- Updates run daily at 16:00 [[1]](#s1)[[2]](#s2). The product pages read do not state the forecast length. On 2026-12-05 the hourly datasets ran to 2026-12-14T23:00Z [[3]](#s3)[[4]](#s4), which fits a forecast of about ten days.

**Biogeochemistry: `MEDSEA_ANALYSISFORECAST_BGC_006_014`** (DOI [10.48670/mds-00358](https://doi.org/10.48670/mds-00358))

- It runs the MedBFM4.4 model (OGS, Italy) on the same 1/24° grid, driven by the physics product above. A 3DVAR-BIO scheme assimilates satellite surface chlorophyll and BGC-Argo profiles of chlorophyll, nitrate and oxygen [[5]](#s5)[[6]](#s6).
- It produces one day of hindcast and ten days of forecast every day, plus a seven-day analysis every week on Tuesday [[5]](#s5)[[6]](#s6).
- Dissolved oxygen is `o2` (mole concentration, mmol m⁻³), daily, in the `cmems_mod_med_bgc-bio_anfc_4.2km_P1D-m_202611` dataset [[7]](#s7). For farm use, 1 mmol m⁻³ of O₂ is 0.032 mg L⁻¹ (molar mass 32 g mol⁻¹).
- Chlorophyll-a is `chl` (mg m⁻³), daily, in `cmems_mod_med_bgc-pft_anfc_4.2km_P1D-m_202611`, together with chlorophyll split by phytoplankton group (diatoms, dinoflagellates, nano- and pico-phytoplankton) [[8]](#s8).
- Other daily datasets cover nutrients, carbonate system, CO₂, optics and primary production. Daily, rather than hourly, is the finest time step for these variables [[5]](#s5)[[7]](#s7).

### 2. Copernicus Marine Service — Mediterranean satellite observations

**Sea surface temperature: `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004`** (DOI [10.48670/moi-00172](https://doi.org/10.48670/moi-00172))

- These are daily, gap-free Level-4 maps of nighttime (00:00 UTC) foundation SST from CNR-ISMAR, at 1/16° and at 1/100° (about 1 km). They merge SLSTR (Sentinel-3A/B), VIIRS, AVHRR and SEVIRI data [[9]](#s9).
- Companion datasets give daily SST anomalies against a 1991–2020 baseline: `SST_MED_SSTA_L4_NRT_OBSERVATIONS_010_004_d_202607` at 1/100° [[9]](#s9).

**Ocean colour, 300 m and 1 km: `OCEANCOLOUR_MED_BGC_L3_NRT_009_141`** (DOI [10.48670/moi-00297](https://doi.org/10.48670/moi-00297))

- These are daily L3 near-real-time products. Variables include chlorophyll-a and phytoplankton functional types, reflectance, transparency (KD490), inherent optical properties and organic carbon [[10]](#s10).
- Resolution is 300 m for the Sentinel-3 OLCI products (for example `cmems_obs-oc_med_bgc-plankton_nrt_l3-olci-300m_P1D_202611`) and 1 km for the multi-sensor products (VIIRS plus OLCI) [[10]](#s10).

**High-resolution coastal ocean colour, 100 m: `OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205`** (DOI [10.48670/moi-00109](https://doi.org/10.48670/moi-00109))

- Derived from Sentinel-2 MSI, processed at 60 m and delivered on a 100 m grid. It covers a 20 km coastal strip [[11]](#s11).
- Variables are chlorophyll-a (µg L⁻¹), turbidity (FNU), suspended particulate matter (mg L⁻¹), particulate backscatter (m⁻¹) and remote-sensing reflectance (sr⁻¹) [[11]](#s11).
- The near-real-time data are generally available within 24 hours, and at most 3 days after the end of the day [[11]](#s11). Dataset: `cmems_obs_oc_med_bgc_tur-spm-chl_nrt_l3-hr-mosaic_P1D-m` [[11]](#s11).

**Access, authentication and licence (all Copernicus Marine products)**

- Access is through the `copernicusmarine` toolbox, which has a CLI and a Python API (`describe`, `subset`, `get`, `open_dataset`, `read_dataframe`, `login`). It subsets to ARCO Zarr or NetCDF, needs a free Copernicus Marine account, and has "no quotas on volume or bandwidth" [[12]](#s12). Product metadata are also published as STAC JSON on `stac.marine.copernicus.eu` [[2]](#s2).
- The licence is granted free of charge. It allows users to create and distribute value-added products and derivative works, and to redistribute products in their original form. Credit is required, for example "Generated using E.U. Copernicus Marine Service Information" followed by the DOIs of the products used, shown visibly where the products are presented. Licensees must keep records of their use. The service is funded to the end of the programme, planned for 30 June 2028 [[13]](#s13). The licence does not use the word "commercial", but it covers derivative works for any purpose [[13]](#s13).

### 3. Sentinel-2 and Sentinel-3 (direct access via the Copernicus Data Space Ecosystem)

- **Sentinel-2 MSI:** 10, 20 and 60 m bands across a 290 km swath. Revisit is 5 days with two satellites, 10 days with one. The mission systematically acquires "all coastal waters up to 20 km from the shore" and the whole Mediterranean Sea [[14]](#s14).
- **Sentinel-3 OLCI:** about 300 m full resolution, 21 bands, 1,270 km swath. With two satellites it revisits the ocean in under 1.4 days above 30° latitude (sun-glint-free, daytime only) [[15]](#s15). The page read does not state near-real-time timeliness for OLCI.
- **Access:** STAC API at `https://stac.dataspace.copernicus.eu/v1/`, with collections that include `sentinel-2-l2a` and Sentinel-3 OLCI water products in near-real-time (NRT) and non-time-critical (NTC) versions [[16]](#s16). Free-account quotas are 4 concurrent connections at 20 MB/s each, and 12 TB a month of immediately available data, after which speed drops to 1 MB/s. Sentinel Hub allows 10,000 requests and 10,000 processing units a month, at most 300 a minute. S3 access allows 2,000 requests a minute [[17]](#s17).
- **Licence:** access is "free, full and open". It covers reproduction, distribution, communication to the public, and adaptation or combination with other data. Distributors must show "Copernicus Sentinel data [Year]" or, for adapted data, "Contains modified Copernicus Sentinel data [Year]" [[18]](#s18). The legal notice sets no non-commercial restriction [[18]](#s18).
- For farm-scale water quality, the Copernicus Marine 100 m product above is already a processed Sentinel-2 water product. Raw Level-2A scenes are a fallback when a custom retrieval is needed.

### 4. Open-Meteo marine and weather APIs

- **Marine API** (`https://marine-api.open-meteo.com/v1/marine`): hourly wave height, direction and period, sea level, `sea_surface_temperature` (°C), and `ocean_current_velocity` and direction. Currents default to km/h, and m/s is available [[19]](#s19).
  - Sources: currents and tides from Météo-France SMOC (0.08°, about 8 km, hourly, 10 days, updated every 24 h). SST from Météo-France (0.08°, 6-hourly, 10 days). Waves from MFWAM, ECMWF WAM, GFS Wave and DWD models [[19]](#s19).
  - The docs state that for currents and tides, "Accuracy at coastal areas is limited". They also say the data is not suitable for coastal navigation [[19]](#s19).
  - The `forecast_days` parameter accepts up to 8 days [[19]](#s19). A `cell_selection` parameter can prefer sea grid cells [[19]](#s19).
- **Weather API** (`https://api.open-meteo.com/v1/forecast`): hourly `temperature_2m`, `wind_speed_10m`, `shortwave_radiation`, `precipitation` and `cloud_cover`, up to 16 days ahead. Tunisia falls under "global models only", for example ECMWF IFS at 9–25 km and up to 15 days, or NCEP GFS [[20]](#s20).
- **Near-shore test (2026-12-05).** Three query points were sent to the marine API, about 2–4 km off each town. They are approximate and are not farm coordinates. The API answered for the nearest model sea cell, which was:

  | Query point | Returned grid cell | Distance |
  |---|---|---|
  | Monastir (35.75 N, 10.88 E) | 35.79 N, 10.96 E | 8.5 km |
  | Hergla (36.03 N, 10.55 E) | 36.04 N, 10.71 E | 14.3 km |
  | Bizerte (37.30 N, 9.90 E) | 37.38 N, 9.96 E | 9.8 km |

  All three cells returned non-null SST, current and wave values (request: `hourly=sea_surface_temperature,ocean_current_velocity,wave_height`) [[19]](#s19).
- **Access and licence:** no API key is needed on the free tier. The free tier is limited to fewer than 10,000 calls a day, 5,000 an hour and 600 a minute, and to non-commercial use. Sites or apps with subscriptions or ads, and commercial products, need a paid plan [[21]](#s21). Data are CC BY 4.0, and a link such as "Weather data by Open-Meteo.com" must appear wherever the data are displayed [[22]](#s22). Upstream marine data carry their providers' terms, including the Copernicus Marine and Météo-France licences [[22]](#s22).

### 5. EMODnet

- **Physics:** in-situ temperature, salinity and current profiles, waves, wind, sea level and turbidity from moorings, Argo floats, gliders, ferryboxes, HF radar and tide gauges. Data come in near-real-time and as quality-controlled archives, downloadable as NetCDF, CSV or TXT [[23]](#s23). The page does not list oxygen. It also does not say whether any platform lies near Monastir, Hergla or Bizerte, which needs checking in the EMODnet map viewer.
- **Bathymetry:** the 2024 Digital Terrain Model has a 1/16 × 1/16 arc-minute grid (about 115 m). Its box (36° W–43° E, 15–90° N) and its Central Mediterranean region include Tunisian waters. Formats include GeoTIFF, NetCDF, ESRI ASCII and XYZ, and the model is also served as WMTS [[24]](#s24). This is site context (depth under cages), not monitoring data.
- **Licence:** "unless indicated otherwise", EMODnet data products are EU-owned and licensed CC BY 4.0. Individual datasets may carry their originators' own licences, so the metadata must be checked for each dataset [[25]](#s25).

### 6. NOAA SST and marine-heatwave products

- **OISST v2.1:** daily, 1/4° global SST from 1 September 1981, blending satellite, ship, buoy and Argo data. Available via NetCDF, THREDDS and ERDDAP. The dataset citation is Huang et al. (2020) [[26]](#s26). At about 25 km it is too coarse for bay-scale monitoring, but its long record suits climatology baselines.
- **Coral Reef Watch CoralTemp v3.1:** daily global SST at 0.05° (5 km), processed midday US Eastern time for the previous day. Derived products include SST anomaly, HotSpot and Degree Heating Weeks. Access is via HTTP, FTP, THREDDS and ERDDAP [[27]](#s27).
- **PSL marine-heatwave forecast:** monthly-mean forecasts of marine-heatwave probability, from the NMME seasonal ensemble (verified against OISST regridded to 1°), 9–11 months ahead, issued monthly. A marine heatwave is SST anomaly above the 90th percentile of a 1991–2020 climatology. The Mediterranean is one of the regions shown. The forecasts are labelled "experimental and intended for research purposes" [[28]](#s28).
- **Licence:** under NCEI's open-data policy, NOAA environmental data "are in the public domain in the United States", and NCEI works to apply CC0 for international users [[29]](#s29).

### 7. Tunisian national sources

- **INM (Institut National de la Météorologie, meteo.tn):** publishes web marine bulletins. These are BMS warnings, a coastal forecast and an offshore forecast. The coastal forecast gives wind (knots), significant wave height, swell direction, visibility and weather for named zones (Serrat, Gulf of Tunis, Gulf of Hammamet, La Chebba, Djerba), about two days ahead [[30]](#s30)[[31]](#s31). No API, sea-temperature field or machine-readable download was found. The site lists a product catalogue, service tariffs and general conditions of sale [[30]](#s30), which suggests data beyond the bulletins are supplied as paid services.
- **INSTM (Institut National des Sciences et Technologies de la Mer):** holds CTD profiles from 1995 onwards (temperature, dissolved oxygen, conductivity) for the Tunisian coast and the Sicily Channel. The catalogue record lists access as "No access; by negotiation; unrestricted", with different restrictions on different subsets, and points to SeaDataNet [[32]](#s32). It is an archive for validation and climatology, not a live feed.

### Comparison table

| Source / product | Key variables (units) | Spatial res. | Time step | Latency / update | Forecast | Near-shore coverage (Monastir, Hergla, Bizerte) | Access & auth | Licence (portfolio / commercial) |
|---|---|---|---|---|---|---|---|---|
| CMEMS MED physics `006_013` | Temperature °C, currents m s⁻¹, salinity, SSH, MLD | 1/24° (~4 km), 141 levels | 15 min, 1 h, 1 d, 1 mo | Daily, 16:00 | ~10 days (inferred from data extent) | Model cells several km wide; bay-scale processes not resolved | `copernicusmarine` toolbox, ARCO Zarr/NetCDF; free account; no volume quotas | Free; derivative works allowed; credit + DOIs required / same |
| CMEMS MED biogeochemistry `006_014` | O₂ mmol m⁻³, chl-a mg m⁻³, nutrients, PFTs | 1/24° (~4 km) | 1 d, 1 mo | Daily (+ weekly analysis) | 10 days | As above; the only public O₂ forecast found | As above | As above |
| CMEMS MED SST L4 `010_004` | Foundation SST, SST anomaly (1991–2020) | 1/100° and 1/16° | Daily (night) | Daily | None | ~1 km, gap-filled; near-shore pixel quality not verified | As above | As above |
| CMEMS MED ocean colour L3 `009_141` | Chl-a, PFTs, KD490, IOPs | 300 m (OLCI), 1 km (multi) | Daily | NRT, daily | None | 300 m pixels; cloud gaps | As above | As above |
| CMEMS MED HR ocean colour `009_205` | Chl-a µg L⁻¹, turbidity FNU, SPM mg L⁻¹ | 100 m | Per overpass, daily mosaic | ≤24 h, max 3 days | None | **Best**: 20 km coastal strip at 100 m; cloud and overpass limited | As above | As above |
| Sentinel-2 MSI (CDSE) | Reflectance (L2A) | 10–60 m | 5-day revisit | Not verified | None | Coastal waters to 20 km systematically acquired | STAC, S3, OData, Sentinel Hub; free account; quotas | Free, full, open; "Copernicus Sentinel data [Year]" / same |
| Sentinel-3 OLCI (CDSE) | Reflectance, water products | ~300 m | <1.4-day revisit (2 sats, >30° N) | Not verified | None | 300 m pixels | As above | As above |
| Open-Meteo marine API | SST °C, currents, waves m, sea level | ~8 km (SMOC, SST), 5–25 km waves | 1 h (SST 6 h) | Upstream daily to 6-hourly | Up to 8 days via API | Snaps 8.5–14.3 km offshore at test points; "coastal accuracy limited" | REST/JSON, no key; 600/min, 5,000/h, 10,000/day | CC BY 4.0, link required / **paid plan required** |
| Open-Meteo weather API | Air temp, wind, radiation, rain, cloud | 9–25 km (global models) | 1 h | Hourly to 6-hourly | Up to 16 days | Land-and-sea grid; no marine gap issue | As above | As above |
| EMODnet Physics | In-situ T, S, currents, waves, turbidity | Point platforms | Platform-dependent | NRT and archive | None | Unverified: no platform near the three bays confirmed | Map viewer, downloads (NetCDF/CSV) | CC BY 4.0 default; per-dataset terms / same |
| EMODnet Bathymetry DTM 2024 | Depth m | ~115 m | Static | — | — | Covers Tunisian waters | Downloads, WMTS | As above |
| NOAA OISST v2.1 | SST | 1/4° | Daily | Daily | None | Too coarse for bays | NetCDF, THREDDS, ERDDAP; no account | Public domain (US), CC0 intent / same |
| NOAA CRW CoralTemp v3.1 | SST, anomaly, DHW | 0.05° (5 km) | Daily | Next-day | None | 5 km pixels | HTTP, FTP, ERDDAP; no account | As above |
| NOAA PSL MHW forecast | MHW probability | Not stated (verified at 1°) | Monthly | Monthly | 9–11 months | Basin-scale only | NetCDF download | Public domain; "experimental, research purposes" |
| INM (meteo.tn) | Wind kn, wave height m, visibility | Named coastal zones | Bulletin periods | Bulletin updates | ~2 days | Zones named: Serrat, Gulf of Tunis, Gulf of Hammamet, La Chebba, Djerba (Hergla and Monastir lie on or near the Gulf of Hammamet, by inference); Bizerte not named | Web pages only; priced services | Not stated (conditions of sale only) |
| INSTM CTD archive | T, O₂, conductivity profiles | Station profiles | Cruise-based | Archive (1995–) | None | Tunisian coast; station locations unverified | SeaDataNet; by negotiation | Restricted per subset |

### Recommended shortlist per variable

| Variable | Primary | Secondary / fallback | Notes |
|---|---|---|---|
| Water temperature (forecast, profile) | CMEMS physics `006_013`, hourly `thetao` | Open-Meteo marine SST (non-commercial) | Bias-correct against cage sensors; model cells are kilometres from the cages. |
| Sea surface temperature (observed) | CMEMS SST L4 `010_004`, 1/100° | NOAA CRW CoralTemp 5 km; OISST for long baselines | L4 is a nighttime foundation SST, not the daytime surface peak. |
| Marine heatwave | CMEMS SST anomaly `010_004` (1991–2020 baseline) for detection | NOAA PSL MHW forecast for monthly outlook | PSL is experimental and research-only by its own label. |
| Dissolved oxygen | CMEMS biogeochemistry `006_014` `o2` (daily, mmol m⁻³) | None live; INSTM CTD archive for validation if access is granted | No public observation exists at farm scale; cage sensors are required. |
| Chlorophyll-a | CMEMS HR ocean colour `009_205` (100 m) | CMEMS `009_141` OLCI 300 m; CMEMS biogeochemistry `chl` for forecast | Satellite data are surface-only and cloud-dependent. |
| Turbidity / suspended matter | CMEMS HR ocean colour `009_205` (FNU, mg L⁻¹) | Sentinel-2 L2A via CDSE with a custom retrieval | — |
| Currents | CMEMS physics `006_013` hourly `uo`/`vo` (or 15-min) | Open-Meteo marine (SMOC, ~8 km) | Coastal accuracy limited in both. |
| Waves / sea state | Open-Meteo marine (non-commercial) | INM coastal bulletin and BMS warnings | INM is the official national warning source. |
| Weather (wind, air temperature, radiation) | Open-Meteo weather API (non-commercial) | INM bulletins | A commercial product needs a paid plan or a direct upstream model feed. |
| Depth / site context | EMODnet DTM 2024 (~115 m) | — | Static layer for the digital twin. |

## Implications for this project

- **Ocean-forecast specialist:** build on the Copernicus Marine toolbox and two products, physics `006_013` and biogeochemistry `006_014`. One free account and one Python client cover temperature, currents, oxygen and chlorophyll, with a ten-day horizon and a daily refresh at 16:00. The ingestion schedule should run after that update.
- **Readings from models are context, not truth at the cage.** A 4 km cell, and the 8.5–14.3 km offsets seen with Open-Meteo, mean that public values describe the water mass outside the bay. Anomaly rules should treat public readings as a regional signal and prior. Cage sensor readings stay authoritative for verdicts. The evidence a specialist returns should record grid-cell coordinates and distance to the farm.
- **Oxygen alerts cannot rely on public data alone.** The biogeochemistry `o2` field is daily and model-only. It can support a *monitor* verdict (for example, a forecast drop with rising temperature), but a *warn* verdict on oxygen should rest on cage sensors. Convert units at ingestion (1 mmol m⁻³ = 0.032 mg L⁻¹).
- **Satellite specialist:** the 100 m HR ocean-colour product is the only farm-scale public observation, for chlorophyll and turbidity. It is intermittent (cloud, overpass), so investigations must allow for missing evidence.
- **Licensing for a public portfolio is straightforward.** Show the Copernicus Marine credit with product DOIs, "Contains modified Copernicus Sentinel data [Year]", the Open-Meteo link, the EMODnet CC BY statement and the NOAA source, wherever data are displayed, including the digital twin.
- **For a commercial product,** Open-Meteo's free tier must be replaced, either by a paid Open-Meteo plan or by direct upstream feeds. Copernicus Marine, Sentinel, EMODnet (per-dataset check) and NOAA (except the PSL heatwave forecast, which is research-labelled) remain usable. Copernicus Marine funding is planned to 30 June 2028, a dependency worth recording in an ADR.
- **Tunisian sources** add official marine warnings (INM) and a possible validation archive (INSTM), but no live machine-readable feed. Any use beyond reading public bulletins needs a data agreement.

### Open questions (not verified here)

- Whether Copernicus Marine 4.2 km cells nearest each farm are sea or land-masked inside the Bay of Monastir. This needs a toolbox subset with an account.
- Sentinel-2 and Sentinel-3 product timeliness on CDSE, and the cloud-free overpass frequency over the three bays.
- Whether any EMODnet Physics or Copernicus in-situ platform lies close enough to the three bays to serve as a reference.
- INM's terms and prices for data services, and the conditions for INSTM CTD access.
- Direct upstream licences for weather and wave forecasts (for example ECMWF open data) as a commercial replacement for Open-Meteo.

## Sources

1. <a id="s1"></a>Copernicus Marine — Mediterranean Sea Physics Analysis and Forecast, product page. https://data.marine.copernicus.eu/product/MEDSEA_ANALYSISFORECAST_PHY_006_013/description
2. <a id="s2"></a>Copernicus Marine STAC — `MEDSEA_ANALYSISFORECAST_PHY_006_013` product metadata. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_PHY_006_013/product.stac.json
3. <a id="s3"></a>Copernicus Marine STAC — `cmems_mod_med_phy-temp_anfc_4.2km-2D_PT1H-m_202611`. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_PHY_006_013/cmems_mod_med_phy-temp_anfc_4.2km-2D_PT1H-m_202611/dataset.stac.json
4. <a id="s4"></a>Copernicus Marine STAC — `cmems_mod_med_phy-cur_anfc_4.2km-2D_PT1H-m_202611`. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_PHY_006_013/cmems_mod_med_phy-cur_anfc_4.2km-2D_PT1H-m_202611/dataset.stac.json
5. <a id="s5"></a>Copernicus Marine STAC — `MEDSEA_ANALYSISFORECAST_BGC_006_014` product metadata. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_BGC_006_014/product.stac.json
6. <a id="s6"></a>Copernicus Marine — Mediterranean Sea Biogeochemistry Analysis and Forecast, product page. https://data.marine.copernicus.eu/product/MEDSEA_ANALYSISFORECAST_BGC_006_014/description
7. <a id="s7"></a>Copernicus Marine STAC — `cmems_mod_med_bgc-bio_anfc_4.2km_P1D-m_202611`. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_BGC_006_014/cmems_mod_med_bgc-bio_anfc_4.2km_P1D-m_202611/dataset.stac.json
8. <a id="s8"></a>Copernicus Marine STAC — `cmems_mod_med_bgc-pft_anfc_4.2km_P1D-m_202611`. https://stac.marine.copernicus.eu/metadata/MEDSEA_ANALYSISFORECAST_BGC_006_014/cmems_mod_med_bgc-pft_anfc_4.2km_P1D-m_202611/dataset.stac.json
9. <a id="s9"></a>Copernicus Marine STAC — `SST_MED_SST_L4_NRT_OBSERVATIONS_010_004`. https://stac.marine.copernicus.eu/metadata/SST_MED_SST_L4_NRT_OBSERVATIONS_010_004/product.stac.json
10. <a id="s10"></a>Copernicus Marine STAC — `OCEANCOLOUR_MED_BGC_L3_NRT_009_141`. https://stac.marine.copernicus.eu/metadata/OCEANCOLOUR_MED_BGC_L3_NRT_009_141/product.stac.json
11. <a id="s11"></a>Copernicus Marine STAC — `OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205`. https://stac.marine.copernicus.eu/metadata/OCEANCOLOUR_MED_BGC_HR_L3_NRT_009_205/product.stac.json
12. <a id="s12"></a>Copernicus Marine Toolbox documentation. https://toolbox-docs.marine.copernicus.eu/en/stable/
13. <a id="s13"></a>Copernicus Marine Service — Service Commitments and Licence. https://marine.copernicus.eu/user-corner/service-commitments-and-licence
14. <a id="s14"></a>SentiWiki — Sentinel-2 mission. https://sentiwiki.copernicus.eu/web/s2-mission
15. <a id="s15"></a>SentiWiki — Sentinel-3 mission. https://sentiwiki.copernicus.eu/web/s3-mission
16. <a id="s16"></a>Copernicus Data Space Ecosystem — STAC API documentation. https://documentation.dataspace.copernicus.eu/APIs/STAC.html
17. <a id="s17"></a>Copernicus Data Space Ecosystem — Quotas and limitations. https://documentation.dataspace.copernicus.eu/Quotas.html
18. <a id="s18"></a>European Commission — Legal notice on the use of Copernicus Sentinel Data and Service Information. https://sentinels.copernicus.eu/documents/247904/690755/Sentinel_Data_Legal_Notice
19. <a id="s19"></a>Open-Meteo — Marine Weather API documentation (and live API responses, 2026-12-05). https://open-meteo.com/en/docs/marine-weather-api
20. <a id="s20"></a>Open-Meteo — Weather Forecast API documentation. https://open-meteo.com/en/docs
21. <a id="s21"></a>Open-Meteo — Terms. https://open-meteo.com/en/terms
22. <a id="s22"></a>Open-Meteo — Licence. https://open-meteo.com/en/licence
23. <a id="s23"></a>EMODnet — Physics. https://emodnet.ec.europa.eu/en/physics
24. <a id="s24"></a>EMODnet — Bathymetry. https://emodnet.ec.europa.eu/en/bathymetry
25. <a id="s25"></a>EMODnet — Terms of Use for online services, data and data products. https://emodnet.ec.europa.eu/en/terms-use-emodnet-online-services-data-and-data-products
26. <a id="s26"></a>NOAA NCEI — Optimum Interpolation SST (OISST). https://www.ncei.noaa.gov/products/optimum-interpolation-sst
27. <a id="s27"></a>NOAA Coral Reef Watch — Daily Global 5km product suite. https://coralreefwatch.noaa.gov/product/5km/index.php
28. <a id="s28"></a>NOAA PSL — Marine Heatwave Forecasts. https://psl.noaa.gov/marine-heatwaves/
29. <a id="s29"></a>NOAA NCEI — Open Data Policy (NCEI PD-10-2-02). https://www.ncei.noaa.gov/sites/default/files/2023-12/NCEI%20PD-10-2-02%20-%20Open%20Data%20Policy%20Signed.pdf
30. <a id="s30"></a>Institut National de la Météorologie (Tunisia) — home page and Marine menu. https://www.meteo.tn/
31. <a id="s31"></a>Institut National de la Météorologie (Tunisia) — coastal marine forecast. https://www.meteo.tn/fr/meteo-marine-zone-cotiere
32. <a id="s32"></a>EDMED (BODC) — CTD data collected in the Mediterranean Sea by INSTM, Tunisia. https://www.bodc.ac.uk/resources/inventories/edmed/report/6158/
