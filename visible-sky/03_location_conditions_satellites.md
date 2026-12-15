# Visible Sky, research slice 3: location, conditions and moving objects

Research date: 15 Dec 2026 (overnight). Research only, nothing built.
Scope: where the user is, what the sky is like there (cloud, seeing, light pollution), and what is moving across it (satellites, ISS, comets, meteors, aurora, eclipses). Some neighbouring topics are covered where they affect the design (phone compass, magnetic declination, AR mode).

Notes on method:
- About 70 distinct sources were read (web pages, docs, papers, licences). Each fact below carries its URL. Pages were read on 15 Dec 2026 unless a different date is given.
- "UNCERTAIN" marks anything that came from a search snippet only, a secondary source, or my own reasoning.
- The web search budget ran out near the end of the session. A few items (Canadian Space Weather Forecast Centre feeds, Quebec Law 25, Open-Meteo prices in dollars) could not be checked and are listed as open questions.
- This is not legal advice. Legal notes summarize public guidance.

---

## 1. Summary

1. **Location can stay in the browser.** Almost everything Visible Sky needs (star, planet, Sun and Moon positions, satellite positions, eclipses) can be computed on the user's device with open libraries: Astronomy Engine (MIT, about 1 arcminute accuracy) and satellite.js (MIT, SGP4). The server only has to publish shared files (satellite orbits, aurora map, comet list) that are the same for everyone. Then EarthLight never needs to receive the user's location at all. Sources: https://github.com/cosinekitty/astronomy , https://github.com/shashwatak/satellite-js
2. **Coarse location is enough for most of the sky.** A 10 km error is invisible for stars and planets and tiny for the Moon (the Moon's whole parallax across the Earth is only about 1 degree, https://svs.gsfc.nasa.gov/5320/). It matters for satellites: by my own arithmetic, 10 km at the ISS's ~400 km height is roughly 1.4 degrees of sky (UNCERTAIN: my calculation, not a sourced figure). Recommendation: keep about 2 decimal places (about 1 km) on the device, never send more than 1 decimal place (about 11 km) to any server. Decimal precision source: https://en.wikipedia.org/wiki/Decimal_degrees
3. **IP location is a guess, and VPNs break it.** Free databases give city-level guesses with error radii up to 1,000 km (https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/). Tor Browser also reports the time zone as UTC. iCloud Private Relay keeps the city roughly right by default (https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/). So the app should always show "Is this where you are?" and offer: use my device location, search a city, drop a pin, or type coordinates.
4. **Best Canadian conditions source is Environment and Climate Change Canada (ECCC).** Its astronomy forecasts (cloud, seeing, transparency, 84 hours) come from the same Canadian Meteorological Centre work that powers the Clear Sky Chart, and the ECCC open licence allows commercial use with attribution. Open-Meteo is simpler (one JSON API, global, CC BY 4.0 data) but its free tier is non-commercial only, which may not fit a paid members' site.
5. **Light pollution data has a licence trap.** The 2016 World Atlas (Falchi et al.) dataset is CC BY-NC 4.0 (non-commercial). NASA Black Marble VIIRS data is CC0. Whether EarthLight counts as "commercial" needs Michael's decision.
6. **Satellite data changed in 2026.** The 5-digit satellite catalogue numbers ran out around 11 July 2026, and CelesTrak dropped TLE-format queries. New work must use OMM (CSV or JSON). satellite.js supports OMM JSON. Source: https://celestrak.org/usage-policy.php
7. **Iridium flares are gone** (last first-generation satellite deorbited 27 Dec 2019). Do not build that feature. Source: https://en.wikipedia.org/wiki/Satellite_flare
8. **Law:** BC PIPA applies to EarthLight's handling inside BC; PIPEDA applies when data crosses provincial or national borders. The OPC treats GPS data and linkable IP addresses as personal information and expects express consent for sensitive data. Bill C-36 (tabled 15 June 2026) would replace PIPEDA's privacy part but was still at second reading when last checked.

---

## 2. Location design that respects privacy

### 2.1 Principles (from EarthLight's rules)
- Collect little, keep less: the server never needs the precise location.
- Members' data stays in Canada: avoid sending location to services outside Canada, or send only a rounded grid cell from the EarthLight server (so the third party sees EarthLight's IP and a coarse cell, not the user).
- No tracking: no location history, no analytics on location.

### 2.2 What is kept, where, and for how long

| Item | Where | Precision | How long | Why |
|---|---|---|---|---|
| Chosen sky location (lat, lon) | Browser `localStorage` only | 2 decimal places (about 1.1 km) | Until the user clears it or presses "Forget my location" | Lets the sky open at the right place next visit |
| Location label (for example "Kamloops, BC") | Browser `localStorage` | City name only | Same as above | Display |
| Time zone (IANA name, for example `America/Vancouver`) | Browser `localStorage` | Exact name | Same as above | Correct local times |
| Elevation (optional) | Browser `localStorage` | Nearest 10 m | Same as above | Horizon dip and refraction (minor) |
| Source of the location ("device", "search", "pin", "typed", "IP guess") | Browser `localStorage` | Label | Same as above | Lets the app warn "this is only a guess" |
| IP-based guess | EarthLight server memory, never written | City-level | Discarded after the response | First-visit suggestion only |
| Weather grid cell sent to a forecast provider | EarthLight server cache | 1 decimal place (about 11 km) | Cache only for the forecast lifetime (hours) | Forecasts are shared per cell, not per user |
| Members' saved "favourite places" (if ever offered) | EarthLight database in Canada | 1 to 2 decimal places, with user consent | Until the member deletes it or closes the account | Optional convenience; needs a clear notice |

Notes:
- Browser storage is per device. If Michael wants a member's places to follow them across devices, that becomes server-side personal information and needs consent and a deletion path (see Legal notes).
- Rounding is not anonymization. Bill C-36 says de-identified data is still personal information (https://www.dlapiper.com/en/insights/publications/2026/06/canada-tables-bill-c36-the-protecting-privacy-and-consumer-data-act). The safest position is not to receive it at all.
- Web server access logs will still hold IP addresses. That is a site-wide question (see open questions), not specific to Visible Sky.

### 2.3 How each source of location works

**A. Device location (browser Geolocation API)**
- Needs HTTPS and a user prompt. Can be restricted with `Permissions-Policy: geolocation=(self)`. https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
- `coords.accuracy` is a radius in metres at 68% confidence. https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy
- Use `enableHighAccuracy: false` and a long `maximumAge` (city-level is enough). Round immediately in the success callback before storing.
- Desktop browsers estimate position from Wi-Fi through a vendor service. Firefox now uses a Google service by default after Mozilla Location Service closed (stopped for third parties 12 June 2024, archived 31 July 2024). https://en.wikipedia.org/wiki/Mozilla_Location_Service . So a VPN does not change the device location result much, but the browser vendor does see the Wi-Fi data. Worth one line in the help text.
- iOS: if "Precise Location" is off, the site gets an approximate area (reports say about 10 square miles). https://9to5mac.com/2020/08/12/ios-14-precise-location/ , https://radar.com/blog/understanding-approximate-location-in-ios-14 . This is fine for Visible Sky.
- iOS Safari quirks: re-prompts after reloads are reported by developers; after granting twice in a short time Safari grants for 24 h, but the Permissions API reported "prompt" instead of "granted" (WebKit bug 275479, filed 14 June 2024, closed as duplicate of 293089). https://bugs.webkit.org/show_bug.cgi?id=275479 . Design rule: only ask when the user taps "Use my location", and never ask on page load.

**B. IP guess (first visit only, server-side, local database)**
- Do the lookup on the EarthLight VPS with a downloaded database, so no third party sees the visitor. Do not log the result.
- Choice of database:
  - DB-IP Lite City: CC BY 4.0, monthly, MMDB about 120 MB, needs a visible credit link "IP Geolocation by DB-IP". https://db-ip.com/db/download/ip-to-city-lite . Simplest licence.
  - MaxMind GeoLite2 City: free account and key, must delete old copies within 30 days of a new release, attribution, "internal business purposes", no redistribution, must not be used to identify households or individuals. https://www.maxmind.com/en/geolite2/eula
  - IPinfo Lite: country and ASN only, CC BY-SA 4.0, daily. https://ipinfo.io/products/free-ip-database . Useful for the mismatch check (ASN tells you if the IP belongs to a hosting or VPN company) but not for city.
- Show the result as a suggestion: "We think you are near Toronto. Is that right?"

**C. City search (offline, private)**
- GeoNames dumps (CC BY 4.0, credit required): `cities15000` about 25,000 places, `cities5000` about 50,000, `cities1000` about 130,000; each row includes coordinates, elevation, population and the IANA time zone. https://download.geonames.org/export/dump/readme.txt , https://www.geonames.org/export/
- Because each row already has a time zone, picking a city also sets the time zone with no extra lookup.
- Option 1 (most private): ship a trimmed list (name, province or country, lat, lon, tz) to the browser and search there. Size UNCERTAIN: my estimate is 1 to 2 MB before compression for cities15000; test.
- Option 2: search on the EarthLight server against the same file; queries stay in Canada and are not logged.
- Do not use the public Nominatim server for type-ahead: its policy bans autocomplete, caps at 1 request per second, requires caching and attribution (ODbL). https://operations.osmfoundation.org/policies/nominatim/
- Photon (Apache 2.0) supports search-as-you-type but the planet build needs about 95 GB disk and 64 GB RAM is recommended; the public demo has no guarantees. https://github.com/komoot/photon . Too heavy for the VPS unless a Canada-only extract is used (UNCERTAIN size).

**D. Map pin and typed coordinates**
- Pin on a map, or a box accepting `49.28, -123.12` or degrees-minutes-seconds. Round on save.
- Time zone for a pin: use the nearest GeoNames city's time zone (cheap but can be wrong near borders), or timezone-boundary-builder polygons (ODbL, follows tzdb releases, latest seen 2025c). https://github.com/evansiroky/timezone-boundary-builder . The polygon file is large (UNCERTAIN size), so a server-side lookup with no logging may be better than shipping it.
- Map tiles are another slice's question; note that third-party tile servers see the area being viewed.

### 2.4 Detecting a VPN or wrong location (mismatch signals)
None of these is proof. Use them only to decide whether to show a gentle "Your location may be off" banner.

1. **Browser time zone vs IP country/city time zone.** `Intl.DateTimeFormat().resolvedOptions().timeZone` gives the device zone. If the IP guess is in a different zone, flag. Tor Browser and Firefox's resist-fingerprinting mode report UTC, so UTC itself is a hint. https://bugzilla.mozilla.org/show_bug.cgi?id=1330890
2. **Tor exit list.** The Tor Project publishes exit IPs at https://check.torproject.org/torbulkexitlist (updated at most every 40 minutes). https://blog.torproject.org/node/1848 . If Tor: skip the IP guess entirely and go straight to "choose your place".
3. **iCloud Private Relay.** Apple publishes the ranges at https://mask-api.icloud.com/egress-ip-ranges.csv; by default these map to the user's nearby city, so the IP guess is usually fine. https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/
4. **Hosting or VPN ASN.** IPinfo Lite gives the ASN and AS domain; a datacentre ASN suggests a VPN (UNCERTAIN: no list of VPN ASNs was researched).
5. **Device location far from IP guess.** If the user does allow device location and it is hundreds of km from the IP guess, trust the device and say nothing.

### 2.5 The correction flow (screens in words)
1. First visit: the sky loads at the IP guess (or at a neutral default, such as EarthLight's home city, if the IP looks like Tor or a VPN). A bar at the top says: "Showing the sky over [Place]. Not you? Change place." The bar stays until the user confirms or changes.
2. "Change place" opens one panel with four choices, in this order: "Use my device location" (asks permission only now), "Search a town or city", "Drop a pin on the map", "Type coordinates".
3. A tick box "Remember on this device" (on by default) and a line: "Your place stays on this device. EarthLight does not store it."
4. A "Preferred place" option: the user can set "Always show my home sky" even when travelling or on a VPN, and a second "Here and now" button for one-off use.
5. A "Forget my location" link in settings that clears all stored location keys.
6. If the device time zone and the chosen place disagree, show local times for the chosen place and say so ("Times shown for Halifax, AST").

### 2.6 Phone "point at the sky" mode (neighbouring topic)
- iOS Safari needs `DeviceOrientationEvent.requestPermission()` called from a tap, over HTTPS. https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent/requestPermission_static
- Safari gives `webkitCompassHeading` (0 = north, clockwise) and `webkitCompassAccuracy` (often about plus or minus 10 degrees). Chrome Android since version 50 gives an Earth-referenced reading only through the `deviceorientationabsolute` event. https://developer.chrome.com/blog/device-orientation-changes , https://developer.mozilla.org/docs/Web/API/Window/ondeviceorientationabsolute
- The W3C spec (Candidate Recommendation Draft, 18 Nov 2026) marks `deviceorientationabsolute` "at risk", requires a magnetometer permission for absolute orientation, and suggests rounding to 0.1 degree against fingerprinting. https://www.w3.org/TR/orientation-event/
- Phones measure magnetic north. True north needs the magnetic declination for the place: NOAA's World Magnetic Model WMM2025 (released 17 Dec 2024, valid to 31 Dec 2029, public domain, JavaScript ports exist). https://www.ncei.noaa.gov/products/world-magnetic-model . Around Vancouver the declination is roughly 15 degrees east (UNCERTAIN: from memory, check with https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml). Whether iOS `webkitCompassHeading` is already corrected to true north is UNCERTAIN: test on a device.
- With 10 degrees of compass error, AR mode should be "roughly there" with a manual nudge (drag to align on the Moon or a bright planet) and a "calibrate: move the phone in a figure eight" hint.
- Orientation data never needs to leave the device.

---

## 3. Data feeds

Costs are in the provider's terms as of 15 Dec 2026. "Server-side" means the EarthLight VPS fetches once and serves a shared file, so users' IPs and locations do not reach the provider.

### 3.1 Location and places

| Provider | Content | Terms | Rate limits | Cost | Attribution | Source |
|---|---|---|---|---|---|---|
| DB-IP Lite City | IP to city (MMDB/CSV) | CC BY 4.0 | Download monthly | Free | Link "IP Geolocation by DB-IP" | https://db-ip.com/db/download/ip-to-city-lite |
| MaxMind GeoLite2 City | IP to city with accuracy radius | GeoLite EULA: internal business use, no redistribution, delete old copy within 30 days, no identifying individuals | 30 downloads/day; web service 1,000 lookups/day | Free (account and key) | "This product includes GeoLite Data created by MaxMind, available from https://www.maxmind.com" | https://www.maxmind.com/en/geolite2/eula , https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/ |
| IPinfo Lite | IP to country, continent, ASN | CC BY-SA 4.0 | Unlimited (token) | Free | Link to IPinfo | https://ipinfo.io/products/free-ip-database |
| GeoNames dumps | Places with lat, lon, elevation, population, IANA time zone | CC BY 4.0, commercial allowed | Dumps daily; web service 10,000 credits/day, 1,000/hour | Free | Credit GeoNames | https://www.geonames.org/export/ |
| Nominatim (OSMF public) | Geocoding from OSM | ODbL; usage policy | 1 request/second max; no autocomplete; must cache | Free | OSM attribution | https://operations.osmfoundation.org/policies/nominatim/ |
| Photon | Type-ahead geocoder (self-host) | Apache 2.0 (code), OSM data ODbL | Self-hosted | Hardware (planet ~95 GB disk, 64 GB RAM rec.) | OSM attribution | https://github.com/komoot/photon |
| timezone-boundary-builder | Time zone polygons | ODbL (data), MIT (code) | Download | Free | ODbL credit | https://github.com/evansiroky/timezone-boundary-builder |
| Tor exit list | Current Tor exit IPs | Public | Updated at most every 40 min | Free | None stated | https://blog.torproject.org/node/1848 |
| Apple Private Relay ranges | Relay egress IPs and their mapped city | Public | Not stated | Free | None stated | https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/ |
| NOAA WMM2025 | Magnetic declination model | Public domain | Download | Free | None required | https://www.ncei.noaa.gov/products/world-magnetic-model |

### 3.2 Conditions (cloud, seeing, light pollution)

| Provider | Content | Terms | Rate limits | Cost | Attribution | Source |
|---|---|---|---|---|---|---|
| ECCC astronomy forecasts | Cloud (hourly to 84 h), seeing (3-hourly to 84 h), transparency (hourly to 84 h), near-ground wind/temp/humidity; North America | ECCC Data Servers End-use Licence: commercial use allowed; no logos; no implied endorsement | None published | Free | "Data Source: Environment and Climate Change Canada" | https://weather.gc.ca/astro/index_e.html , https://eccc-msc.github.io/open-data/licence/readme_en/ |
| MSC GeoMet (WMS/WCS/OGC API) | Model layers (GDPS, RDPS, HRDPS), radar, 28 GOES satellite layers updated every 10 min (night microphysics, night IR) | Same ECCC licence | None published; anonymous; support best effort | Free | As above | https://eccc-msc.github.io/open-data/msc-geomet/readme_en/ , https://eccc-msc.github.io/open-data/msc-data/obs_satellite/readme_satellite_geomet_en |
| Open-Meteo API | Hourly cloud total/low/mid/high, visibility; GEM, ECMWF, etc.; up to 16 days | Free tier non-commercial only; data CC BY 4.0; Swiss law; IP logs kept 90 days | Free: 600/min, 5,000/h, 10,000/day, 300,000/month | Free (non-commercial); paid plans 1M/5M/50M+ calls per month (price not shown on page, UNCERTAIN) | Credit Open-Meteo (CC BY 4.0) | https://open-meteo.com/en/terms , https://open-meteo.com/en/pricing , https://open-meteo.com/en/docs |
| Open-Meteo self-hosted | Same, from chosen models (incl. GEM HRDPS) | Code AGPLv3 | Self-hosted | Hardware (they process 5 TB/day overall; a Canada-only GEM subset would be far smaller, UNCERTAIN) | CC BY 4.0 for data | https://github.com/open-meteo/open-meteo |
| Clear Sky Chart (cleardarksky.com) | 96-hour charts for named sites: cloud, transparency, seeing, darkness; from Allan Rahill's CMC model | Copyright Ingrid G. de Buda (Attilla Danko estate); non-admission sites may link; non-commercial sites may show chart images; app authors must ask first | n/a | Free to link | Link and credit | https://www.cleardarksky.com/csk/ , https://www.cleardarksky.com/csk/admin.html (via search snippet) |
| 7Timer! ASTRO | 3-day cloud, seeing, transparency from GFS, global | Free for non-commercial use; tell the maintainers | Not stated | Free | Credit 7Timer | https://www.7timer.info/doc.php |
| Astrospheric API | Seeing, transparency, cloud | Pro members, personal projects only; public or commercial use by email to developer@astrospheric.com | Not checked | Pro subscription (app lists CA$29.99, period UNCERTAIN) | Ask | https://www.astrospheric.com/dynamiccontent/api_info.php (page 404 on fetch; facts from search snippet, UNCERTAIN) |
| World Atlas of Artificial Night Sky Brightness (Falchi et al. 2016) | Modelled zenith sky brightness, 30 arcsec grid, from VIIRS 2014; 2.9 GB GeoTIFF | CC BY-NC 4.0 (since 13 Nov 2019) | Download | Free | Cite Falchi et al. 2016, DOI 10.5880/GFZ.1.4.2016.001 | https://b2find.eudat.eu/dataset/df8cd562-df6a-51bf-ad64-7421cf8c8623 , https://pmc.ncbi.nlm.nih.gov/articles/PMC4928945 |
| NASA Black Marble (VNP46A4) | Annual VIIRS night lights (radiance, not sky brightness) | CC0 (per lightpollutionmap.info) | Download | Free | Courtesy credit to NASA | https://www.lightpollutionmap.info/help.html |
| EOG VIIRS VNL v2.2 | Annual night lights, 15 arcsec | Reported as no copyright restrictions (UNCERTAIN, from search snippet) | Download | Free | Cite EOG | https://eogdata.mines.edu/products/vnl |
| lightpollutionmap.info | Map layers (VIIRS 2012 to 2025, sky brightness, SQM readings) | Credit "Jurij Stare, www.lightpollutionmap.info"; tiles/API need a key by email | By key | Ask | Required | https://www.lightpollutionmap.info/help.html |

Notes on conditions:
- Light pollution findings worth quoting in the app: 83% of the world's people live under light-polluted skies, and nearly 80% of North Americans cannot see the Milky Way (Falchi et al., Science Advances, 10 June 2016). https://pmc.ncbi.nlm.nih.gov/articles/PMC4928945
- Bortle scale: 9 classes, John E. Bortle, Sky & Telescope, Feb 2001. Useful as a plain label ("Bortle 4: rural/suburban edge") derived from sky brightness. https://en.wikipedia.org/wiki/Bortle_scale . The conversion from sky brightness to Bortle class is approximate; sources differ (UNCERTAIN).
- Light pollution does not change hour to hour, so a pre-computed coarse grid (for example 0.1 degree over Canada) can be a static file, looked up in the browser.
- Whether ECCC's seeing and transparency fields are on GeoMet as WMS layers or only as images on weather.gc.ca was not confirmed. Check GeoMet GetCapabilities (https://eccc-msc.github.io/open-data/msc-geomet/wms_en) and the Datamart.

### 3.3 Moving objects

| Provider | Content | Terms | Rate limits | Cost | Attribution | Source |
|---|---|---|---|---|---|---|
| CelesTrak GP data | Orbits for active satellites, groups (stations, Starlink, visual) | Free, no account; usage policy; stop on any non-200 reply; CSV preferred (JSON about 3 times larger); TLE-format queries ended July 2026 | Data updates every 2 h; download once per update; >100 MB/day risks firewall, 250 MB/day limit; blocks lift 2 h after stopping | Free | Credit CelesTrak (courtesy; no licence text found, UNCERTAIN) | https://celestrak.org/usage-policy.php , https://celestrak.org/NORAD/documentation/gp-data-formats.php |
| CelesTrak SupGP | Operator-based orbits (Starlink from SpaceX, ISS from NASA ephemeris in 6-h segments, OneWeb, Kuiper, GPS); about 10 times more accurate | As above | Daily | Free | As above | https://celestrak.org/NORAD/elements/supplemental/ |
| Space-Track.org | Official US catalogue (GP, SATCAT, decay) | Account per person; no transfer without approval, but basic SSA data (TLE/OMM, SATCAT, decay) has blanket approval to redistribute with citation | Under 30/min and 300/h; GP at most hourly at a random minute | Free | Cite Space-Track | https://www.space-track.org/documentation |
| N2YO REST API | Positions, visual passes | Key; no multiple keys; traffic logged | Visual passes 100/h, positions 1,000/h | Free | Not stated | https://www.n2yo.com/api/ |
| Heavens-Above | Pass predictions incl. Starlink launches | No API found; terms not checked | n/a | n/a | Link only | https://www.heavens-above.com/ |
| JPL Horizons API | Ephemerides for comets, asteroids, planets, spacecraft; topocentric RA/Dec, Az/El, magnitude | No published rate limit; 503 when overloaded; v1.3 (June 2025) | Not stated (be gentle; cache) | Free | Credit NASA/JPL Horizons | https://ssd-api.jpl.nasa.gov/doc/horizons.html , https://ssd.jpl.nasa.gov/horizons/manual.html |
| Minor Planet Center | MPCORB.DAT (all asteroids, daily), CometEls.txt (comet elements) | Copyright CBAT/MPC (Smithsonian, for the IAU); replication licence is "internal purposes"; terms for public display UNCERTAIN | Download | Free | Credit MPC | https://www.minorplanetcenter.net/iau/MPCORB/MPCORB.DAT , https://sbnmpc.astro.umd.edu/MPC_database/replication-info.shtml |
| NOAA SWPC | OVATION aurora nowcast (30 to 90 min), Kp observed and forecast JSON | US government data; no rate limits published | Not stated | Free | Credit NOAA SWPC | https://www.spaceweather.gov/products/aurora-30-minute-forecast , https://services.swpc.noaa.gov/json/ , https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json |
| IMO Meteor Shower Calendar 2027 | Shower dates, ZHR, Moon conditions | Copyright IMO; dates and rates are facts, write your own text and cite | n/a | Free | Cite IMO | https://www.imo.net/meteor-shower-calendar-2027/ |
| NASA eclipse site (Espenak) | Five Millennium canons of solar and lunar eclipses | Free to share with credit | n/a | Free | "Eclipse Predictions by Fred Espenak, NASA/GSFC" | https://eclipse.gsfc.nasa.gov/eclipse.html |

Notes on moving objects:
- **Satellite pipeline.** EarthLight server fetches CelesTrak CSV (OMM) for a few groups (stations, brightest/visual, latest Starlink launches) every few hours, with gzip, and publishes them as static files. The browser runs satellite.js (MIT, SGP4/SDP4, OMM JSON via `json2satrec`, `ecfToLookAngles` for azimuth/elevation, WASM bulk mode). https://shashwatak.github.io/satellite-js/docs/intro . Note: satellite.js supports OMM JSON only, so convert CSV to JSON on the server or fetch JSON.
- **6-digit catalogue numbers.** New objects since July 2026 have numbers of 100000 and up that TLE cannot hold. Store catalogue numbers as integers, not 5-character strings. https://celestrak.org/NORAD/documentation/gp-data-formats.php
- **When is a satellite visible?** It must be above the horizon, in sunlight, while the observer is in twilight or darkness. All three can be computed in the browser (satellite.js for the satellite, Astronomy Engine for the Sun). The exact twilight threshold used by others was not researched (UNCERTAIN; a common choice is the Sun below about 6 degrees).
- **ISS.** Planned operations through 2030; controlled deorbit by the SpaceX US Deorbit Vehicle around early 2031. https://www.nasa.gov/news-release/nasa-selects-international-space-station-us-deorbit-vehicle/ . Use CelesTrak SupGP for ISS (from NASA ephemeris).
- **Starlink trains.** Visible as a "string of pearls" for roughly 1 to 5 days after launch before spreading out (secondary source, UNCERTAIN). https://ts2.tech/?p=20371740 . Operational Starlinks with brightness mitigation are much fainter: a 2025 study measured Direct-to-Cell satellites at mean magnitude 5.16. https://arxiv.org/abs/2502.03651 . So show trains from recent launches only.
- **Iridium flares.** Ended: first-generation Iridium fully deorbited by 27 Dec 2019; Iridium NEXT does not flare. https://en.wikipedia.org/wiki/Satellite_flare , https://iridium.com/blog/dear-iridium-flare-flarewell
- **Comets and asteroids.** For a "what bright comet is up" list, the server can ask Horizons for a geocentric ephemeris once a day per object and publish it; topocentric correction can be done in the browser (comets are far enough that location barely matters). This keeps user locations away from JPL. Alternatively propagate MPC CometEls elements in the browser (Astronomy Engine does not include comet orbits; another library would be needed, UNCERTAIN).
- **Meteor showers 2027 (IMO, released 6 July 2026, ed. Jürgen Rendtel).** Quadrantids peak 2 to 3 Jan 2027, ZHR about 80, Moon 20% lit; Perseids peak night 11 to 12 Aug, Moon 76%; Geminids at full Moon. Favourable: Quadrantids, eta Aquariids, Southern delta Aquariids, Aurigids, Ursids. https://www.imo.net/meteor-shower-calendar-2027/ (Quadrantid and Perseid details via search snippet of the same page.)
- **Aurora.** OVATION JSON at https://services.swpc.noaa.gov/json/ovation_aurora_latest.json gives a 30 to 90 minute forecast; Kp forecast JSON gives days ahead. SWPC's website now redirects swpc.noaa.gov to spaceweather.gov (seen 15 Dec 2026), while data still lives on services.swpc.noaa.gov; SWPC changed several JSON formats on 31 March 2026 and removed old products 30 April 2026 (per search snippet of https://www.weather.gov/media/notification/pdf_2026/scn26-21_Data_Format_Changes_Impacting_SWPC_Products.pdf, UNCERTAIN). Watch for further changes. Canada's own Space Weather Forecast Centre (https://www.spaceweather.gc.ca) did not load during research.
- **Eclipses.** Astronomy Engine predicts lunar eclipses and local solar eclipse circumstances in the browser. https://github.com/cosinekitty/astronomy . Next total solar eclipse is 2 Aug 2027 (not visible from Canada, UNCERTAIN on visibility; check the NASA map). Lunar eclipses in 2027 listed as penumbral on 20 Feb, 18 July and 17 Aug. https://eclipse.gsfc.nasa.gov/eclipse.html
- **Sun and Moon.** Astronomy Engine: MIT, about 116 KB minified JS, no dependencies, about 1 arcminute accuracy, rise/set, twilight, Moon phase, eclipses, horizon coordinates. https://github.com/cosinekitty/astronomy

---

## 4. Legal notes (Canada)

1. **Which law.** PIPEDA covers private-sector organizations' commercial activities; BC, Alberta and Quebec have "substantially similar" laws, and organizations under them are generally exempt from PIPEDA for activity inside the province. But "all businesses that operate in Canada and handle personal information that crosses provincial or national borders in the course of commercial activities are subject to PIPEDA". https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/ . EarthLight in BC with a server in Quebec and members across Canada likely touches both (UNCERTAIN: this is an interpretation; ask a lawyer if it matters).
2. **Is location personal information?** OPC: GPS tracking data is personal information when it can be linked to a person, and people are "identifiable even if they are not identified at all times"; an IP address can be personal information if it can be associated with an identifiable individual. https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda-compliance-help/pipeda-interpretation-bulletins/interpretations_02/
3. **Consent.** The joint OPC, Alberta and BC guidelines on meaningful consent (in force 1 Jan 2019) expect express consent for sensitive information and clear explanation of purposes. Precise location is commonly treated as sensitive. https://www.priv.gc.ca/en/privacy-topics/collecting-personal-information/consent/gl_omc_201805/ . The browser prompt is not EarthLight's consent notice; add a one-line explanation before asking.
4. **BC PIPA.** Consent is deemed when the purpose is obvious and the person volunteers the information; purposes must be what "a reasonable person would consider appropriate"; reasonable security is required; if personal information is used to make a decision about someone it must be kept at least one year. https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 . Visible Sky makes no decisions about people, so the one-year rule should not apply to sky locations (UNCERTAIN interpretation).
5. **Browser-only storage.** If the location never leaves the device, EarthLight arguably does not "collect" it. This is the cleanest position. It is my reading, not a ruling (UNCERTAIN).
6. **Cross-border processors.** Sending coordinates (even rounded) from the user's browser straight to Open-Meteo (Switzerland, keeps IP logs 90 days) or Nominatim would disclose IP plus location to a foreign service. Routing through the EarthLight server with grid rounding avoids that. https://open-meteo.com/en/terms
7. **Coming change: Bill C-36 (Protecting Privacy and Consumer Data Act).** Tabled 15 June 2026; would replace PIPEDA Part 1, move oversight to a new Digital Safety and Data Protection Commission, add disposal rights, say de-identified data is still personal information, and allow penalties up to the greater of C$10 million or 3% of global revenue. At second reading with no committee stage when checked. https://www.dlapiper.com/en/insights/publications/2026/06/canada-tables-bill-c36-the-protecting-privacy-and-consumer-data-act , https://www.parl.ca/legisinfo/en/bill/45-1/C-36
8. **Data licences to respect:** CC BY (DB-IP, GeoNames, Open-Meteo data), CC BY-SA (IPinfo Lite: derived databases may need the same licence), ODbL (OSM, tz boundaries: share-alike for derived databases), CC BY-NC (World Atlas, 7Timer and Open-Meteo free tier are non-commercial), GeoLite EULA (no redistribution, 30-day deletion), ECCC licence (no logos, no implied endorsement). A single "Data credits" page in Visible Sky can hold all attributions.

---

## 5. Open questions for Michael

1. **Is Visible Sky "commercial"?** If it sits behind paid membership or the site has paid tiers, the free tiers of Open-Meteo and 7Timer, and the World Atlas light-pollution data (CC BY-NC), may not be allowed. Options: ECCC only (commercial OK, Canada-focused), a paid Open-Meteo plan, or self-hosting. Your call on how strict to be.
2. **Who can use it?** Public (anyone) or members only? Public use raises IP-log and load questions; members-only raises "is a saved place part of the member record?".
3. **Saved places across devices:** keep everything on the device (recommended), or offer optional synced "favourite places" stored in Canada with a delete button?
4. **Canada only or the world?** ECCC conditions cover North America. If the world, add Open-Meteo or 7Timer for elsewhere.
5. **IP database:** DB-IP Lite (simplest licence, needs a visible credit link) or MaxMind GeoLite2 (account, 30-day refresh duty)? Or skip IP guessing and open at a default place with a "Choose your place" prompt (most private)?
6. **Default place for VPN/Tor visitors:** EarthLight's home city, or a neutral "pick your place" screen?
7. **AR "point at the sky" mode:** in version 1, or later? It needs device testing on iPhone and Android and a declination model.
8. **Starlink:** show them (people ask "what was that train?") or hide by default (they clutter the sky)? A toggle is likely.
9. **Server logs:** should the web server stop logging full IPs for Visible Sky pages (or the whole site)? This is a site-wide setting.
10. **Things I could not check (search budget ran out):** Open-Meteo paid plan prices in dollars; whether Quebec's Law 25 applies because the server is in Quebec; the Canadian Space Weather Forecast Centre's data feeds and terms; whether ECCC seeing and transparency are on GeoMet as data layers; the exact size of the trimmed GeoNames file and the time zone polygon file; CelesTrak's formal licence or attribution wording.

---

## Source list (read during this research)

Location and privacy: https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API ; https://developer.mozilla.org/en-US/docs/Web/API/GeolocationCoordinates/accuracy ; https://9to5mac.com/2020/08/12/ios-14-precise-location/ ; https://radar.com/blog/understanding-approximate-location-in-ios-14 ; https://bugs.webkit.org/show_bug.cgi?id=275479 ; https://en.wikipedia.org/wiki/Mozilla_Location_Service ; https://en.wikipedia.org/wiki/Decimal_degrees ; https://www.maxmind.com/en/geolite2/eula ; https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/ ; https://db-ip.com/db/download/ip-to-city-lite ; https://ipinfo.io/products/free-ip-database ; https://www.businesswire.com/news/home/20250506409714/en ; https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/ ; https://bugzilla.mozilla.org/show_bug.cgi?id=1330890 ; https://blog.torproject.org/node/1848 ; https://www.geonames.org/export/ ; https://download.geonames.org/export/dump/readme.txt ; https://operations.osmfoundation.org/policies/nominatim/ ; https://github.com/komoot/photon ; https://github.com/evansiroky/timezone-boundary-builder

Orientation: https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent/requestPermission_static ; https://developer.chrome.com/blog/device-orientation-changes ; https://developer.mozilla.org/docs/Web/API/Window/ondeviceorientationabsolute ; https://www.w3.org/TR/orientation-event/ ; https://www.ncei.noaa.gov/products/world-magnetic-model ; https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml

Conditions: https://open-meteo.com/en/terms ; https://open-meteo.com/en/docs ; https://open-meteo.com/en/pricing ; https://github.com/open-meteo/open-meteo ; https://weather.gc.ca/astro/index_e.html ; https://www.canada.ca/en/environment-climate-change/services/weather-general-tools-resources/astronomy/seeing-forecast.html ; https://eccc-msc.github.io/open-data/licence/readme_en/ ; https://eccc-msc.github.io/open-data/msc-geomet/readme_en/ ; https://eccc-msc.github.io/open-data/msc-geomet/wms_en ; https://eccc-msc.github.io/open-data/msc-data/obs_satellite/readme_satellite_geomet_en ; https://www.cleardarksky.com/csk/ ; https://www.cleardarksky.com/csk/admin.html ; https://www.7timer.info/doc.php ; https://www.astrospheric.com/dynamiccontent/api_info.php ; https://pmc.ncbi.nlm.nih.gov/articles/PMC4928945 ; https://b2find.eudat.eu/dataset/df8cd562-df6a-51bf-ad64-7421cf8c8623 ; https://www.lightpollutionmap.info/help.html ; https://eogdata.mines.edu/products/vnl ; https://en.wikipedia.org/wiki/Bortle_scale ; https://svs.gsfc.nasa.gov/5320/

Moving objects: https://celestrak.org/usage-policy.php ; https://celestrak.org/NORAD/documentation/gp-data-formats.php ; https://celestrak.org/NORAD/elements/supplemental/ ; https://www.space-track.org/documentation ; https://github.com/shashwatak/satellite-js ; https://shashwatak.github.io/satellite-js/docs/intro ; https://www.n2yo.com/api/ ; https://www.heavens-above.com/ ; https://en.wikipedia.org/wiki/Satellite_flare ; https://iridium.com/blog/dear-iridium-flare-flarewell ; https://arxiv.org/abs/2502.03651 ; https://ts2.tech/?p=20371740 ; https://www.nasa.gov/news-release/nasa-selects-international-space-station-us-deorbit-vehicle/ ; https://ssd-api.jpl.nasa.gov/doc/horizons.html ; https://ssd.jpl.nasa.gov/horizons/manual.html ; https://sbnmpc.astro.umd.edu/MPC_database/replication-info.shtml ; https://www.spaceweather.gov/products/aurora-30-minute-forecast ; https://www.spaceweather.gov/content/data-access ; https://services.swpc.noaa.gov/json/ ; https://www.imo.net/meteor-shower-calendar-2027/ ; https://eclipse.gsfc.nasa.gov/eclipse.html ; https://github.com/cosinekitty/astronomy

Law: https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/ ; https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda-compliance-help/pipeda-interpretation-bulletins/interpretations_02/ ; https://www.priv.gc.ca/en/privacy-topics/collecting-personal-information/consent/gl_omc_201805/ ; https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 ; https://www.dlapiper.com/en/insights/publications/2026/06/canada-tables-bill-c36-the-protecting-privacy-and-consumer-data-act ; https://www.parl.ca/legisinfo/en/bill/45-1/C-36
