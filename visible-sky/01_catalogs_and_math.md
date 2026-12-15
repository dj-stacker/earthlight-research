# Visible Sky: star and sky data, and the math

Research notes, night of 14 to 15 December 2026. Research only, nothing built.
Slice: star and sky data, solar-system ephemerides, the math, image surveys, browser performance.
Status: COMPLETE for this pass. Sections 1 to 6 are the summary; the "Working notes" further down hold every raw fact with its source URL.

Legal note: the licence readings below are a careful layperson's reading of the published terms, not legal advice.

---

## 1) Summary of the best choices

1. **Do the astronomy in the member's browser with Astronomy Engine (MIT, about 116 KB minified JS).** It gives Sun, Moon, planets, sidereal time, precession and nutation, refraction, rise/set, twilight and moon phase, all within 1 arcminute of NOVAS. No server work, no licence trouble. It is stable but quiet (last release Dec 2023, last commit Jan 2025), so we should pin a version and keep a copy.
   Sources: https://github.com/cosinekitty/astronomy ; https://api.github.com/repos/cosinekitty/astronomy/releases/latest
2. **Use Skyfield (MIT) with JPL DE440s on the Mac or server only as the "truth checker"** for tests, not for live traffic. Skyfield 1.55 (7 Aug 2026). de440s.bsp is about 33 MB.
   Sources: https://pypi.org/project/skyfield/ ; https://ssd.jpl.nasa.gov/doc/de440_de441.html
3. **Stars: build our own small, tiled binary from AT-HYG v4.0 (2.5 million stars, CC BY-SA 4.0, 26 July 2026)** or from HYG v4.4 (119,614 stars) for the naked-eye tier. These are the only ready, merged, Gaia-corrected tables with a clear open licence. They carry proper names, Bayer/Flamsteed, colour, proper motion.
   Sources: https://codeberg.org/astronexus/athyg ; https://codeberg.org/astronexus/hyg
4. **Names: IAU star names (public domain per the IAU catalog page).** Constellation lines: Stellarium "western" sky culture (data CC BY-SA). Boundaries: Delporte 1930 via VizieR VI/49. Deep sky: OpenNGC (CC BY-SA 4.0).
5. **Deep "real" zoom: HiPS image tiles.** For commercial-safe use prefer Pan-STARRS DR1 (about three quarters of the sky, north of dec -30) and SDSS (36% of sky, CC BY). DSS2 colour is the only full-sky optical survey but its pixels are non-commercial (CC BY-NC-SA 4.0). Mellinger's beautiful all-sky photo is non-commercial and needs his permission otherwise.
6. **Keep everything in the ICRS (J2000) frame and rotate the whole view.** HiPS images are in ICRS; if stars are drawn in ICRS too, they line up with the images for free. Each frame we compute one rotation matrix (precession, nutation, Earth rotation angle, latitude) and apply refraction as a last small step. This is the single most useful design idea from tonight.
7. **WebGL2 is the right drawing layer now; WebGPU later.** About 1 million points at 60 fps on an old laptop is reported; a naked-eye sky (9,100 stars) is trivial even on Canvas 2D. WebGPU covers about 88% of users per caniuse but Firefox and macOS Safari are partial.
8. **Gaia DR4 is out (2 Dec 2026)** but we do not need it: 400+ TB, non-commercial licence, and AT-HYG already uses Gaia DR3 distances. Revisit when AT-HYG folds DR4 in.

---

## 2) Data sources

| Name | Contents | Size | Licence / terms | URL |
|---|---|---|---|---|
| HYG v4.4 (12 Jul 2026) | 119,614 stars: Hipparcos + Yale + Gliese, names, Bayer/Flamsteed, colour, distance, proper motion | gzipped CSV (size not stated on page) | CC BY-SA 4.0 | https://codeberg.org/astronexus/hyg (file `data/hyg/CURRENT/hyg_v44.csv.gz`) |
| AT-HYG v4.0 (26 Jul 2026) | 2.5 million+ stars, Tycho-2 + Gaia DR3 distances/velocities; complete to V about 11, mostly to 11.5; magnitude subsets available | larger, gzipped CSV (exact size not stated) | CC BY-SA 4.0 | https://codeberg.org/astronexus/athyg |
| Hipparcos (1997) | 118,322 entries, best astrometry for bright stars | a few tens of MB | ESA: CC BY-NC 3.0 IGO, credit "ESA" | https://www.cosmos.esa.int/web/hipparcos/catalogues |
| Tycho-2 (2000) | 2.5 million brightest stars, positions, proper motions, two colours | about 500 MB raw (UNCERTAIN) | ESA: CC BY-NC 3.0 IGO (ESA page for Hipparcos/Tycho) | https://www.cosmos.esa.int/web/hipparcos/tycho-2 |
| Yale Bright Star Catalogue 5th ed. (1991) | 9,110 objects to about mag 6.5 | under 2 MB | VizieR/ADC; ADC terms: files "must NOT be altered"; Debian puts it in non-free | https://cdsarc.u-strasbg.fr/ftp/cati/V/50 ; http://tdc-www.harvard.edu/catalogs/bsc5.html |
| Gaia DR3 (13 Jun 2022) | 1.81 billion sources, G about 3 to 21, epoch J2016.0; bright stars incomplete | about 10 TB | CC BY-NC 3.0 IGO; commercial use needs prior authorisation from ESA | https://www.cosmos.esa.int/web/gaia/dr3 |
| Gaia DR4 (2 Dec 2026) | about 2.8 billion sources, 66 months of data | more than 400 TB | same ESA terms; required acknowledgement text | https://www.cosmos.esa.int/en/web/gaia/data-release-4 |
| IAU star names (WGSN) | official proper names; latest adoptions 30 Nov 2026 | tiny | names public domain; etymology texts CC BY (some CC0) | https://exopla.net/star-names/modern-iau-star-names/ |
| Stellarium sky cultures | constellation lines and names, about 50+ cultures, JSON | small | per culture; western: data CC BY-SA, art Free Art Licence; repo code AGPL-3.0 | https://github.com/Stellarium/stellarium-skycultures |
| IAU constellation boundaries (Delporte 1930, VizieR VI/49) | 88 boundaries, B1875 and J2000 | under 1 MB | VizieR terms (scientific use; commercial depends on origin) | https://cdsarc.cds.unistra.fr/viz-bin/ReadMe/VI/49 |
| d3-celestial data | GeoJSON: stars to mag 6 / 8.5 / 14, names, DSOs, Messier, lines, boundaries, Milky Way outline | mag 6 file small; mag 14 large | code BSD; data from mixed sources (check each) | https://github.com/ofrohn/d3-celestial |
| OpenNGC | NGC + IC + addendum (includes M40, M45), outlines | a few MB CSV | CC BY-SA 4.0 | https://github.com/mattiaverga/OpenNGC |
| HYG `misc/dso.csv` | about 220,000 deep-sky objects (mostly galaxies) | | CC BY-SA 4.0 | https://codeberg.org/astronexus/hyg |
| JPL DE440 / DE441 | planets, Moon; 1550 to 2650 / -13,200 to +17,191 | de440s about 33 MB, de440 about 114 MB, de441 about 3 GB | US government work, no licence page found (UNCERTAIN) | https://ssd.jpl.nasa.gov/doc/de440_de441.html |
| VSOP87 / ELP2000-82 | analytic planet and Moon theories | tables a few MB | VizieR | https://vizier.cfa.harvard.edu/ftp/cats/vi/81/vsop87.txt |
| CDS HiPS: DSS2 colour | full-sky optical, order 9 | about 281 GB | tiling ODbL; pixels CC BY-NC-SA 4.0 (no for-profit use) | https://alasky.cds.unistra.fr/DSS/DSSColor/ |
| CDS HiPS: Pan-STARRS DR1 colour | 3/4 of sky, order 11 | about 1.2 TB | tiling ODbL; PS1 long acknowledgement; commercial display allowed per AWS Open Data listing (UNCERTAIN, page not opened) | https://alasky.cds.unistra.fr/Pan-STARRS/DR1/color-z-zg-g/ |
| CDS HiPS: SDSS9 colour | 36% of sky, order 10 | about 54 GB | tiling ODbL; SDSS images CC BY, "any purpose" | https://alasky.cds.unistra.fr/SDSS/DR9/color/ |
| CDS HiPS: 2MASS colour | full-sky infrared, order 9 | about 75 GB | tiling ODbL; IPAC "any purpose", credit "Courtesy NASA/JPL-Caltech" (UNCERTAIN that this covers 2MASS) | https://alasky.cds.unistra.fr/2MASS/Color/ |
| CDS HiPS: Gaia DR3 colour flux map | whole-sky star-density colour map, order 7 | small | tiling ODbL; Gaia CC BY-NC | https://alasky.cds.unistra.fr/ancillary/GaiaDR3/color-Rp-G-Bp-flux-map/ |
| Mellinger all-sky colour | naked-eye-like photo of the whole sky | | research and personal non-commercial only; ask Axel Mellinger otherwise | https://skyview.gsfc.nasa.gov/blog/index.php/2009/12/16/mellinger-optical-survey/ |
| IERS Bulletin C | leap second announcements | tiny | free | https://hpiers.obspm.fr/iers/bul/bulc/bulletinc.dat |

HiPS sizes come from each survey's `hips_estsize` (unit KB per the HiPS 1.0 standard).

---

## 3) Libraries

| Name | Language | Licence | Accuracy | Maintained? |
|---|---|---|---|---|
| Astronomy Engine (Don Cross) | JS (browser/Node), Python, C, C#, Kotlin | MIT | within 1 arcmin of NOVAS; VSOP87 + NOVAS C 3.1 models | Stable; last release v2.1.19, 14 Dec 2023; last commit 27 Jan 2025 |
| Skyfield (Brandon Rhodes) | Python (+NumPy) | MIT | agrees with USNO Almanac to 0.00001" using JPL ephemerides | Yes, 1.55 on 7 Aug 2026 |
| astropy | Python | BSD-3-Clause | builtin ephemeris: Jupiter/Saturn 71 to 81" error; with DE440 research grade | Yes, 8.0.3 on 17 Nov 2026 |
| ERFA (SOFA re-release) | C (used by astropy via PyERFA) | BSD-3-Clause | IAU 2006/2000A standard models | Yes, 2.0.1 (from SOFA 20231011) |
| IAU SOFA | C, Fortran 77 | SOFA licence (free; renaming rules, UNCERTAIN detail) | reference standard | Latest 11 Oct 2023 |
| Aladin Lite v3 (CDS) | JS + Rust/WASM, WebGL2 | LGPL-3.0-or-later | displays HiPS; not an ephemeris | Yes, used by ESASky, ESO, ALMA |
| Stellarium Web Engine | C compiled to JS/WASM, WebGL | AGPL-3.0 (trap, see below) | full planetarium | Active, CLA needed |
| d3-celestial | JS (D3) | BSD | display only | Older project (date not checked) |

---

## 4) Licensing traps

1. **ESA non-commercial (Hipparcos, Tycho-2, Gaia).** CC BY-NC 3.0 IGO. ESA's terms: "Prior to any commercial use ... including any use or application that directly or indirectly generates a financial gain, a detailed request for authorisation/licence shall be made." EarthLight sells memberships, so if Visible Sky sits behind paid membership, ESA could see it as commercial. A free public page is safer but "indirectly generates a financial gain" is wide. Source: https://www.cosmos.esa.int/web/esdc/terms-and-conditions
2. **HYG/AT-HYG is CC BY-SA but built from ESA data.** HYG licenses its compilation as CC BY-SA 4.0. Whether ESA's NC terms still bind the star positions inside it is UNCERTAIN. Many jurisdictions (Canada included) do not protect bare facts, only original selection or arrangement; this is a question for a lawyer or a short email to ESA, not something to guess.
3. **Share-alike (CC BY-SA) on HYG, AT-HYG, OpenNGC, Stellarium western lines.** If we publish our tiled star files (they will be downloadable by any browser), those files must be CC BY-SA too, with credit. This does not, on the usual reading, force our JavaScript or Django code to be open, because the data is a separate work. Plan a "Data credits" page.
4. **AGPL (Stellarium Web Engine; the stellarium-skycultures repo code).** If we embed Stellarium Web Engine, our whole web app's source must be offered to users. Avoid the engine. Using only CC BY-SA sky-culture data files is fine.
5. **Yale BSC "do not alter" condition.** ADC terms say files must not be altered and credits kept. Use HYG (which already merges Yale) instead of shipping a converted Yale file.
6. **DSS2 pixels are non-commercial and share-alike (CC BY-NC-SA 4.0).** The ODbL label on CDS's properties file covers CDS's tiling, not the photographs. Same for the Gaia flux map and Mellinger.
7. **ODbL on CDS tiles.** Showing tiles is a "produced work": needs an attribution notice naming the database and ODbL. Keeping a copy (cache) is a database copy: share-alike applies to it.
8. **HiPS "clonableOnce".** DSS and Gaia HiPS are flagged "public master clonableOnce": copying is allowed only from the CDS master, and our copy should not be re-offered for copying.
9. **LGPL (Aladin Lite).** Fine if loaded as an unmodified library; changes to Aladin Lite itself must be shared.
10. **Required credit lines.** Gaia (long DPAC text), Pan-STARRS (very long PS1 text), SDSS ("Sloan Digital Sky Survey" + link), DSS (Caltech / UK SERC / AAO lines by hemisphere), IPAC ("Courtesy NASA/JPL-Caltech"), VizieR (appreciated, not required).

---

## 5) Proposed data plan for the build

Guiding rules from Michael's site: data in Canada, members' browsers do the heavy work, small 4-core server.

**A. Computed in the browser (no data download beyond one script)**
- Astronomy Engine (MIT, about 116 KB, pinned copy served from our server): Sun, Moon, planets, sidereal time, precession/nutation, refraction, rise/set, twilight phase, moon phase and illumination.
- Time: browser clock is UTC. TT = UTC + 69.184 s (37 leap s + 32.184 s). Treat UT1 = UTC (error under 0.9 s, about 13" of sky rotation; fine for display).
- Frame: keep all stars and images in ICRS (J2000). Per frame build one matrix ICRS to horizon (Astronomy Engine `Rotation_EQJ_HOR`), then add refraction (Bennett formula, adjustable for temperature and pressure). Moon needs topocentric parallax (Astronomy Engine `Equator()` with observer).
- Proper motion: pre-apply to a fixed epoch (for example 2027.0) when we build the files; re-build every few years. Only a few hundred stars move more than 1" per year (UNCERTAIN count), and at zoom levels where that matters we can carry proper motion for those stars only.

**B. Static files from our OVH server (Canada), long cache headers, built once on the Mac**
Assume 8 bytes per star (RA and Dec as 24-bit integers each, about 0.08" steps; magnitude 1 byte; colour 1 byte) before gzip. Star counts from Wikipedia "Apparent magnitude".

| Tier | Stars (whole sky) | Raw size at 8 B/star | When loaded | Source |
|---|---|---|---|---|
| mag 6.5 (naked eye) | about 9,100 | about 73 KB | always, first paint | HYG v4.4 |
| mag 8 | about 42,000 | about 340 KB | first zoom or binocular mode | HYG / AT-HYG |
| mag 10 | about 340,000 | about 2.7 MB | by HEALPix tile, only tiles in view | AT-HYG |
| mag 12 | about 2.46 million (AT-HYG is complete only to about 11 to 11.5) | about 20 MB | by tile, deep zoom only | AT-HYG (mag 11.5 to 12 thin) |

For a cross-check, Stellarium's own files are about 0.2 MB to mag 6, 7.7 MB to mag 9, 20.5 MB to mag 10.5, 74 MB to mag 12 (richer records). Also as small static files: IAU names, constellation lines (Stellarium western), boundaries (VI/49 J2000), OpenNGC bright subset (Messier + brightest NGC), Milky Way outline (d3-celestial, check its source licence).

**C. Image tiles for "real zoom" (choose one, Michael to decide)**
- Option 1, simplest: members' browsers fetch HiPS tiles straight from CDS (Strasbourg) with full credit. Costs us nothing; but users' IP addresses go to France, and DSS/Mellinger pixels are non-commercial.
- Option 2: our server caches only tiles that members actually view (lazy proxy, size cap, "clonableOnce" respected). Keeps traffic seen from Canada; disk grows; still bound by pixel licences.
- Option 3: no photos, stars only (from our own files) to mag 11 or 12. Zero licence risk, smaller "wow".
- For commercial safety, pick Pan-STARRS + SDSS for the deep layer, and for the southern quarter of the sky either 2MASS (infrared colours) or DSS2 after asking STScI.

**D. Server-side Python (offline, not per request)**
- A build script (check/undo style, per Michael's habit) to turn AT-HYG into tiled binaries, and a test that compares Astronomy Engine output with Skyfield + DE440s for many dates and places (target under 1 arcmin).

**E. Phone "point at the sky"**
- Use `deviceorientationabsolute` where offered; on iPhone ask permission with `DeviceOrientationEvent.requestPermission()` from a button tap, over HTTPS. The spec does not say magnetic or true north, so add magnetic declination (World Magnetic Model) ourselves; expect compass error of several degrees, so offer "tap a bright star to align".

**F. Daytime "well" mode**
- Draw the sky as if dark, show the Sun's real place and a soft daylight wash, and say plainly that by day you can really see only the Sun, the Moon and sometimes Venus.

---

## 6) Open questions for Michael

1. Will Visible Sky be free and public, or members only? This decides how ESA, DSS and Mellinger "non-commercial" terms apply.
2. May I draft polite permission emails to ESA (Hipparcos/Gaia), STScI (DSS) and Axel Mellinger, for you to send?
3. Is it acceptable for members' browsers to load image tiles from CDS in France (their IP is seen there), or must all traffic go through our Canadian server?
4. How deep should stars go: naked eye only (mag 6.5), binocular (mag 8 to 9), or deep zoom (mag 11 to 12)?
5. Are you comfortable releasing our star files under CC BY-SA, with a "Data credits" page?
6. Which sky cultures: Western only to start, or also Indigenous sky cultures (which raises cultural permission questions)?
7. What date range matters: "now, give or take a few years", or historic dates (a birthday sky in 1950, the sky in 1 AD)? This changes ephemeris and proper-motion choices.
8. Is the phone-pointing mode needed in version 1, or later?

---

## Sources count

About 85 distinct URLs are cited in this file (catalog pages, licence pages, HiPS properties files, library pages, standards and reference articles).

---

## Working notes (raw findings, with sources)

### Star catalogs

- **HYG database** moved from GitHub to Codeberg. GitHub repo archived (read-only) 14 Feb 2025. Source: https://github.com/astronexus/HYG-Database
- **HYG v4.4**: 119,614 stars, CC BY-SA 4.0, file `data/hyg/CURRENT/hyg_v44.csv.gz`, last updated 12 July 2026. Also `misc/dso.csv`, about 220,000 deep-sky objects (mostly galaxies). Source: https://codeberg.org/astronexus/hyg
- **AT-HYG v4.0** (26 July 2026): "over 2.5 million stars", built from Tycho-2 + Gaia DR3 + Hipparcos + Yale BSC + Gliese. Tycho-2 base is "essentially complete to V = 11, mostly complete to V = 11.5". Nearly 99% have Gaia DR3 distances. Subset files with brighter magnitude cuts in `data/subsets`. CC BY-SA 4.0 (v3.0 and later). Source: https://codeberg.org/astronexus/athyg
- **Gaia DR4** became public 2 December 2026, about 2.8 billion sources, 66 months of data, more than 400 TB (about 40 times DR3). Sources: https://www.cosmos.esa.int/en/web/gaia/data-release-4 ; https://newspaceeconomy.ca/2026/12/02/esa-gaia-dr4-release-2-8-billion-sources/ ; https://cnes.fr/en/node/2995
- **Gaia licence**: CC BY-NC 3.0 IGO (NonCommercial). Source: https://www.cosmos.esa.int/web/gaia-users/license . Per-release credit text: https://gea.esac.esa.int/archive/documentation/GDR4/Miscellaneous/sec_credit_and_citation_instructions/
- **ESA science archive terms**: CC BY-NC 3.0 IGO. "Prior to any commercial use by the User of any Data or Data Product, including any use or application that directly or indirectly generates a financial gain, a detailed request for authorisation/licence shall be made." Source: https://www.cosmos.esa.int/web/esdc/terms-and-conditions
- **Hipparcos**: 118,322 entries (HIP 1 to 118322), released June 1997, ESA SP-1200. ESA page states CC BY-NC 3.0 IGO, credit "ESA". Source: https://www.cosmos.esa.int/web/hipparcos/catalogues
- **Yale Bright Star Catalogue 5th ed.** (Hoffleit and Warren, 1991): 9,110 objects, all stars to about mag 6.5. VizieR V/50. Sources: https://en.wikipedia.org/wiki/Bright_Star_Catalogue ; https://cdsarc.u-strasbg.fr/ftp/cati/V/50 ; http://tdc-www.harvard.edu/catalogs/bsc5.html
- Debian ships the Yale data in **non-free** because the ADC terms say the data files "must NOT be altered in any way" and credit documentation must stay. Source: https://sources.debian.org/src/yale/5.0.95-3/debian/copyright
- **VizieR**: "generally free access ... essentially dedicated to scientific usage"; "The commercial usage of the data is subject to rules depending on the origin." Source: https://vizier.cds.unistra.fr/viz-bin/cite/IX/56 ; acknowledgement text: https://cdsxmatch.cds.unistra.fr/xmatch/doc/vizier-ack.html

### Solar system

- **Astronomy Engine** (Don Cross): C, C#, JavaScript (browser and Node), Python, Kotlin. MIT licence. "Accuracy always within 1 arcminute of results from NOVAS". Based on VSOP87 and NOVAS C 3.1. Computes rise/set/culmination, moon phases, twilight, refraction, eclipses, transits. Minified JS about 116 KB. Source: https://github.com/cosinekitty/astronomy

- **Tycho-2**: "positions, proper motions and two-colour photometry for the 2.5 million brightest stars in the sky", published 2000 (A&A 355, L27). Source: https://www.cosmos.esa.int/web/hipparcos/tycho-2
- **OpenNGC**: NGC + IC objects plus an addendum (M40 and M45 live only in the addendum). CC BY-SA 4.0. CSV, with nebula outlines and a Python interface (PyOngc). Source: https://github.com/mattiaverga/OpenNGC
- **IAU star names**: the IAU catalog is now kept at exopla.net (linked from the IAU's 12 Feb 2026 announcement, which adopted 59 more names). Terms: "IAU-star names are free to use and not subject to copyright ... belong to the public domain". Etymology texts are CC BY (some CC0). Latest adoption seen: 30 Nov 2026. Total count not confirmed (Wikipedia figures vary, UNCERTAIN). Sources: https://iau.org/IAU/News/Ann2026/New-Star-Names-2026.aspx ; https://exopla.net/star-names/modern-iau-star-names/ ; https://en.wikipedia.org/wiki/List_of_proper_names_of_stars
- **Stellarium sky cultures** (new Stellarium Web Engine format, index.json + description.md, about 50+ cultures). The repo's code licence file is AGPL-3.0, but each culture states its own licence. Western culture: "Text and data: CC BY-SA", "Illustrations: Free Art License", illustrations by Johan Meuris. Sources: https://github.com/Stellarium/stellarium-skycultures ; https://raw.githubusercontent.com/Stellarium/stellarium-skycultures/master/western/description.md
- **d3-celestial** (Olaf Frohn): ready GeoJSON for stars to mag 6, 8.5 and 14, star names, DSOs, Messier, constellation lines, IAU boundaries, Milky Way outline in 5 brightness levels. Code BSD. Source: https://github.com/ofrohn/d3-celestial
- **IAU constellation boundaries**: Delporte (1930), digitised by Davenhall and Leggett (VizieR VI/49). Files `bound_18.dat` (B1875, original), `bound_20.dat` (J2000), `constbnd.dat`. Sources: https://cdsarc.cds.unistra.fr/viz-bin/ReadMe/VI/49 ; https://vizier.cfa.harvard.edu/VizieR/ftp/cats/VI/49/constbnd.txt

### Solar system (continued)

- **Skyfield** 1.55 (7 Aug 2026), MIT, pure Python + NumPy, by Brandon Rhodes. Claims agreement with USNO Astronomical Almanac "to within 0.00001 arcseconds" (with JPL ephemeris). Almanac: twilight, risings/settings, moon phases, refraction. Sources: https://pypi.org/project/skyfield/ ; https://rhodesmill.org/skyfield/ ; https://rhodesmill.org/skyfield/almanac.html
- **JPL DE440 / DE441** (Park et al. 2021, AJ 161, 105). DE440 covers 1550 to 2650; DE441 covers -13,200 to +17,191, less accurate than DE440 for this century. de440s.bsp about 33 MB (short, about 1849 to 2150), de440.bsp about 114 MB, de441 about 3 GB. Sources: https://ssd.jpl.nasa.gov/doc/de440_de441.html ; https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/de440_and_de441.pdf ; https://ssd.jpl.nasa.gov/planets/eph_export.html . Licence: US federal work, no restrictions stated (UNCERTAIN, no explicit licence page found).
- **astropy** (BSD 3-Clause): default "builtin" ephemeris from ERFA (based on VSOP87 work by Simon et al.); Earth error about 4.6 km; Jupiter and Saturn 71 to 81 arcsec in longitude over 1800 to 2050. Can switch to DE440 via jplephem. Source: https://docs.astropy.org/en/stable/coordinates/solarsystem.html
- **VSOP87**: 1 arcsec for Mercury, Venus, Earth-Moon barycentre, Mars over 4000 years either side of 2000; milliarcsecond level over 1900 to 2100. **ELP2000-82**: 37,862 periodic terms for the Moon. Sources: https://en.wikipedia.org/wiki/VSOP_model ; https://vizier.cfa.harvard.edu/ftp/cats/vi/81/vsop87.txt ; https://eclipse.gsfc.nasa.gov/LEcat5/ephemeris.html

### Rise, set, twilight (definitions)

- USNO: sunrise/sunset when Sun's centre is 90.8333 deg from zenith (50 arcmin below the horizon = 16' radius + 34' refraction). Civil twilight -6 deg, nautical -12 deg, astronomical -18 deg. Moonrise needs radius and horizontal parallax. Errors can exceed one minute, worse at high latitudes. Source: https://aa.usno.navy.mil/faq/RST_defs

### Sky image surveys (HiPS) for "real zoom"

HiPS (IVOA Recommendation 1.0, 19 May 2017; Fernique et al., arXiv:1708.09704) cuts the sky into HEALPix tiles. Tiles are plain files at `Norder{K}/Dir{D}/Npix{N}.jpg`, usually 512 x 512 pixels. Each survey has a `properties` text file. Sources: https://www.ivoa.net/documents/HiPS/20170519/REC-HIPS-1.0-20170519.pdf ; https://arxiv.org/abs/1708.09704

The `hips_estsize` field is in kilobytes ("Unit: KB", confirmed in the HiPS 1.0 standard text). Default `hips_status` is "public master clonableOnce"; the standard says "clonableOnce" "implies that the copy is allowed, but only from the 'master' site". Source: https://www.ivoa.net/documents/HiPS/20170519/REC-HIPS-1.0-20170519.pdf (section on properties, read 15 Dec 2026)

What each CDS properties file says (fetched 15 Dec 2026):

| Survey (CDS HiPS) | Max order | Tile | estsize (KB, so approx) | hips_license (CDS tiling) | Underlying data rights | hips_status |
|---|---|---|---|---|---|---|
| DSS2 colour `alasky.cds.unistra.fr/DSS/DSSColor` | 9 | 512 JPEG | 281,238,744 (about 281 GB) | ODbL-1.0 | "Digitized Sky Survey - STScI/NASA, Colored & Healpixed by CDS"; STScI DSS page: CC BY-NC-SA 4.0, no for-profit use | public master clonableOnce |
| Pan-STARRS DR1 colour `alasky.cds.unistra.fr/Pan-STARRS/DR1/color-z-zg-g` | 11 | 512 JPEG | 1,202,572,500 (about 1.2 TB) | ODbL-1.0 | obs_copyright "PS1 Science Consortium"; MAST requires the long PS1 acknowledgement | not checked |
| SDSS9 colour `alasky.cds.unistra.fr/SDSS/DR9/color` | 10 | 512 JPEG | 54,490,670 (about 54 GB), covers 36% of sky | ODbL-1.0 | SDSS image policy: CC BY, "any purpose", credit "Sloan Digital Sky Survey" | not checked |
| 2MASS colour `alasky.cds.unistra.fr/2MASS/Color` | 9 | 512 JPEG | 75,160,788 (about 75 GB) | ODbL-1.0 | "University of Massachusetts & IPAC/Caltech"; IPAC policy: any purpose, credit "Courtesy NASA/JPL-Caltech" (UNCERTAIN whether the general IPAC image page covers 2MASS survey data) | not checked |
| Gaia DR3 colour flux map `alasky.cds.unistra.fr/ancillary/GaiaDR3/color-Rp-G-Bp-flux-map` | 7 | 512 JPEG | not stated (small) | ODbL-1.0 | obs_copyright "ESA/Gaia mission/DPAC"; Gaia data CC BY-NC 3.0 IGO | public master clonableOnce |
| Mellinger colour `alasky.cds.unistra.fr/MellingerRGB` | (fetch failed) | | | | "Copyright: Axel Mellinger. Permission is granted for use in research and personal, non-commercial use. Please contact Axel Mellinger for permission for other use." | |

Sources: https://alasky.cds.unistra.fr/DSS/DSSColor/properties ; https://archive.stsci.edu/dss/copyright.html ; https://alasky.cds.unistra.fr/Pan-STARRS/DR1/color-z-zg-g/properties ; https://archive.stsci.edu/acknowledgments.html ; https://alasky.cds.unistra.fr/SDSS/DR9/color/properties ; https://sdss.org/collaboration/image-use-policy/ ; https://alasky.cds.unistra.fr/2MASS/Color/properties ; https://www.ipac.caltech.edu/page/image-use-policy ; https://alasky.cds.unistra.fr/ancillary/GaiaDR3/color-Rp-G-Bp-flux-map/properties ; https://skyview.gsfc.nasa.gov/blog/index.php/2009/12/16/mellinger-optical-survey/

Key point: CDS's ODbL covers CDS's own tiling work. The image pixels keep the original owner's terms (DSS: non-commercial; Mellinger: non-commercial; Gaia: non-commercial). So "ODbL" on the properties file does not clear commercial use by itself.

`hips_status` contains "clonableOnce" for DSS and Gaia. Per the standard: "clonableOnce" means copying is allowed, but only from the master site (so our copy would be a mirror that others should not copy again); "unclonable" means do not copy. So a cache on our server is allowed by the flag, but the image owner's licence still applies.

CDS publishes no rate limit or hotlinking policy that I could find (searched 15 Dec 2026). Hipsgen has a MIRROR action and a `-nice` option to "slow download for avoiding to overload remote http server". Sources: https://aladin.cds.unistra.fr/hips/HipsgenReferenceManual.html ; https://aladin.cds.unistra.fr/hips/HipsgenManual.pdf

### More viewers and engines (neighbouring)

- **Aladin Lite v3** (CDS): LGPL-3.0-or-later ("contact developers if licensing poses adoption concerns"). Rust core compiled to WebAssembly, WebGL2. Shows any HiPS, overlays SIMBAD/NED/VOTable. Used by ESASky, ESO, ALMA. Source: https://github.com/cds-astro/aladin-lite
- **Stellarium Web Engine**: AGPL-3.0, WebGL planetarium, Gaia star access "more than 1 billion stars", HiPS surveys, contributor licence agreement required. Source: https://github.com/Stellarium/stellarium-web-engine
- **ERFA** 2.0.1: BSD 3-clause re-release of IAU SOFA (from SOFA 20231011), functions renamed `era*`, runtime leap-second table. Source: https://github.com/liberfa/erfa

### Gaia DR3 (for comparison)

- Released 13 June 2022, about 1.81 billion sources, G about 3 to 21, epoch J2016.0. Very bright stars (brighter than about G 3) are incomplete, so Gaia alone cannot draw the naked-eye sky; it must be merged with Hipparcos/Yale for bright stars. Source: https://www.cosmos.esa.int/web/gaia/dr3

### How many stars per magnitude (whole sky)

From Wikipedia "Apparent magnitude" (fetched 15 Dec 2026): brighter than mag 6.0: 4,800; 6.5: 9,100; 7: 14,000; 8: 42,000; 9: 121,000; 10: 340,000; 11: 927,000; 12: 2,460,000. Naked-eye limit about 6.5 on the darkest nights. Source: https://en.wikipedia.org/wiki/Apparent_magnitude

### Time scales and leap seconds

- IERS Bulletin C 72 (6 July 2026): no leap second at end of December 2026; "UTC-TAI = -37 s" since 1 Jan 2017. Source: https://hpiers.obspm.fr/iers/bul/bulc/bulletinc.dat
- TT = TAI + 32.184 s, so TT - UTC = 69.184 s today. (Standard definition; see https://en.wikipedia.org/wiki/Leap_second )
- Wikipedia reports that in October 2026 the CGPM voted to widen the allowed UT1 - UTC gap from 0.9 s to one hour, effective 20 May 2027, so single leap seconds will not return. SINGLE SOURCE, confirm with BIPM before relying on it. Source: https://en.wikipedia.org/wiki/Leap_second
- Earth Rotation Angle: theta = 2 pi (0.7790572732640 + 1.00273781191135448 x Du), Du = JD(UT1) - 2451545.0. GMST = ERA - accumulated precession; GAST adds nutation (equation of the origins). Local sidereal time = GST + east longitude. Source: https://en.wikipedia.org/wiki/Sidereal_time

### Atmospheric refraction

- Bennett (1982): R = cot(ha + 7.31 / (ha + 4.4)) arcminutes, ha = apparent altitude in degrees; within 0.07' of Garfinkel's method from zenith to horizon.
- Saemundsson (1986): R = 1.02 cot(h + 10.3 / (h + 5.11)) arcminutes, h = true altitude; agrees with Bennett within 0.1'.
- For other pressure P (kPa) and temperature T (deg C), multiply by (P / 101) x (283 / (273 + T)) (Meeus, Astronomical Algorithms, ch. 16; Wikipedia gives an equivalent form).
- About 34' at the horizon, under 1' at 45 deg altitude.
Source: https://en.wikipedia.org/wiki/Atmospheric_refraction

### Phone "point at the sky" sensors

- W3C Device Orientation and Motion: Candidate Recommendation Draft, 18 Nov 2026. `deviceorientation` may be relative (accelerometer + gyroscope, arbitrary reference); `deviceorientationabsolute` uses the magnetometer and Earth's frame. The spec does not deal with magnetic vs true north or calibration. Needs permissions (accelerometer, gyroscope, magnetometer), visible document, secure context (HTTPS). Source: https://www.w3.org/TR/orientation-event/
- MDN frame: Earth X east, Y north, Z up. alpha 0 to 360 (counter-clockwise, so 90 = west), beta -180 to 180, gamma -90 to 90. Source: https://developer.mozilla.org/en-US/docs/Web/API/Device_orientation_events/Orientation_and_motion_data_explained
- `DeviceOrientationEvent.requestPermission()` must be called from a user gesture (button tap), HTTPS only; not Baseline. Source: https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent/requestPermission_static
- Practical note (UNCERTAIN, from general knowledge, not fetched tonight): iOS Safari gives `webkitCompassHeading` (magnetic heading); the app must add magnetic declination (about -15 deg around Vancouver, varies) to get true north. A geomagnetic model (WMM, NOAA, public domain) can supply declination.

### Browser graphics support

- WebGPU per caniuse (fetched 15 Dec 2026): Chrome/Edge 113+, Opera 99+, Chrome Android, Safari iOS 26+, Samsung 24+; Safari macOS partial; Firefox listed as disabled by default (UNCERTAIN: Mozilla shipped WebGPU on Windows in 2025, caniuse may lag). About 88% of global users. Source: https://caniuse.com/webgpu

### Extra notes gathered late in the night

- **Stellarium star files** (hip_gaia3, config version 27): cumulative tiers by magnitude, counts in millions: -2 to 6: 0.005 M, 0.2 MB; 6 to 7.5: 0.022 M, 1.0 MB; 7.5 to 9: 0.14 M, 6.5 MB; 9 to 10.5: 0.42 M, 12.8 MB; 10.5 to 12: 1.7 M, 53.1 MB; 12 to 13.75: 8.0 M, 245 MB; up to mag 18: 122.9 M, 1,830 MB for the last tier alone. Useful real-world size check (Stellarium stores extra fields, about 30 to 45 bytes per star). Source: https://raw.githubusercontent.com/Stellarium/stellarium/master/stars/hip_gaia3/defaultStarsConfig.json ; listing https://api.github.com/repos/Stellarium/stellarium/contents/stars/hip_gaia3
- **Stellarium desktop** is GPL-2.0-or-later. Source: https://github.com/Stellarium/stellarium/blob/master/COPYING
- **Astronomy Engine maintenance**: last release v2.1.19 on 14 Dec 2023; last commits 27 Jan 2025 (copyright update, doc fixes, a note that new Python versions differ slightly from C/JS in a test). Stable but quiet. npm licence MIT. Sources: https://api.github.com/repos/cosinekitty/astronomy/releases/latest ; https://api.github.com/repos/cosinekitty/astronomy/commits?per_page=3 ; https://registry.npmjs.org/astronomy-engine/latest
- **Astronomy Engine API**: frames EQJ (J2000), EQD (true equator of date, with precession and nutation), ECL, ECT, HOR, GAL; `Rotation_EQJ_HOR`; `Horizon()` with refraction "normal" (Meeus-based, tapered below 1 deg) or "jplhor"; `Equator()` topocentric with parallax and optional aberration; `SearchRiseSet`, `SearchHourAngle`, `SearchAltitude` (twilight -6/-12/-18), `MoonPhase`, `SearchMoonQuarter`, `Illumination` (magnitude, phase fraction), `DefineStar`. Source: https://github.com/cosinekitty/astronomy/tree/master/source/js
- **astropy** 8.0.3, 17 Nov 2026, BSD-3-Clause, Python 3.11+. Source: https://pypi.org/project/astropy/
- **SOFA** latest release 11 Oct 2023 (Fortran 77 and ANSI C), free under the SOFA licence. Source: https://www.iausofa.org/
- **Proper motion**: largest is Barnard's Star, 10.3"/yr; naked-eye record 61 Cygni A, 5.28"/yr. Linear propagation is fine for short spans; rigorous method uses distance and radial velocity too. Source: https://en.wikipedia.org/wiki/Proper_motion
- **Precession**: about 50.3"/yr (1 deg per about 72 years), cycle about 26,000 years. Source: https://en.wikipedia.org/wiki/Axial_precession
- **Twilight at our latitude**: above about 48 deg 34' N, near the June solstice the Sun never gets 18 deg below the horizon, so astronomical twilight lasts all night. Vancouver (about 49.3 N) and Beauharnois (about 45.3 N): Vancouver is inside this zone, Beauharnois is not. Source: https://en.wikipedia.org/wiki/Twilight
- **Dark sky brightness**: about 21.9 mag/arcsec^2 (V) at zenith on a perfect natural night (airglow 65%, zodiacal light 27%, starlight 7%). Source: https://en.wikipedia.org/wiki/Sky_brightness
- **Venus** reaches magnitude -4.92 and is the brightest point in the sky; it can be seen in daylight when you know where to look. Source: https://en.wikipedia.org/wiki/Venus (daylight visibility claim from general knowledge; the fetched text only confirmed the magnitude range).
- **"Stars from the bottom of a well"**: widely described as a myth (the well does not darken the sky patch you look at). I could not fetch the classic paper (D. W. Hughes 1983, "On seeing stars (especially up chimneys)", QJRAS 24, 246) tonight, so treat as UNCERTAIN until checked. For the app, the daytime view is best framed as "what is up there now, as if the sky were dark", plus a note on what you can really see by day (Sun, Moon, often Venus).
- **Browser drawing**: deck.gl says a 2015 MacBook Pro draws about 1 million points at 60 fps, falling to 10 to 20 fps near 10 million; phones are more memory-sensitive; Chrome caps single allocations at 1 GB. Source: https://deck.gl/docs/developer-guide/performance . MDN: batch into one draw call, static buffers, do work in the vertex shader; guaranteed point size range only [1, 100]. Source: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- **Gaia DR4 details** (2 Dec 2026): about 2.8 billion sources, about 2 billion with good positions and photometry, 85 million radial velocities, epoch photometry and astrometry time series, binary-star modelling. DR5 (final) in preparation. Reference epoch NOT confirmed tonight (DR3 was J2016.0). Required acknowledgement: "This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement." Sources: https://newspaceeconomy.ca/2026/12/02/esa-gaia-dr4-release-2-8-billion-sources/ ; https://gea.esac.esa.int/archive/documentation/GDR4/Miscellaneous/sec_credit_and_citation_instructions/

Note on method: the shared web-search allowance ran out part way through the night, so later facts were taken by fetching known pages directly. A few items are marked UNCERTAIN for that reason.
