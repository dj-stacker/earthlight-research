# Visible Sky: build outline

Compiled by Claude on 15 Dec 2026 from three research reports written overnight:
- `01_catalogs_and_math.md`: star data, libraries, the math, licences
- `02_apps_and_daytime_stars.md`: the daytime stars question, existing sky software, look and feel
- `03_location_conditions_satellites.md`: location and VPN correction, weather and light pollution, satellites, law

Every fact below has its source in those files (about 210 sources in all). Research only. Nothing was built.

## 1. The idea in one paragraph

A page where anyone opens the sky above their own place, right now or at any date: stars, constellations, planets, the
Moon and satellites. They can zoom from the naked-eye view down to binocular stars, and optionally into real telescope
photographs. By day, a slider runs from "what your eye sees now" (the Sun, the Moon, maybe Venus) to "what's up there"
(every star above you, hidden by the blue). The place is chosen on the user's own device and can be corrected in one
tap when a VPN puts them in the wrong city. **All of the astronomy runs in the visitor's browser, so EarthLight never
needs to receive anyone's location.**

## 2. "The bottom of a well": what's true (important for the wording)

- **It's a myth, and a famous one.** It goes back to Aristotle and Pliny and was taught to children in Sir Robert Ball's
  *Star-Land* (1889). It failed every time it was tested: Humboldt in mines, Hynek and Winsor in tall chimneys even with
  binoculars, and a museum chimney test in Massachusetts.
- **Why it doesn't work:** the well hides the Sun, but the small patch of sky you still see is just as bright per square
  arcsecond as the open sky. The light has already been scattered by the air above the well.
- **The numbers:**
  - A clear daytime sky measures about 2.4 to 3.9 magnitudes per square arcsecond, against about 22 on a dark night,
    roughly 70 million times brighter.
  - The researcher ran Schaefer's published visibility model. By day an average eye reaches only about magnitude -4 to
    -5, so Venus is on the edge and Sirius shows only in the minutes around sunset or sunrise.
  - A small telescope aimed exactly shows magnitude 3 stars easily and magnitude 4 with difficulty.
- **The one real "stars at noon" moment is a total solar eclipse,** because the Moon blocks the sunlight before it
  reaches our air.
- **So the honest feature is a slider with three stops:**
  1. "Your eye, now": only what the model says is visible here and now.
  2. "Binoculars or a small telescope": about magnitude 3, marked as an estimate.
  3. "What's up there": the sky with the air removed.

  A line under the slider gives the reason, for example "the sky here is about 20 million times brighter than a dark
  night; your eye can pick out things brighter than about magnitude -4".
- **Extras:**
  - a "where to look" arrow to Venus or the Moon, with a Sun-safety warning;
  - a marker on the darkest part of the sky (about 90 to 120 degrees from the Sun);
  - "next chance to see Sirius by day" hints;
  - a total-eclipse preview.
- **Draft wording for readers** (from report 02):
  > For more than two thousand years people have said you can see stars in daytime from the bottom of a deep well.
  > Aristotle wrote it, and a famous Victorian astronomy book for children repeated it. It is not true. People have
  > tested it in mines, chimneys and wells, with and without binoculars, and nobody has seen a star that way. The well
  > hides the Sun, but the patch of sky above you is still lit by sunlight scattered in the air, and it is just as
  > bright as the open sky. The stars are still there, though. This page lets you see them: slide from "your eye, now"
  > to "what's up there" to see which stars are over your head at this moment, hidden by the blue.

## 3. Recommended build (Option C in report 02; all three reports agree)

| Layer | Choice | Licence | Notes |
|---|---|---|---|
| Positions of Sun, Moon, planets; rise and set; twilight; eclipses | Astronomy Engine (Don Cross), about 116 KB, in the browser | MIT | Within 1 arcminute of the US Naval Observatory's NOVAS. Quiet since Jan 2025, so keep our own pinned copy |
| Accuracy checks (tests only) | Skyfield with NASA JPL DE440s (about 33 MB), on the Mac | MIT | Compare thousands of dates and places; target under 1 arcminute |
| Daytime sky colour | three.js `Sky` (the Preetham model) | MIT | |
| What the eye can see | Our own code written from Schaefer's published equations (optionally Crumey 2014) | ours | Don't copy Stellarium's GPL code or Bogan's copyrighted JavaScript; write fresh from the papers |
| Stars | HYG v4.4 (about 120,000 stars) and AT-HYG v4.0 (2.5 million) built into small tiled files | CC BY-SA 4.0 | Naked eye about 73 KB, mag 8 about 340 KB, mag 10 about 2.7 MB, mag 12 about 20 MB |
| Names, lines, boundaries, deep sky | IAU star names; Stellarium "western" constellation lines (data only); IAU boundaries; OpenNGC | public domain / CC BY-SA | Use the data files only, never the AGPL code |
| Satellites | CelesTrak orbits (OMM format) fetched by our server every few hours, drawn with satellite.js in the browser | MIT | The old TLE format ended in July 2026; catalogue numbers now have 6 digits |
| Deep "real" zoom (optional) | Aladin Lite with Pan-STARRS and SDSS images | LGPL / CC BY | DSS2, Mellinger and Gaia images are non-commercial |
| Drawing | WebGL2 (WebGPU later) | | A naked-eye sky is trivial; about 1 million points at 60 fps reported on an old laptop |

**One design idea that makes everything line up:** keep all stars and images in the standard J2000 (ICRS) frame, and
rotate only the view, once per frame. Refraction is added as a last small step.

**Not recommended:**
- **Stellarium Web Engine:** AGPL, so our front end would have to be open source too. Its default star data is
  non-commercial Gaia. Fallback: ask Stellarium Labs for a commercial licence price.
- **VirtualSky:** no clear licence, unmaintained.
- **Embedding stellarium-web.org:** no embed offer, and it would send visitors to outside servers.

## 4. Location: private by design (report 03)

- **Where the place is kept:** the chosen place is stored only in the browser, rounded to about 1 km, with its label and
  time zone, until the user presses "Forget my location". EarthLight's server never stores it.
- **First visit:** an optional IP-based guess, worked out on our own server from a local table (DB-IP Lite, credited)
  and never written down. Skipped for Tor and obvious VPN addresses, which open a "choose your place" screen instead.
- **The bar at the top:** "Showing the sky over Kamloops. Not you? Change place." The change panel offers:
  1. use my device location (it asks permission only at this point);
  2. search a town or city (an offline GeoNames list that also gives the time zone);
  3. drop a pin on a map;
  4. type coordinates.

  Below these sit a "Remember on this device" box and a "Preferred place" option ("always show my home sky", even on a
  VPN or travelling).
- **Mismatch hints:** the device time zone differs from the IP guess; Tor's UTC time zone; Tor's published list of exit
  addresses; Apple Private Relay (usually right to the city).
- **Precision needed:** 10 km doesn't matter for stars and planets and barely matters for the Moon, but it moves a
  satellite like the ISS by over a degree, so satellites use the full device location (kept on the device).
- **Same need as the globe:** the globe's "zoom in on me" has the same need, so build one shared "where am I"
  component.

## 5. Conditions and extras
- **Cloud, seeing and transparency:** Environment Canada's astronomy forecasts (84 hours; commercial use allowed with
  "Data Source: Environment and Climate Change Canada"). These come from the same work as the Clear Sky Chart. Fetched
  by our server per rounded grid square (about 11 km), so no user location reaches anyone.
- **Light pollution:** the famous 2016 World Atlas is non-commercial. NASA Black Marble night lights are free (CC0).
  Simplest version: one question, "city, suburb or countryside?", mapped to the Bortle scale to set the night limit.
- **Aurora:** NOAA's OVATION 30 to 90 minute forecast and the Kp forecast (US government data). **Meteor showers:** dates
  from the IMO calendar, in our own words. **Eclipses:** Astronomy Engine in the browser, plus NASA (Espenak) tables
  with credit. **ISS:** CelesTrak's operator orbits. **Starlink trains:** only recent launches, behind a toggle.
  **Iridium flares:** gone since 2019, so skip them.
- **Phone "point at the sky":** possible over HTTPS. iPhone needs a permission tap, the compass is often about 10
  degrees off, and phones report magnetic north (correct it with NOAA's free World Magnetic Model). Offer "line up on
  the Moon" calibration. Suggested for version 2.
- **Look and feel worth copying:** a time bar with a "Now" button; a full red night mode, including dialogs; search
  results that say "below the horizon, rises at 21:14"; labels that thin out as you zoom out; event alerts linked to
  EarthLight articles.

## 6. Licences in one place (the decision that matters most)

Several attractive sources are **non-commercial**:
- ESA's Hipparcos, Tycho-2 and Gaia;
- DSS2 and Mellinger sky photos;
- the 2016 light-pollution atlas;
- the free tiers of Open-Meteo and 7Timer.

EarthLight sells memberships, and ESA's wording ("directly or indirectly generates a financial gain") is wide. So
**whether Visible Sky is free and public, or has members-only parts, decides which data it may use.** The recommended
stack above avoids all non-commercial data, so it works either way.

Share-alike data (HYG, OpenNGC, constellation lines) means our published star files must carry CC BY-SA with credit.
Our own code stays ours. A "Data credits" page holds every attribution.

## 7. Phased build (proposal)
1. **Night sky now:** a public page with the naked-eye sky (mag 6.5) for any place and time, constellations, the Sun,
   Moon and planets, the time bar, red night mode, the place bar with its four correction methods, and the "Data
   credits" page. Everything runs in the browser; the server only serves static files.
2. **Daytime slider:** our Schaefer model, the three stops, "where to look" and the Sun-safety ring, plus the well-myth
   panel.
3. **Deeper stars and conditions:** tiles to mag 8 to 10, the Environment Canada forecast, the Bortle question,
   satellites (ISS and recent Starlink), and the aurora nowcast.
4. **Extras:** the events calendar linked to articles, the eclipse preview, phone "point at the sky", and optional
   Aladin Lite deep zoom.

Each phase is a script with check / apply / undo, tested on the clone first, recorded in the Manual, with accuracy tests
against Skyfield.

## 8. Questions for Michael (merged from all three reports)
1. **Free and public, or members-only extras?** This decides which data is usable (section 6).
2. **How deep should zoom go:** the naked eye (mag 6.5), binoculars (8 to 9), deep stars (11 to 12), or on into real
   telescope photographs?
3. **May visitors' browsers load sky photos from the CDS servers in France,** or must every file come from earthlight.ca
   (meaning a cached copy here)?
4. **Is the wording for the well myth right,** or should it be shorter or more playful?
5. **Are you comfortable showing model numbers** like "your eye can see down to magnitude -4.4 here", marked as
   estimates for an average eye?
6. **IP guess on the first visit** (DB-IP Lite, with its credit link), or always open at a default place with "choose
   your place"? Which default place for VPN and Tor visitors?
7. **Canada only or the world** for cloud forecasts? Environment Canada covers North America; elsewhere would need
   another source.
8. **Saved places only on the device** (recommended), or optional synced favourites stored in Canada?
9. **Phone "point at the sky" in version 1 or later?** Starlink shown by default or hidden?
10. **Sky cultures:** Western only to start, or also Indigenous sky cultures (with the permission questions that
    raises)?
11. **Date range:** now give or take a few years, or historic skies (a birthday in 1950, the year 1 AD)?
12. **Shall I draft permission emails** to ESA, STScI and Axel Mellinger (for photos), and a price request to Stellarium
    Labs, for you to send?
13. **Server logs:** should the site stop keeping full IP addresses in its web logs? This is site-wide, and all three
    projects raised it.

## 9. Still to check (the search allowance ran out)
Open-Meteo's paid prices; whether Quebec's Law 25 applies because the server is in Quebec; Canada's Space Weather
Forecast Centre feeds; whether Environment Canada's seeing and transparency are available as data layers; the sizes of
the trimmed GeoNames file and the time-zone polygons; CelesTrak's attribution wording; Pan-STARRS's commercial display
terms; the exact citation of Hynek and Winsor's chimney test.
