# Can we have Google Earth at the site? Globe options for EarthLight

Research slice 01 for the "Google Earth at the site" project (3D globe, "zoom in on me" button, hit list of cool places, geo-located member vacation comments with location hidden by default).

- Researched: night of 14 to 15 Dec 2026, by Claude, for Michael.
- Nothing was built. This is research only.
- Prices are in US dollars unless marked CAD. Every fact has its source. Pages were read on 15 Dec 2026 unless another date is given.
- **(UNCERTAIN)** marks anything I could not confirm from a primary source, or a number I estimated.
- Note: the web search budget for this session ran out near the end, so a few items (Esri free-tier commercial terms, EOX commercial price, exact Mapterhorn low-zoom file sizes) are marked for a follow-up check.

---

## 1. The direct answer: can we have Google Earth at the site?

**No, not Google Earth itself. Yes, something that looks very close to it, from Google, if we pay and accept Google's rules.**

1. **Google Earth (the product) cannot be embedded.** Google's own brand guidelines say: "Google Earth may not be embedded online or in apps", and "Google Earth content may not be used for any commercial or promotional purposes." Static exported images are allowed only for non-commercial uses like news, blogs or education, with attribution kept close to the image.
   Source: https://about.google/brand-resource-center/products-and-services/geo-guidelines/
2. **The old Google Earth API and browser plug-in are gone.** Google announced in Dec 2014 that the Earth API would be turned off on 12 Dec 2015, because browsers dropped the NPAPI plug-in system it relied on.
   Sources: https://www.androidcentral.com/google-retire-earth-api-december-2015 , https://venturebeat.com/business/google-earth-api-will-be-retired-on-december-12-2015 , https://wptavern.com/google-earth-api-to-retire-december-12th-2015
3. **Google Earth Studio is not a way in either.** It makes videos, needs a Google account, runs in Chrome only, and the FAQ says: "We currently do not offer a license to use Google Earth imagery for commercial applications."
   Sources: https://www.google.com/earth/studio/faq/ , https://earth.google.com/studio/docs/attribution/
4. **What Google does sell is "Google Earth-like" 3D through Google Maps Platform**, in two forms:
   - **3D Maps in the Maps JavaScript API** (the `<gmp-map-3d>` web component). It became Generally Available on 30 Oct 2025. It shows photorealistic 3D cities and terrain, with markers, polygons and polylines. Billed under the "Immersive Maps" SKU (Pro category).
     Sources: https://mapsplatform.google.com/resources/blog/build-immersive-real-world-map-experiences-3d-maps-now-generally-available-for-web/ , https://developers.google.com/maps/documentation/javascript/3d/overview , https://developers.google.com/maps/billing-and-pricing/sku-details/maps
   - **Photorealistic 3D Tiles from the Map Tiles API**, which we would draw ourselves with CesiumJS or deck.gl. Billed under the "Photorealistic 3D Tiles" SKU (Enterprise category).
     Sources: https://developers.google.com/maps/documentation/tile/3d-tiles , https://developers.google.com/maps/documentation/tile/use-renderer
5. **A plain link out is fine and free.** We can put an "Open this place in Google Earth" link on any spot. That sends the visitor to earth.google.com in a new tab; nothing is embedded. (I found no rule against a plain hyperlink. **(UNCERTAIN)** only in the sense that I did not find a Google page that says so in words.)

**Bottom line:** the Google route gives the best-looking cities (Google says about 2,500 cities in about 50 countries, https://mapsplatform.google.com/maps-products/3d-maps/), but it costs money above a small free amount, it sends every viewer's IP address and view to Google in the US system, it forbids caching, and (for a Canadian account) it forbids mixing with any non-Google map on the same screen. That last rule clashes with Street View alternatives and with OpenStreetMap layers.

---

## 2. Google in detail (the facts that matter)

### 2.1 Prices after the March 2025 change

On 1 Mar 2025 Google replaced the old US$200 monthly credit with a free monthly cap per SKU: about 10,000 events for Essentials SKUs, 5,000 for Pro, 1,000 for Enterprise. Volume discounts now go up to 5,000,000+ events.
Sources: https://developers.google.com/maps/billing-and-pricing/march-2025 , https://developers.google.com/maps/billing-and-pricing/faq

| SKU | Category | Free each month | First paid tier (per 1,000) | Source |
|---|---|---|---|---|
| Photorealistic 3D Tiles (Map Tiles API) | Enterprise | 1,000 | $6.00 (to 100,000), then $5.10, $4.20, $3.30, $2.40 | https://developers.google.com/maps/billing-and-pricing/pricing |
| Immersive Maps (3D Maps in Maps JS) | Pro | 5,000 | $7.00 **(UNCERTAIN: read from the pricing page via a summary tool; check the pricing calculator)** | https://developers.google.com/maps/billing-and-pricing/pricing |
| 2D Map Tiles | Essentials | 100,000 | $0.60 | same |
| Dynamic Maps (2D Maps JS) | Essentials | 10,000 | $7.00 | same |

**What counts as one billable event:**
- Photorealistic 3D Tiles: only the **root tileset request** is billed. One root request gives a session token good for **up to 3 hours** of tile loading. Limit: 10,000 root requests per day per project.
  Source: https://developers.google.com/maps/documentation/tile/usage-and-billing
- 3D Maps in Maps JS: one **map load** of a 3D map.
  Source: https://developers.google.com/maps/billing-and-pricing/sku-details/maps
- Billing must be switched on (a credit card) for real use. There is a "Maps Demo Key" with no credit card, but it has a daily limit and is meant for prototyping, and it lists a limited set of products.
  Sources: https://developers.google.com/maps/documentation/tile/usage-and-billing , https://mapsplatform.google.com/maps-demo-key/

### 2.2 Coverage

- Photorealistic 3D meshes exist only in "selected metropolitan areas". Outside those, 3D Maps shows 2D satellite imagery draped on 3D terrain.
  Source: https://developers.google.com/maps/documentation/javascript/3d/overview
- Canada: Google's Immersive View launched in Montreal, Calgary, Toronto, Ottawa and Edmonton (CTV, 2024). Vancouver coverage for 3D Tiles is likely but **(UNCERTAIN)**; check https://developers.google.com/maps/documentation/javascript/3d/coverage
  Source: https://toronto.ctvnews.ca/five-canadian-cities-can-now-be-seen-virtually-on-google-maps-1.6961868

### 2.3 Terms traps (Canadian account, standard terms)

From the Google Maps Platform Terms of Service, section 3.2.3 (page says last modified 26 Aug 2026), https://cloud.google.com/maps-platform/terms :

1. **No scraping**: no pre-fetching, storing, re-hosting or bulk download of tiles.
2. **No caching** except where the Service Specific Terms allow it. For Map Tiles the docs say we must respect the `Cache-Control` headers Google sends, and nothing more.
   Source: https://developers.google.com/maps/documentation/tile/policies
3. **No creating content from Google content**: for example no tracing buildings, no 3D models from Google imagery, and no use to train AI models.
4. **No re-creating Google products**: our product must have "substantial, independent value" beyond Google's. A magazine with member stories should pass, but a page that is mostly "our Google Earth" is a grey area. **(UNCERTAIN, judgment call.)**
5. **No use with non-Google maps**: "Customer will not use the Google Maps Core Services with or near a non-Google Map", for example no Street View and a non-Google map on the same screen. This blocks putting Google 3D Tiles and an OpenStreetMap/MapLibre layer, Mapillary or Panoramax side by side.
6. **Our own terms of service must say** that the site uses Google Maps features and that their use is subject to the Google Maps End User Additional Terms (https://maps.google.com/help/terms_maps/) and the Google Privacy Policy (https://policies.google.com/privacy). Section 3.2.2(a), same page.
7. **Attribution and logo**: for 3D Tiles we must collect the copyright strings from the tiles and show them in a line, usually along the bottom. The Google Maps logo must show (16 to 19 dp high) and must not be covered by any other logo (for example the Cesium logo).
   Source: https://developers.google.com/maps/documentation/tile/policies
8. **Third-party renderers are allowed.** Google names CesiumJS (1.91+), deck.gl, Cesium for Unreal and Cesium for Unity. In CesiumJS we must set `showCreditsOnScreen: true`. three.js renderers are not on Google's list.
   Sources: https://developers.google.com/maps/documentation/tile/use-renderer , https://developers.google.com/maps/documentation/tile/3d-tiles
9. **Promotional videos** made from tiles are limited to 30 seconds and cannot include Street View.
   Source: https://developers.google.com/maps/documentation/tile/policies

### 2.4 EEA terms versus Canada

Since 8 Jul 2025, accounts with an EEA billing address get separate "EEA Terms" (after a German competition case). Those remove three rules: "No re-creating Google products", "No use with non-Google maps", and "No use in embedded vehicle systems". **A Canadian billing account does not get the EEA terms**, so all the rules in 2.3 apply to EarthLight.
Sources: https://developers.google.com/maps/comms/eea/faq , https://cloud.google.com/archive/terms/maps-platform/eea-20250714

### 2.5 API key safety

Google advises one key per use, with both an **application restriction** (for a website: HTTP referrer, for example `https://earthlight.ca/*`) and an **API restriction** (only the Map Tiles API, or only Maps JS). Never share a key between browser and server.
Source: https://developers.google.com/maps/api-key-best-practices
Note: a browser key is always visible to anyone who opens the page source. Referrer restriction can be faked by scripts outside a browser, so a **daily quota cap in Google Cloud Console plus a budget alert** is the real protection. **(UNCERTAIN on exact quota menu names; standard Cloud Console practice.)** This fits Michael's rule that keys never appear in chat: the key would live in the server's settings and be injected into the page.

---

## 3. The alternatives

### 3.1 Globe engines (the code that draws the Earth)

| Engine | Licence | Notes | Source |
|---|---|---|---|
| **CesiumJS** | Apache 2.0, free for commercial use | Full 3D globe, terrain, 3D Tiles, Gaussian splats (KHR_gaussian_splatting since CesiumJS 1.139, Mar 2026). Default setup pulls Bing imagery and terrain from Cesium ion, but it can run with no ion at all if we point it at our own tiles. Cesium was bought by Bentley Systems on 6 Sep 2024. | https://github.com/CesiumGS/cesium , https://community.cesium.com/t/is-it-possible-to-use-cesiumjs-without-cesiumion/13587 , https://www.bentley.com/news/bentley-systems-acquires-3d-geospatial-company-cesium/ , https://radiancefields.com/cesium-brings-khr_gaussian_splatting-support-to-cesiumjs-and-unreal-engine |
| **MapLibre GL JS** | BSD (open fork of Mapbox GL v1) **(licence from memory, check repo)** | Globe view arrived in version 5.0 (announced Jan 2025). Vector tiles, terrain, 3D building extrusion, atmosphere. Very light. Same API style as Mapbox. | https://maplibre.org/news/2025-01-05-maplibre-newsletter-december-2024/ , https://maplibre.org/maplibre-gl-js/docs/examples/display-a-globe-with-a-vector-map/ |
| **deck.gl** | Open source (OpenJS Foundation; MIT) | `GlobeView` is marked **experimental**: poor precision above zoom 12, tile layers experimental. Good for data layers on top of MapLibre or Google. | https://deck.gl/docs/api-reference/core/globe-view , https://deck.gl/docs/developer-guide/base-maps/using-with-3d-tiles |
| **globe.gl / three-globe** | MIT | A pretty, simple data globe (points, arcs, labels, HTML markers). Can use slippy-map tiles. No real streets or 3D buildings. Good for a "hit list" splash page. | https://github.com/vasturiano/globe.gl , https://npmjs.com/package/three-globe |
| **NASA Web WorldWind** | NASA Open Source | Project **suspended 3 May 2019**; community fork WorldWindJS exists. Not recommended. | https://worldwind.arc.nasa.gov/news/2019-08-21-project-update , https://github.com/emxsys/worldwindjs |
| **iTowns** | Dual CeCILL-B and MIT | three.js based, from French IGN. Globe and planar views, 3D Tiles, vector tiles. Smaller community. | https://github.com/iTowns/itowns , https://www.osgeo.org/projects/itowns/ |
| **OpenGlobus** | MIT | TypeScript globe "from planet to bee", tiles, vectors, 3D objects. Small project. | https://npmjs.com/package/@openglobus/og , https://openglobus.github.io/docs |

### 3.2 Hosted data services (who serves the pictures)

**Cesium ion** (US, owned by Bentley)
- Plans: Community free; Commercial $149/month (individual); Premium $499/month; custom above. Global imagery sessions per month: 1,000 / 5,000 / 10,000. Streaming: 15 / 150 / 500 GB.
- Community is for "personal and non-commercial use", and a paid plan is needed if the company has over $50K yearly revenue or has raised over $50K. EarthLight sells memberships, so I expect we need Commercial. **(UNCERTAIN: ask Cesium sales.)**
  Sources: https://cesium.com/platform/cesium-ion/pricing/ , https://community.cesium.com/t/terrain-data-if-the-monthly-data-usage-is-within-the-free-range-can-i-still-use-it-for-free-for-commercial-purposes/28585
- Bing imagery: Microsoft ended Bing Maps for most users on 30 Jun 2025. Cesium keeps enterprise access until at most 30 Jun 2028 but plans to remove it before then. Since 2 Oct 2025 ion offers Google Maps 2D Tiles (satellite, roadmap) inside the same "Global Imagery" quota, with no Google key needed. Google content through ion carries Google's rules (no caching, no use with non-Google maps, Google logo). The Cesium content guide says Bing access is guaranteed "through September 2026", which disagrees with the 2028 forum statement. **(UNCERTAIN.)**
  Sources: https://community.cesium.com/t/bing-maps-end-of-life-timeline-in-cesium-ion/40002 , https://cesium.com/blog/2025/10/02/introducing-google-maps-2d-tiles/ , https://cesium.com/legal/terms-for-google/ (dated 20 Aug 2025) , https://cesium.com/learn/ion/content-usage-and-attribution-guide/
- Cesium OSM Buildings: built from OpenStreetMap, so ODbL applies to the data; but streaming it from ion falls under ion terms.
  Sources: https://cesium.com/legal/third-party-terms/ , https://cesium.com/platform/cesium-ion/content/cesium-osm-buildings/

**Mapbox** (US)
- 50,000 web map loads free per month, then $5.00 per 1,000 (50k to 100k), $4.00 (to 200k). A load includes unlimited vector and raster tiles, so satellite is included.
  Source: https://www.mapbox.com/pricing
- Mapbox GL JS v2 and later is **not open source** (proprietary licence since Dec 2020) and may only be used with a Mapbox account.
  Sources: https://wptavern.com/mapbox-gl-js-is-no-longer-open-source , https://www.mapbox.com/legal/tos

**MapTiler** (Swiss company)
- Free plan: 5,000 map sessions and 100,000 requests a month, **non-commercial only**. Flex: $30/month for 25,000 sessions plus pay-as-you-go. Server location not stated on the pricing page. **(UNCERTAIN where data is served from.)**
  Source: https://www.maptiler.com/cloud/pricing/

**Stadia Maps** (US/Estonia **(UNCERTAIN)**)
- Free 200,000 credits, **no commercial use**. Starter $20 (1M credits), Standard $80 (7.5M), Professional $250 (25M). Satellite ("Alidade Satellite") only from Standard up, at 4 credits per tile. Works with MapLibre globe.
  Sources: https://stadiamaps.com/pricing/ , https://docs.stadiamaps.com/tutorials/3d-globe-view-with-maplibre-gl-js/

**Esri / ArcGIS Location Platform** (US)
- Basemap tiles: 2,000,000 free per month, then $0.15 per 1,000 tiles. Or session pricing: 1,000 free sessions, then $4 per 1,000. Elevation 50K free points.
  Source: https://location.arcgis.com/pricing/
- World Imagery: older developer terms allowed free use only for apps not earning revenue and under 1M tiles a month. Whether the current free tier allows a paid-membership site is **(UNCERTAIN; read the ArcGIS Location Platform Agreement)**. No bulk harvesting or redistribution of tiles.
  Sources: https://developers.arcgis.com/documentation/terms-of-use/ , https://wiki.openstreetmap.org/wiki/Esri , https://location.arcgis.com/help/terms-of-use/

**OpenFreeMap** (one developer, Zsolt Ero)
- Public instance: free, no registration, no API key, **no cookies**, no user database, commercial use allowed, no view limits. No SLA. Attribution: "OpenFreeMap © OpenMapTiles Data from OpenStreetMap". Styles include Liberty (with 3D buildings) and Fiord3D. Fully open source, so we can self-host the same thing (the project suggests about 300 GB SSD).
  Sources: https://openfreemap.org , https://github.com/hyperknot/openfreemap
- Server country not stated. **(UNCERTAIN.)**

**OpenStreetMap's own tile server (tile.openstreetmap.org)**
- Not for us at scale. "Offline use is not permitted", no bulk download, a clear User-Agent and Referer are required, and "access may be withdrawn at any point". No SLA.
  Source: https://operations.osmfoundation.org/policies/tiles/

### 3.3 Imagery (the pictures on the globe)

| Source | Licence | Resolution / notes | Source URL |
|---|---|---|---|
| NASA Blue Marble Next Generation | Free, commercial use allowed, credit "NASA" (Visible Earth asks for a link too) | 500 m per pixel, monthly composites of 2004. Downloadable, so we can host it ourselves. Looks like the classic "Earth from space". | https://earthobservatory.nasa.gov/ImageUse , https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/ , https://www.visibleearth.nasa.gov/image-use-policy |
| NASA GIBS | NASA data is generally CC0 unless marked; an acknowledgement is requested | Daily global imagery (MODIS/VIIRS about 250 m), served by NASA as WMTS. Good for "today's clouds" layers. The Earthdata pages blocked my reader (HTTP 403), so the details are from search snippets. **(Partly UNCERTAIN.)** | https://www.earthdata.nasa.gov/gibs , https://data.nasa.gov/dataset/gibs-web-map-tile-service-wmts |
| EOX Sentinel-2 cloudless | **2016 edition: CC BY 4.0** (commercial OK). **2018 onward (2018 to 2024): CC BY-NC-SA 4.0**, so not for a commercial site without EOX's paid "Commercial Attribution-RestrictedUse" licence. | About 10 m. Attribution text set by EOX. The price of the commercial licence was not found **(UNCERTAIN)**. | https://cloudless.eox.at/documentation/license , https://eox.at/2017/08/sentinel-2-global-cloudless-mosaic , https://eox.at/2025/03/sentinel-2-cloudless-2024/ |
| Esri World Imagery | Esri terms (see 3.2) | Sub-metre in many cities. | https://goto.arcgis.com/maps/World_Imagery |
| Google 2D satellite (Map Tiles API or via Cesium ion) | Google terms (no caching, no mixing) | High resolution. 2D Tiles free cap 100,000 a month. | https://developers.google.com/maps/billing-and-pricing/pricing |
| Natural Resources Canada basemaps (CBMT etc.) | Open Government Licence Canada, free | Canada only. Transportation basemap as raster and vector tiles, hillshade; HRDEM high-resolution elevation as WMTS. A Canadian, Canada-hosted source. | https://natural-resources.canada.ca/science-data/data-analysis/geospatial-data-tools-services/basemaps-canada , https://open.canada.ca/data/en/dataset/957782bf-847c-4644-a757-e383c0057995 |

### 3.4 Map data, buildings and terrain we could host ourselves

- **Protomaps basemap (PMTiles)**: the whole planet, zoom 0 to 15, is "roughly 120 gigabytes" in one file, ODbL (OpenStreetMap attribution required). Daily builds. Each extra zoom level about doubles the size, so a lower max zoom is much smaller. Region cut-outs with `pmtiles extract`.
  Sources: https://docs.protomaps.com/basemaps/downloads , https://docs.protomaps.com/guide/getting-started
- **PMTiles needs no tile server**: the browser reads parts of the file with HTTP range requests from any static host or bucket. Or serve with Caddy, nginx or `go-pmtiles serve`.
  Source: https://docs.protomaps.com/deploy/
- **VersaTiles** (German open project): free OSM vector tiles, downloadable, self-hostable.
  Source: https://docs.versatiles.org/ , https://versatiles.org/overview.html
- **3D buildings**: OpenStreetMap heights (via OpenFreeMap/OpenMapTiles styles) or **Overture Maps buildings** (over 2.3 billion footprints, ODbL plus CDLA Permissive 2.0, available as PMTiles and GeoParquet). These give boxy extruded buildings, not photoreal ones.
  Source: https://docs.overturemaps.org/guides/buildings
- **Terrain: Mapterhorn** (open project, announced 2 Sep 2025): terrain in "terrarium" encoding, which MapLibre reads, distributed as PMTiles. Built from Copernicus DEM and national datasets. The full planet set is reported as about 2.6 TiB, far too big for us. A low-zoom extract (for a globe) would be small, but I could not confirm the size. **(UNCERTAIN.)** Public file: https://download.mapterhorn.com/planet.pmtiles
  Sources: https://protomaps.com/blog/mapterhorn-terrain/ , https://source.coop/mapterhorn/mapterhorn , https://nlnet.nl/project/Mapterhorn/

### 3.5 Neighbouring topics (short)

- **Street-level photos without Google**:
  - **Mapillary**: owned by Meta since 2020; images CC BY-SA; MapillaryJS viewer is MIT; data goes to Meta. https://help.mapillary.com/hc/en-us/articles/115001770409 , https://github.com/mapillary/mapillary-js , https://mapillary.com/legal
  - **Panoramax**: fully open source, federated "self-hosted Street View" started in France; anyone can run an instance; images under open licences such as Licence Ouverte 2.0. A Canadian instance on our own server is possible later. https://wiki.openstreetmap.org/wiki/Panoramax , https://docs.panoramax.fr/federated-catalog/
  - Either one on the same screen as Google content would break Google's "no use with non-Google maps" rule.
- **3D Gaussian splatting of places**: since early 2026 there is a Khronos glTF standard (`KHR_gaussian_splatting`), and CesiumJS 1.139 (Mar 2026) renders splat tilesets on the globe, with level of detail since Apr 2026. A member could later upload a phone video of a place and we could turn it into a splat on the globe. That needs GPU processing, which our VPS lacks (an outside or paid job). Sources: https://cesium.com/blog/2026/04/27/3d-gaussian-splats-lod/ , https://www.ogc.org/blog-article/ogc-khronos-and-geospatial-leaders-add-3d-gaussian-splats-to-the-gltf-asset-standard/ , https://architosh.com/2026/02/the-khronos-group-announces-gltf-gaussian-splatting-standard/

---

## 4. Comparison table

**How the cost figures were worked out.** One "view" = one visitor opening the globe page once. For Google 3D Tiles that is one root request (good for 3 hours). For Maps JS and Mapbox it is one map load. For tile-counted services I assume **about 100 tiles per view (UNCERTAIN estimate; real use could be 30 to 300)**. Costs are per month, USD, list price, before tax.

| Option | Look | 3D buildings? | 1k views | 10k views | 100k views | Terms traps | Where the data goes |
|---|---|---|---|---|---|---|---|
| **A. Google 3D Maps (`gmp-map-3d`)** | Closest to Google Earth. Photoreal cities, satellite elsewhere | Yes, photoreal in about 2,500 cities | $0 (5k free) | about $35 | about $665 **(price UNCERTAIN, see 2.1)** | No caching; no non-Google maps near it; our terms must cite Google's terms and privacy policy; Google logo; key and card needed | Every view goes from visitor's browser to Google (IP, page URL, area viewed) |
| **B. Google Photorealistic 3D Tiles in CesiumJS** | Same imagery, our own controls | Yes, photoreal | $0 (1k free) | about $54 | about $594 | Same as A, plus show all tile credits and the Google logo, not covered by Cesium's | Visitor to Google (tiles); CesiumJS code can be served by us |
| **C. CesiumJS + Cesium ion (World Terrain, OSM Buildings, Google 2D via ion)** | Good 3D globe, satellite, grey/white boxy buildings | Yes, simple boxes | $149 (Commercial) | $499 (Premium, 10k sessions) **(UNCERTAIN: depends on how sessions are counted)** | Custom quote | Free tier non-commercial; Google content via ion carries Google's rules; Bing ends by 2028 | Visitor to Cesium ion (US) and, for imagery, Google or Microsoft |
| **D. MapLibre globe + OpenFreeMap (public)** | Clean modern map on a globe, no photos | Yes, extruded boxes (Liberty style) | $0 | $0 | $0 | No SLA; one-person project; OSM attribution | Visitor to OpenFreeMap servers (country unknown); no cookies, no key |
| **E. MapLibre globe + self-hosted PMTiles + NASA Blue Marble + Sentinel-2 2016 + Mapterhorn terrain extract** | Map plus "Earth from space" look; real satellite only at medium detail | Yes, extruded boxes (OSM/Overture heights) | about CA$0 to CA$21 extra for disk (see section 6) | same | same (OVH traffic is unlimited) | ODbL and NASA/EOX credits on screen; EOX years after 2016 are non-commercial | **Stays on our server in Beauharnois, Canada** |
| **F. Mapbox GL JS (globe, Standard style, satellite)** | Polished, has satellite and 3D landmarks | Yes (Standard style) **(UNCERTAIN on landmark coverage)** | $0 | $0 | about $250 | Proprietary SDK; Mapbox account required | Visitor to Mapbox (US); SDK sends telemetry **(UNCERTAIN, check settings)** |
| **G. MapTiler Cloud (MapLibre or Cesium)** | Good maps, satellite, terrain | Yes | $30 (Flex; free is non-commercial) | $30 | Flex plus overage **(UNCERTAIN amount)** | Free plan non-commercial | Visitor to MapTiler (Swiss company; server country not stated) |
| **H. Stadia Maps + MapLibre globe** | Good maps; satellite on Standard plan | Extruded only | $80 (Standard, for satellite) | $80 | about $250 or more **(estimate)** | Free plan non-commercial | Visitor to Stadia |
| **I. Esri basemaps (MapLibre or CesiumJS)** | Strong satellite imagery | Some 3D layers exist **(UNCERTAIN)** | $0 (2M tiles free) | $0 (about 1M tiles) | about $1,200 by tiles, or about $396 by sessions | Commercial use on free tier unclear; no tile harvesting | Visitor to Esri (US) |
| **J. globe.gl with a NASA Blue Marble texture we host** | Simple, pretty "from space" globe; no street detail | No | $0 | $0 | $0 | NASA credit | Stays on our server |

Sources for the table: all prices and terms are from the pages cited in sections 2 and 3.

---

## 5. Privacy note: what each option sends to whom when a visitor views the globe

**The general rule.** Whenever map tiles come from a third party, the visitor's own browser asks that company for each tile. Each request carries the visitor's **IP address**, their **browser details (User-Agent)**, usually the **page address they are on (Referer)**, and the **tile coordinates**, which reveal exactly which part of the world they are looking at. When someone presses "zoom in on me", the high-zoom tiles they then download reveal roughly **where that person is** to the tile company, even if EarthLight never stores the location.

| Option | Who receives it | What they get | Notes |
|---|---|---|---|
| Google 3D Maps / 3D Tiles (A, B) | Google | IP, browser, page URL, our API key, every place viewed including "zoom to me" | Google commits to GDPR compliance in its contracts, but the data leaves Canada. Google says Maps JS v3 does not rely on cookies; embed iframes do set cookies. Our privacy policy must point to Google's. Sources: https://mapsplatform.google.com/resources/trust-center/gdpr/ , https://complianz.io/google-maps-and-gdpr-what-you-should-know/ , https://cloud.google.com/maps-platform/terms |
| Cesium ion (C) | Cesium/Bentley (US), plus Google or Microsoft for imagery | IP, browser, page URL, our ion token, places viewed | Two companies see the visit. |
| OpenFreeMap public (D) | OpenFreeMap operator | IP, browser, page URL, places viewed | No cookies, no keys, no accounts. Logging policy not stated **(UNCERTAIN)**. |
| Self-hosted (E, J) | **Only EarthLight**, in Beauharnois, Quebec | Our own server logs, which we control | Best fit for "members' data stays in Canada". Also NASA GIBS if we use live NASA layers (then NASA sees IP and area). |
| Mapbox, MapTiler, Stadia, Esri (F to I) | That company | IP, browser, page URL, key or token, places viewed | Each has its own privacy policy and data location. |
| Link-out "Open in Google Earth" | Google, only if the visitor clicks | What Google normally collects from its own users | The visitor chooses to go. |

**Steps that reduce what leaks, whichever option we pick:**
1. Send a `Referrer-Policy: strict-origin` (or `same-origin`) header so tile companies see only "earthlight.ca", never a member's page path.
2. Do "zoom in on me" in the browser only (the browser's own location prompt), round the position (for example to about 10 km) before zooming, and never send it to our server unless the member chooses to post.
3. Keep member comment locations hidden by default, as planned. When shown, show a rounded spot, not a house.
4. If any third party is used, load it only after a click ("Show the 3D globe"), and say who serves the tiles.

---

## 6. Self-hosting in Canada: what fits on our server

- **Our VPS.** OVH VPS models in Canada (CAD per month): VPS-1 40 GB disk $6.20; VPS-2 75 GB $11.64; VPS-3 100 GB $16.83; VPS-4 200 GB $32.21. All have **unlimited traffic**. Source: https://www.ovhcloud.com/en-ca/vps/compare/ and https://www.ovhcloud.com/en-ca/vps/vps-canada/ . (Our current model is in the Manual; I did not check it tonight.)
- **The planet map file (about 120 GB) does not fit on a 75 GB disk.** Three ways:
  1. **OVH Object Storage in Beauharnois**: S3-compatible, **no charge for outgoing traffic or API calls**, about $0.0095 per GB per month. That is about $1.15 a month for 120 GB **(currency of that price UNCERTAIN, probably CAD)**. The browser can read PMTiles straight from the bucket. This also matches the storage plan already chosen for Reel-Cut. Sources: https://www.ovhcloud.com/en-ca/public-cloud/object-storage/ , https://ca.ovh.com/public-cloud/storage/object-storage/
  2. A **lower max zoom** (for example zoom 0 to 12 for the world, about 15 to 20 GB **(UNCERTAIN estimate: each level about doubles)**), plus full detail for Canada and a few favourite regions.
  3. A bigger VPS (VPS-4, 200 GB).
- **Imagery we can host**: NASA Blue Marble (500 m, a few GB as tiles **(UNCERTAIN size)**) and Sentinel-2 cloudless **2016** (CC BY 4.0). Full Sentinel-2 at 10 m for the whole world is very large (hundreds of GB to TB) **(UNCERTAIN)**, so a realistic plan is Blue Marble for the world plus Sentinel-2 2016 to a medium zoom.
- **Terrain we can host**: a low-zoom Mapterhorn extract for the globe (size **UNCERTAIN**), and NRCan HRDEM for Canada if we want detail at home.
- **What must still come from a third party**: photoreal 3D cities (only Google, or ion via Google), sharp current satellite imagery at street level (Google, Esri, Mapbox, MapTiler, Stadia, or a paid EOX licence), and live daily cloud layers (NASA GIBS, unless we copy them nightly).
- **Bandwidth**: a vector globe view is probably 1 to 5 MB **(UNCERTAIN estimate)**, so 100k views is about 100 to 500 GB a month. OVH traffic is unlimited, and Object Storage egress is free. A CDN in front (for example OVH CDN or Cloudflare) would add another company in the path, so it is only worth it if the server gets slow.

---

## 7. Recommended stack, and a fallback

### Recommended: "our own Earth, in Canada", with optional Google link-out

1. **Engine: MapLibre GL JS v5 in globe mode.** Open source, light, globe and terrain and extruded buildings, easy to add our own layers (the hit list, member comment pins).
2. **Map data: Protomaps planet PMTiles, self-hosted** on OVH Object Storage (Beauharnois) or our VPS, with OpenStreetMap attribution.
3. **Imagery: NASA Blue Marble** for the "Earth from space" look at low zoom, **Sentinel-2 cloudless 2016** (CC BY) for medium zoom, both hosted by us. Optionally NRCan layers for Canada.
4. **Terrain: a low-zoom Mapterhorn extract**, hosted by us.
5. **3D buildings: extruded from OSM/Overture heights.**
6. **"Open in Google Earth" button** on every place and every unhidden member spot: a plain link to earth.google.com. Google's own beauty, zero cost, zero data shared unless the visitor clicks.
7. **"Zoom in on me"** done in the browser with rounding, as in section 5.

Why: it keeps members' data in Canada, costs only a few dollars a month at any traffic, has no keys to leak, no caps to blow, and no rules about mixing with Panoramax or other open layers later.

### Fallback (if self-hosting is too much work at first)

- Same MapLibre front end, but tiles from the **OpenFreeMap public instance** (free, no key, no cookies, commercial OK). Switch to self-hosted later by changing one style URL. Risk: no SLA, and an unknown server country.

### Optional premium layer (only if Michael wants the photoreal "wow")

- A separate **"Fly over in 3D"** page using **Google Photorealistic 3D Tiles in CesiumJS**, loaded only after a click that says "This view is served by Google". On its own page, so it never sits next to non-Google maps. Protected with a referrer-restricted key, a daily quota cap and a budget alert. At 1k flights a month it is free; at 10k it is about $54. Could also be offered to members on their own Google key, like the Gemini/Veo animation tool, or at cost plus 12%.

---

## 8. Open questions for Michael

1. **How important is the photoreal "Google Earth" look** compared with keeping visitors' views private and in Canada? (This decides whether the optional Google page exists at all.)
2. **Is a plain "Open in Google Earth" link enough** for the Google feeling?
3. **Expected traffic** to the globe page per month (1k, 10k, 100k)? This changes the Google and Cesium numbers a lot.
4. **Where to store the 120 GB map file**: OVH Object Storage (same as the Reel-Cut plan) or a bigger VPS? Or a lower-zoom world plus full-detail Canada?
5. **Should "zoom in on me" round the position**, and to what size (city, 10 km, 50 km)?
6. **Would members pay for, or bring their own key for, the 3D fly-over**, like the Gemini/Veo tool?
7. **Is EarthLight "commercial"** in the eyes of Cesium ion, MapTiler and Stadia (paid memberships)? I assume yes; that rules out their free tiers.
8. **Street-level photos later**: Panoramax (open, could run in Canada) or Mapillary (Meta)? Either one rules out mixing with Google on the same page.
9. **Do we want a live "today's clouds" layer** from NASA GIBS? It would mean NASA sees visitors' IPs when that layer is on.

---

## 9. Items to re-check in a follow-up (search budget ran out)

- Exact Immersive Maps (3D Maps JS) price per 1,000 and tier boundaries, in the Google pricing calculator.
- Esri Location Platform: is the free tier allowed for a revenue-earning site?
- EOX commercial licence price for recent Sentinel-2 cloudless years.
- Size of a zoom 0 to 8 (or 0 to 10) Mapterhorn extract, and of Blue Marble as a tile set.
- OpenFreeMap server country and log retention.
- MapLibre GL JS licence text (I believe BSD-3-Clause).

---

## Sources (all read 14 to 15 Dec 2026)

Google: https://about.google/brand-resource-center/products-and-services/geo-guidelines/ · https://www.google.com/earth/studio/faq/ · https://earth.google.com/studio/docs/attribution/ · https://www.androidcentral.com/google-retire-earth-api-december-2015 · https://venturebeat.com/business/google-earth-api-will-be-retired-on-december-12-2015 · https://wptavern.com/google-earth-api-to-retire-december-12th-2015 · https://mapsplatform.google.com/resources/blog/build-immersive-real-world-map-experiences-3d-maps-now-generally-available-for-web/ · https://developers.google.com/maps/documentation/javascript/3d/overview · https://developers.google.com/maps/documentation/javascript/usage-and-billing · https://developers.google.com/maps/billing-and-pricing/sku-details/maps · https://developers.google.com/maps/billing-and-pricing/pricing · https://developers.google.com/maps/billing-and-pricing/march-2025 · https://developers.google.com/maps/billing-and-pricing/faq · https://developers.google.com/maps/documentation/tile/usage-and-billing · https://developers.google.com/maps/documentation/tile/policies · https://developers.google.com/maps/documentation/tile/3d-tiles · https://developers.google.com/maps/documentation/tile/use-renderer · https://cloud.google.com/maps-platform/terms · https://cloud.google.com/maps-platform/terms/maps-service-terms · https://developers.google.com/maps/comms/eea/faq · https://cloud.google.com/archive/terms/maps-platform/eea-20250714 · https://developers.google.com/maps/api-key-best-practices · https://mapsplatform.google.com/maps-demo-key/ · https://mapsplatform.google.com/maps-products/3d-maps/ · https://mapsplatform.google.com/resources/trust-center/gdpr/ · https://complianz.io/google-maps-and-gdpr-what-you-should-know/ · https://toronto.ctvnews.ca/five-canadian-cities-can-now-be-seen-virtually-on-google-maps-1.6961868

Cesium: https://github.com/CesiumGS/cesium · https://cesium.com/platform/cesium-ion/pricing/ · https://community.cesium.com/t/terrain-data-if-the-monthly-data-usage-is-within-the-free-range-can-i-still-use-it-for-free-for-commercial-purposes/28585 · https://cesium.com/learn/ion/content-usage-and-attribution-guide/ · https://cesium.com/legal/terms-for-google/ · https://cesium.com/legal/third-party-terms/ · https://cesium.com/platform/cesium-ion/content/cesium-osm-buildings/ · https://community.cesium.com/t/bing-maps-end-of-life-timeline-in-cesium-ion/40002 · https://cesium.com/blog/2025/10/02/introducing-google-maps-2d-tiles/ · https://community.cesium.com/t/is-it-possible-to-use-cesiumjs-without-cesiumion/13587 · https://www.bentley.com/news/bentley-systems-acquires-3d-geospatial-company-cesium/ · https://cesium.com/blog/2026/04/27/3d-gaussian-splats-lod/ · https://radiancefields.com/cesium-brings-khr_gaussian_splatting-support-to-cesiumjs-and-unreal-engine

Other engines: https://maplibre.org/news/2025-01-05-maplibre-newsletter-december-2024/ · https://maplibre.org/maplibre-gl-js/docs/examples/display-a-globe-with-a-vector-map/ · https://deck.gl/docs/api-reference/core/globe-view · https://deck.gl/docs/developer-guide/base-maps/using-with-3d-tiles · https://github.com/vasturiano/globe.gl · https://worldwind.arc.nasa.gov/news/2019-08-21-project-update · https://github.com/emxsys/worldwindjs · https://github.com/iTowns/itowns · https://www.osgeo.org/projects/itowns/ · https://npmjs.com/package/@openglobus/og

Data and services: https://www.mapbox.com/pricing · https://wptavern.com/mapbox-gl-js-is-no-longer-open-source · https://www.maptiler.com/cloud/pricing/ · https://stadiamaps.com/pricing/ · https://docs.stadiamaps.com/tutorials/3d-globe-view-with-maplibre-gl-js/ · https://location.arcgis.com/pricing/ · https://developers.arcgis.com/documentation/terms-of-use/ · https://wiki.openstreetmap.org/wiki/Esri · https://openfreemap.org · https://github.com/hyperknot/openfreemap · https://operations.osmfoundation.org/policies/tiles/ · https://docs.protomaps.com/basemaps/downloads · https://docs.protomaps.com/deploy/ · https://protomaps.com/blog/mapterhorn-terrain/ · https://source.coop/mapterhorn/mapterhorn · https://docs.versatiles.org/ · https://docs.overturemaps.org/guides/buildings · https://cloudless.eox.at/documentation/license · https://eox.at/2017/08/sentinel-2-global-cloudless-mosaic · https://eox.at/2025/03/sentinel-2-cloudless-2024/ · https://earthobservatory.nasa.gov/ImageUse · https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/ · https://www.earthdata.nasa.gov/gibs · https://natural-resources.canada.ca/science-data/data-analysis/geospatial-data-tools-services/basemaps-canada · https://open.canada.ca/data/en/dataset/957782bf-847c-4644-a757-e383c0057995 · https://www.ovhcloud.com/en-ca/vps/compare/ · https://www.ovhcloud.com/en-ca/public-cloud/object-storage/ · https://help.mapillary.com/hc/en-us/articles/115001770409 · https://github.com/mapillary/mapillary-js · https://wiki.openstreetmap.org/wiki/Panoramax · https://docs.panoramax.fr/federated-catalog/ · https://www.ogc.org/blog-article/ogc-khronos-and-geospatial-leaders-add-3d-gaussian-splats-to-the-gltf-asset-standard/
