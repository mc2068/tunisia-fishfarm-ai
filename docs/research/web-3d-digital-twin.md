# Web 3D digital twin: technology options

Research for [#8](https://github.com/mc2068/tunisia-fishfarm-ai/issues/8). Sources checked December 2026.

## Question

Which web 3D technology should render a live digital twin of a Tunisian bay, its farms and cages?

Options in scope: Three.js with React Three Fiber, Babylon.js, CesiumJS, Unity WebGL (Unity Web), and deck.gl / MapLibre 3D layers. Criteria: realistic water, coastline and bathymetry; georeferenced placement of cages; streaming live events from a backend (WebSocket/SSE); animating data flow and agent activity; performance in a laptop browser; asset sources; learning curve and effort for one developer.

## Summary

- **No option covers every criterion out of the box.** The options split into *geospatial engines* (CesiumJS, deck.gl / MapLibre), which place things by longitude/latitude on real terrain but render water plainly, and *general 3D engines* (Three.js / R3F, Babylon.js, Unity), which have stronger water and effects but no built-in notion of geography.
- **CesiumJS** is the only option with ready-made global bathymetry and terrain (Cesium World Bathymetry), time-dynamic entities and an incremental streaming format (CZML). Its built-in water is a material and a globe wave effect, not an ocean simulation. Cesium World Bathymetry is served through Cesium ion, whose free Community plan is for personal and non-commercial use.
- **Three.js (with or without React Three Fiber)** and **Babylon.js** both ship animated water with reflections in official examples, support WebGPU with a WebGL 2 fallback, and can be georeferenced by mounting them inside MapLibre or by loading 3D Tiles / quantized-mesh terrain through `3d-tiles-renderer`.
- **deck.gl / MapLibre** are strongest for map-native data overlays (animated trips, instanced glTF models at lng/lat, terrain from DEM tiles), and MapLibre has official examples that embed Three.js and Babylon.js scenes. Neither offers a water surface.
- **Unity Web** brings a full game engine but its water system is HDRP-only and HDRP does not build for the web; browser networking is limited to the Fetch API and JavaScript interop, so WebSocket/SSE must go through a JavaScript plugin.
- **Open data exists for the bay:** EMODnet Bathymetry DTM 2024 (~115 m grid, covers the Mediterranean, gaps filled with GEBCO), the GEBCO 2026 grid (15 arc-seconds, public domain), OpenStreetMap land polygons (ODbL) and Copernicus DEM GLO-30 for land.

## Findings

### Comparison

| Criterion | Three.js + R3F | Babylon.js | CesiumJS | Unity Web | deck.gl / MapLibre |
|---|---|---|---|---|---|
| Licence | MIT [1] | Apache 2.0 [7] | Apache 2.0 [12]; ion data has separate plans [13] | Proprietary; Personal plan free up to $200k revenue and funding [31] | deck.gl MIT-style [21]; MapLibre BSD-3 [24] |
| Water surface | `Water` / `WaterMesh` + `Sky` addons in official ocean examples (WebGL and WebGPU) [3][4] | `WaterMaterial` with reflection, refraction, wind and waves [8]; FFT ocean demo on WebGPU [10] | `Water` material type [16]; `showWaterEffect` animated waves on water-masked terrain [15] | Water system is HDRP-only; HDRP does not support WebGL [29] | None built in |
| Bathymetry / terrain | Not built in; via `3d-tiles-renderer` (3D Tiles, quantized mesh, Cesium ion) [6] or own mesh from a DEM | Not built in; `3d-tiles-renderer` has a Babylon.js package [6] | Built in; Cesium World Bathymetry (GEBCO 2023 + regional sets) [14]; self-hosted quantized-mesh via `fromUrl` [17] | Not built in; Cesium for Unity supports Web on Unity 6+ [30] | MapLibre `raster-dem` terrain [25][26] and quantized-mesh via plugin [28]; deck.gl `TerrainLayer` from elevation images [20] |
| Georeferenced cages | Via MapLibre (`maplibre-gl-three`) with ECEF placement [27] or via 3D Tiles frame | Via MapLibre custom layer with `MercatorCoordinate` [9] | Native (entities and glTF models at lon/lat/height) [18] | Via Cesium for Unity [30] | Native; `ScenegraphLayer` places glTF instances by position [19] |
| Live events in browser | Any JS (WebSocket / EventSource) [36][37] | Any JS [36][37] | Any JS; CZML designed for incremental streaming, `CzmlDataSource.process()` merges updates [22][23] | No `System.Net.WebSockets`; Fetch-based `UnityWebRequest`; JS → C# via `SendMessage` (string or number only) [32][33] | Any JS; update only changed attributes with `updateTriggers` [35] |
| Data-flow / activity animation | Shaders, TSL, instancing (`InstancedMesh`) [5][34] | Node Material, thin instances [11][38] | Time-dynamic entities and paths on a clock (CZML) [22] | Full engine animation | `TripsLayer` animated paths with fading trails [39] |
| GPU API | `WebGPURenderer` with WebGL 2 fallback [5] | WebGPU since 5.0, WebGL kept side by side [11] | WebGL | WebGL 2; WebGPU experimental in URP [29] | WebGL 2 (interleaved mode needs WebGL 2) [60] |

Numbers in brackets refer to [Sources](#sources). Effort and learning-curve notes are in each option's section and are marked as assessment where no source states them.

### Three.js with React Three Fiber

- Three.js is MIT-licensed [1]. React Three Fiber (R3F) is a React renderer for Three.js; its docs state that everything that works in Three.js works in R3F and list an ecosystem of helpers (drei, postprocessing, rapier physics, zustand state) [2]. The docs also claim R3F has no rendering overhead compared with plain Three.js; this is the project's own claim [2].
- **Water:** the official `webgl_shaders_ocean` example combines the `Water` and `Sky` addons with a water-normals texture and bloom post-processing [3]. The WebGPU counterpart `webgpu_ocean` uses `WaterMesh` and `SkyMesh` and is described as an "animated water surface reflecting a procedural sky" [4]. The examples folder also contains `webgpu_water`, `webgpu_caustics` and `webgl_gpgpu_water` (listed from the repository, release r187) [40].
- **Renderer:** `WebGPURenderer` uses WebGPU when available and falls back to a WebGL 2 backend; `forceWebGL` forces the fallback [5].
- **Many cages:** `InstancedMesh` draws many objects that share geometry and material with per-instance transforms, reducing draw calls [34].
- **Geography:** Three.js has no geographic coordinate system. Two documented routes exist: (a) MapLibre's official example adds Three.js content, 3D Tiles and a glTF model to a MapLibre globe with terrain through `maplibre-gl-three`, placing objects with an ECEF matrix from lng/lat and height [27]; (b) `3d-tiles-renderer` (NASA-AMMOS, Apache 2.0) renders 3D Tiles in Three.js, Babylon.js and R3F and has examples for Cesium ion, Google Photorealistic Tiles and quantized-mesh overlays [6].
- **Effort (assessment):** largest ecosystem and example base of the JavaScript options; R3F suits a React dashboard but adds React concepts. Water, terrain and geography are assembled from separate pieces.

### Babylon.js

- Apache 2.0 [7]. WebGPU has been supported since 5.0 (May 2022) and WebGL is maintained side by side; the engine must be chosen before the scene is created [11].
- **Water:** `WaterMaterial` (materials library) gives reflection and refraction of listed meshes, wind force and direction, wave height and length, and water colour blending [8]. A WebGPU FFT ocean demo (Popov72/OceanDemo, MIT, a Babylon.js port of the FFT-Ocean project) has a live page and a Playground version; it requires WebGPU [10].
- **Many cages:** thin instances avoid per-object JavaScript cost when drawing thousands of identical meshes [38].
- **Geography:** no built-in geographic frame. MapLibre's official example mounts a Babylon.js engine on MapLibre's WebGL context as a custom layer and places a glTF model with `MercatorCoordinate.fromLngLat` and metre scaling [9]. `3d-tiles-renderer` has a Babylon.js package with Mars and Google Photorealistic examples [6].
- **Effort (assessment):** a batteries-included engine (GUI, inspector, Playground) with a single TypeScript API; fewer geospatial integrations than Three.js.

### CesiumJS

- Apache 2.0, with listed third-party components and patents [12]. The API covers terrain providers, 3D Tiles, glTF models and CZML [41].
- **Bathymetry:** Cesium World Bathymetry is a global quantized-mesh terrain combining GEBCO 2023, regional high-resolution sets and land topography. Stated resolution is about 450 m globally, finer only in listed regions (US coasts, Swiss lakes, Great Barrier Reef, Gulf of Mexico) [14]. Tunisia is not among the listed high-resolution regions, so the bay would be at the global resolution. Cesium's article on using it shows lighting with vertex normals, vertical exaggeration and an elevation colour-ramp / contour globe material, and recommends disabling fog and atmosphere for seafloor views [42].
- **Water:** `Globe.showWaterEffect` shows an animated wave effect "in areas of the globe covered by water" [15]; this depends on terrain supplying a water mask (`requestWaterMask`) [17]. A `Water` material type exists with base colour, normal map, frequency, amplitude and animation speed uniforms [16]. Globe translucency lets the user see under the sea surface [15]. Whether Cesium World Bathymetry tiles carry a water mask was not confirmed.
- **Georeferencing:** entities and glTF models are positioned by longitude, latitude and height; the Sandcastle gallery includes glTF model placement and clamping to ground [18].
- **Live events:** CZML is "structured for efficient, incremental streaming to a client" and clients can join a stream in progress [22]. `CzmlDataSource.process()` adds data without clearing existing data, whereas `load()` replaces it [23]. Time-dynamic positions and a clock/timeline suit replaying an investigation.
- **Data access and licensing:** Cesium World Bathymetry is accessed through Cesium ion [14]. The ion Community plan is for "personal and non-commercial use" with 10 GB storage and 15 GB/month streaming; commercial use by organisations over $50k revenue or funding needs a paid plan [13]. CesiumJS itself runs without ion if imagery and terrain come from other servers; the offline guide shows replacing the ion imagery and disabling the ion geocoder [43], and `CesiumTerrainProvider.fromUrl` reads any Cesium-format terrain server [17].
- **Effort (assessment):** geography, terrain and time come for free; photoreal water and stylised effects take custom shaders.

### Unity Web (formerly Unity WebGL)

- **Licence:** Unity Personal is free for customers with up to $200,000 in revenue and funding; the splash screen is optional in Unity 6 [31].
- **Browsers:** desktop Chrome, Firefox, Safari and Edge with WebGL 2 and 64-bit WebAssembly; mobile iOS Safari 15+ and Android Chrome 58+ are listed [44].
- **Water:** Unity's render-pipeline comparison lists every water-system feature as HDRP-only, and lists WebGL as unsupported by HDRP (supported by Built-in and URP). WebGPU is listed as experimental for URP only [29]. A Unity Web twin would therefore use URP with a custom or third-party water shader.
- **Networking:** browsers do not give direct socket access; `System.Net.Sockets`, `System.Net.Http` and `System.Net.WebSockets` are unsupported. `UnityWebRequest` is implemented on the Fetch API [32]. JavaScript calls into C# through `SendMessage`, limited to methods with no parameter, one string or one number [33]. A WebSocket or EventSource client would live in JavaScript (`.jslib` plugin or host page) and forward JSON strings.
- **Runtime limits:** C# runs on a single thread; `System.Threading` timers do not fire; native C/C++ multithreading is experimental and needs cross-origin isolation headers [45]. The `.data` file holds all assets and must download before start unless Addressables are used [46].
- **Geography:** Cesium for Unity lists Web (WebGL and WebGPU) as supported on Unity 6+, with native multithreading enabled and COOP/COEP headers on the host [30].
- **Effort (assessment):** strongest authoring tools, but a C# codebase separate from a JavaScript dashboard, a heavy initial download, and a JS bridge for live data.

### deck.gl and MapLibre GL JS

- deck.gl is MIT-style licensed (vis.gl contributors) [21]; MapLibre GL JS is BSD-3-Clause [24].
- **Terrain and coastline:** MapLibre renders 3D terrain from `raster-dem` sources (terrarium, mapbox or custom encodings) with hillshade and sky [25][26], and can load quantized-mesh terrain through a plugin [28]. deck.gl's `TerrainLayer` meshes an elevation image with a configurable decoder and offset [20]. Neither documents how terrain below sea level is shown beneath a water surface; this was not verified.
- **Cages:** `ScenegraphLayer` draws many instances of a glTF model positioned per data item, with per-instance orientation and scale and glTF animation playback [19]. The deck.gl "Flight Tracker" example renders aircraft models this way [48].
- **Data flow:** `TripsLayer` animates timestamped paths with fading trails driven by `currentTime` [39]; the official example animates New York taxi trips [47].
- **Integration:** deck.gl renders inside MapLibre's WebGL 2 context ("interleaved") or as an overlay canvas [60]. MapLibre's examples also embed Three.js [27] and Babylon.js [9] as custom layers, which is how a general 3D engine can be added for water and effects.
- **Performance:** deck.gl's guide reports fluid 60 FPS up to about 1 million items for basic layers on 2015 MacBook Pros, and recommends `updateTriggers` so live updates recompute only changed attributes [35].
- **Effort (assessment):** quickest route to a correct map with data overlays; realistic water and close-up cage scenes require adding Three.js or Babylon.js.

### Data and asset sources for the bay

| Source | What it gives | Resolution | Terms |
|---|---|---|---|
| EMODnet Bathymetry DTM 2024 | Seabed elevation for European seas incl. the Mediterranean; coastlines at LAT/MSL/MHW | 1/16 arc-minute, about 115 m [49] | ERDDAP licence: "may be used and redistributed for free but is not intended for legal use" [50]. Gaps filled with GEBCO 2024 and IBCAO V4 [51] |
| GEBCO 2026 grid | Global bathymetry and topography; netCDF, GeoTIFF, ASCII; type-identifier grid | 15 arc-seconds [52] | "placed in the public domain and may be used free of charge" [52] |
| OSM land polygons | Coastline-derived land polygons, WGS84 or Mercator shapefiles | Vector [53] | ODbL, © OpenStreetMap contributors [53] |
| Copernicus DEM GLO-30 | Land surface model, GeoTIFF tiles | 30 m [54] | Free licence; attribution to DLR and Airbus required when distributing [54] |
| Sentinel-2 cloudless (EOX) | Satellite basemap | — | CC BY-NC-SA 4.0 for non-commercial use; commercial use needs an EOX licence [55] |
| Poly Haven | HDRIs, textures, 3D models for sky, water and materials | — | CC0 [56] |

- The EMODnet DTM grid extends from about 15°N to 90°N and 36°W to 43°E and can be subset through ERDDAP griddap; elevation is relative to Lowest Astronomical Tide [50]. The Tunisian coast lies inside this box; whether cells in a given bay come from surveys or GEBCO infill can be checked with the DTM's source-reference and quality layers [51].
- glTF 2.0 is a royalty-free ISO/IEC standard (12113:2022) [57] and is the model format accepted by every option above. No ready-made, openly licensed sea-cage model was identified in this research; a cage (floating ring, net cylinder, mooring lines) is simple enough to build procedurally or model once and export to glTF.

### Reference scenes

Two or three public scenes per option showing what it can achieve.

- **Three.js / R3F**
  - [three.js webgpu ocean](https://threejs.org/examples/#webgpu_ocean) — animated water reflecting a procedural sky [4]
  - [three.js webgl ocean](https://threejs.org/examples/#webgl_shaders_ocean) — `Water` + `Sky` addons, WebGL [3]
  - [3d-tiles-renderer Cesium ion example](https://nasa-ammos.github.io/3DTilesRendererJS/three/ionExample.html) and [R3F water-shader](https://pmndrs.github.io/examples/water-shader) [6][2]
- **Babylon.js**
  - [WaterMaterial playground](https://playground.babylonjs.com/#1SLLOJ#20) [8]
  - [WebGPU FFT ocean demo](https://popov72.github.io/OceanDemo/dist/index.html) ([Playground](https://playground.babylonjs.com/#YX6IB8#758)) [10]
  - [MapLibre: add a 3D model with Babylon.js](https://maplibre.org/maplibre-gl-js/docs/examples/add-a-3d-model-with-babylonjs/) [9]
- **CesiumJS**
  - [Global Bathymetry](https://sandcastle.cesium.com/?id=bathymetry) — lighting, contours and colour ramp on Cesium World Bathymetry [58]
  - [Globe Translucency](https://sandcastle.cesium.com/?id=globe-translucency) — see beneath the surface [58]
  - [glTF Models](https://sandcastle.cesium.com/?id=3d-models) and [CZML time-dynamic point](https://sandcastle.cesium.com/?id=czml-point-time-dynamic) [58]
- **Unity Web**
  - [Getting started with Unity Web](https://learn.unity.com/tutorial/getting-started-with-unity-web) — URP 3D sample built for the browser [46]
  - [Unity Play](https://play.unity.com/en) — hosted Unity Web builds [59]
  - [Cesium for Unity supported platforms](https://cesium.com/learn/cesium-unity/ref-doc/supported-platforms.html) — geospatial route for Web builds [30]. No official georeferenced ocean scene running in the browser was found.
- **deck.gl / MapLibre**
  - [deck.gl TripsLayer](https://deck.gl/examples/trips-layer) — animated trails [47]
  - [deck.gl ScenegraphLayer "Flight Tracker"](https://deck.gl/examples/scenegraph-layer) — glTF models at live positions [48]
  - [MapLibre: 3D Tiles and models using Three.js](https://maplibre.org/maplibre-gl-js/docs/examples/add-3d-tiles-3d-objects-and-models-using-threejs/) and [MapLibre 3D terrain](https://maplibre.org/maplibre-gl-js/docs/examples/3d-terrain/) [27][25]

## Implications for this project

- **The choice is mainly between two shapes.** (1) A geospatial engine as the base (CesiumJS, or MapLibre + deck.gl) with water and effects added; or (2) a general 3D engine (Three.js/R3F or Babylon.js) as the base with geography added through a local metric frame, a DEM-derived mesh, or `3d-tiles-renderer`. MapLibre with an embedded Three.js or Babylon.js layer sits between the two.
- **A single bay is small.** The twin needs one bay and a few farms, not a globe. A local coordinate frame (metres east/north of a bay origin) with terrain built from an EMODnet or GEBCO subset is viable in any engine; a globe engine matters more if the view must zoom from country scale to cage scale.
- **Bathymetry resolution is coarse near shore.** EMODnet (~115 m) and Cesium World Bathymetry (~450 m outside listed regions) will show the shape of the bay, not seabed detail under individual cages. Vertical exaggeration, as Cesium's article recommends, may be needed for the seabed to read on screen.
- **Licensing affects Cesium ion and some imagery.** Cesium World Bathymetry and ion imagery fall under the ion plan terms; self-hosting terrain derived from EMODnet/GEBCO avoids that dependency. Sentinel-2 cloudless is non-commercial unless licensed; OSM-derived and Copernicus data carry attribution duties.
- **Live events are engine-neutral in the JavaScript options.** WebSocket or SSE arrive in plain JavaScript and can update scene state directly; Cesium adds CZML as a ready streaming format. Unity needs a JavaScript bridge that passes strings into C#. The event contract (readings, investigation steps, alerts) can be designed independently of the renderer.
- **Laptop performance hinges on instancing and update discipline** (instanced cages, attribute-level updates) more than on engine choice for a scene of this size. WebGPU-only demos (Babylon FFT ocean) need a WebGL fallback for broad browser coverage; Three.js and Babylon.js both keep WebGL 2 paths.
- **Not verified here:** measured frame rates of any option on a typical laptop; whether MapLibre terrain renders negative elevations under a sea surface; whether Cesium World Bathymetry tiles include a water mask for `showWaterEffect`; the exact EMODnet coverage quality in the Monastir bay. These are good candidates for a short prototype before the decision.

## Sources

1. three.js LICENSE (MIT) — https://github.com/mrdoob/three.js/blob/dev/LICENSE
2. React Three Fiber introduction — https://r3f.docs.pmnd.rs/getting-started/introduction ; examples — https://r3f.docs.pmnd.rs/getting-started/examples
3. three.js `webgl_shaders_ocean` source — https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/webgl_shaders_ocean.html
4. three.js `webgpu_ocean` — https://threejs.org/examples/webgpu_ocean.html ; source https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/webgpu_ocean.html
5. three.js `WebGPURenderer` docs — https://threejs.org/docs/pages/WebGPURenderer.html
6. 3DTilesRendererJS README — https://github.com/NASA-AMMOS/3DTilesRendererJS
7. Babylon.js licence (Apache 2.0) — https://github.com/BabylonJS/Babylon.js/blob/master/license.md
8. Babylon.js Water Material — https://doc.babylonjs.com/toolsAndResources/assetLibraries/materialsLibrary/waterMat
9. MapLibre example: add a 3D model with Babylon.js — https://maplibre.org/maplibre-gl-js/docs/examples/add-a-3d-model-with-babylonjs/
10. Popov72/OceanDemo — https://github.com/Popov72/OceanDemo
11. Babylon.js WebGPU support — https://doc.babylonjs.com/setup/support/webGPU
12. CesiumJS LICENSE.md — https://github.com/CesiumGS/cesium/blob/main/LICENSE.md
13. Cesium ion pricing — https://cesium.com/platform/cesium-ion/pricing/
14. Cesium World Bathymetry — https://cesium.com/platform/cesium-ion/content/cesium-world-bathymetry/
15. CesiumJS `Globe` reference — https://cesium.com/learn/cesiumjs/ref-doc/Globe.html
16. CesiumJS `Material` reference — https://cesium.com/learn/cesiumjs/ref-doc/Material.html
17. CesiumJS `CesiumTerrainProvider` reference — https://cesium.com/learn/cesiumjs/ref-doc/CesiumTerrainProvider.html
18. Cesium Sandcastle gallery source (`3d-models`, `clamp-model-to-ground`) — https://github.com/CesiumGS/cesium/tree/main/packages/sandcastle/gallery
19. deck.gl `ScenegraphLayer` — https://deck.gl/docs/api-reference/mesh-layers/scenegraph-layer
20. deck.gl `TerrainLayer` — https://deck.gl/docs/api-reference/geo-layers/terrain-layer
21. deck.gl LICENSE — https://github.com/visgl/deck.gl/blob/master/LICENSE
22. CZML Guide — https://github.com/AnalyticalGraphicsInc/czml-writer/wiki/CZML-Guide
23. CesiumJS `CzmlDataSource` reference — https://cesium.com/learn/cesiumjs/ref-doc/CzmlDataSource.html
24. MapLibre GL JS LICENSE (BSD-3-Clause) — https://github.com/maplibre/maplibre-gl-js/blob/main/LICENSE.txt
25. MapLibre example: 3D terrain — https://maplibre.org/maplibre-gl-js/docs/examples/3d-terrain/
26. MapLibre style spec: sources (`raster-dem` encodings) — https://maplibre.org/maplibre-style-spec/sources/
27. MapLibre example: 3D Tiles, objects and models using Three.js — https://maplibre.org/maplibre-gl-js/docs/examples/add-3d-tiles-3d-objects-and-models-using-threejs/
28. MapLibre example: 3D terrain from quantized-mesh tiles — https://maplibre.org/maplibre-gl-js/docs/examples/add-3d-terrain-from-quantized-mesh-tiles/
29. Unity 6.3 manual: render pipeline feature comparison — https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/choose-a-render-pipeline/feature-comparison
30. Cesium for Unity: supported platforms — https://cesium.com/learn/cesium-unity/ref-doc/supported-platforms.html
31. Unity pricing updates — https://unity.com/products/pricing-updates
32. Unity 6 manual: Web networking — https://docs.unity.com/en-us/engine/6000.0/manual/platform-specific/webgl/develop/networking
33. Unity manual: call Unity C# functions from JavaScript — https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/webgl/develop/interactingwithbrowserscripting/web-interacting-browser-unity-to-js
34. three.js `InstancedMesh` docs — https://threejs.org/docs/pages/InstancedMesh.html
35. deck.gl performance guide — https://deck.gl/docs/developer-guide/performance
36. MDN: WebSocket — https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
37. MDN: Using server-sent events — https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
38. Babylon.js thin instances — https://doc.babylonjs.com/features/featuresDeepDive/mesh/copies/thinInstances
39. deck.gl `TripsLayer` — https://deck.gl/docs/api-reference/geo-layers/trips-layer
40. three.js examples folder (r187) — https://github.com/mrdoob/three.js/tree/dev/examples
41. CesiumJS API reference index — https://cesium.com/learn/cesiumjs/ref-doc/
42. Cesium blog: Cesium World Bathymetry in CesiumJS — https://cesium.com/blog/2024/01/29/cesium-world-bathymetry-in-cesiumjs/
43. CesiumJS offline guide — https://github.com/CesiumGS/cesium/blob/main/Documentation/OfflineGuide/README.md
44. Unity 6 manual: Web browser compatibility — https://docs.unity.com/en-us/engine/6000.0/manual/platform-specific/webgl/intro/browsercompatibility
45. Unity 6 manual: Web technical overview — https://docs.unity.com/en-us/engine/6000.0/manual/platform-specific/webgl/intro/technical-overview
46. Unity Learn: Getting started with Unity Web — https://learn.unity.com/tutorial/getting-started-with-unity-web
47. deck.gl example: TripsLayer — https://deck.gl/examples/trips-layer
48. deck.gl example: ScenegraphLayer — https://deck.gl/examples/scenegraph-layer
49. EMODnet Bathymetry — https://emodnet.ec.europa.eu/en/bathymetry ; DTM 2024 release — https://emodnet.ec.europa.eu/en/emodnet-bathymetry-dtm-2024-release
50. EMODnet ERDDAP `bathymetry_dtm_2024` — https://erddap.emodnet.eu/erddap/griddap/bathymetry_dtm_2024.html
51. EMODnet catalogue record, DTM 2024 tile E1 — https://emodnet.ec.europa.eu/geonetwork/srv/api/records/034e7908-31a2-4f51-8a90-b40593930551
52. GEBCO gridded bathymetry data — https://www.gebco.net/data-products/gridded-bathymetry-data
53. OSM land polygons — https://osmdata.openstreetmap.de/data/land-polygons.html
54. Copernicus DEM collection description — https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM
55. EOX Sentinel-2 cloudless licence — https://cloudless.eox.at/documentation/license
56. Poly Haven licence — https://polyhaven.com/license
57. Khronos glTF — https://www.khronos.org/gltf/
58. Cesium Sandcastle (gallery IDs from `packages/sandcastle/gallery`; `?id=` routing in `packages/sandcastle/src/Gallery/loadFromUrl.ts`) — https://sandcastle.cesium.com/ ; https://github.com/CesiumGS/cesium/tree/main/packages/sandcastle
59. Unity Play — https://play.unity.com/en
60. deck.gl: using with MapLibre — https://deck.gl/docs/developer-guide/base-maps/using-with-maplibre
