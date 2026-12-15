# Visible Sky, part 2: daytime stars and existing sky software

Research for EarthLight, night of 14 to 15 Dec 2026. Research only, nothing built.
Every fact has its source URL beside it. Items marked **[uncertain]** need checking before anyone relies on them.

Note on method: about 55 distinct sources were read (papers, code, licence files, vendor pages, forums). Part way through, the shared web-search budget for the night ran out, so the later parts (some app vendors, UX) lean on direct page fetches and on GitHub's public API rather than fresh searches. A few vendor pages (in-the-sky.org, Celestia's site, Sky & Telescope's .org mirror) blocked automated reading; those gaps are marked.

---

## 1) Summary

- **The "stars from the bottom of a well" idea is a myth.** It goes back to Aristotle and Pliny, was repeated by Sir Robert Ball in 1889, and has failed every time someone tested it: Humboldt in mines, Hynek and Winsor with chimneys (even with binoculars), a museum chimney test in Massachusetts. A well or chimney blocks the Sun, but not the bright blue air in the patch of sky you are looking at, and that patch is just as bright per square arcsecond as it is in the open. (Sources in section 2.1.)
- **What can be seen by day with the eye:** the Sun, the Moon, Venus (easy if you know exactly where to look), Jupiter (hard), and Sirius only in very rare cases, mostly in the last minutes before sunset or first minutes after sunrise. Through a small telescope that is pointed accurately, stars of magnitude 3 are fairly easy and magnitude 4 is hard; cameras on small telescopes reach magnitude 4.6 to 8.
- **The numbers:** a clear daytime sky is about **2.4 to 3.9 magnitudes per square arcsecond** (V band), compared with about **22** for a natural dark night. That is a brightness ratio of roughly **70 million**. Near the Sun it is brighter (about 2), and it is darkest roughly 90 to 120 degrees from the Sun.
- **A model exists that the app can use:** Bradley Schaefer's visibility model (Vistas in Astronomy 1993; Sky & Telescope 1989 and 1998), built on Krisciunas and Schaefer 1991 for moonlight. Stellarium desktop uses it under GPL-2.0-or-later. I ran the published algorithm for sample cases: for an average 20/20 observer it gives a daytime naked-eye limit of about **magnitude -4 to -5**, which fits Venus being "just" visible.
- **Software:** the best ready-made web sky is **Stellarium Web Engine**, but its licence is **AGPL-3.0 or a paid commercial licence** from Stellarium Labs, and its default star data comes from Gaia, whose licence is **CC BY-NC 3.0 IGO (non-commercial)**. That matters because EarthLight has paying members. Permissive building blocks exist: **Astronomy Engine (MIT)** for positions, **three.js (MIT)** with its Preetham daylight sky, **d3-celestial (BSD-3)**, **WorldWide Telescope engine (MIT)**, and **Aladin Lite (LGPL-3)** for zooming into real sky images.
- **Recommendation (section 4):** build Visible Sky on permissive libraries plus our own implementation of the Schaefer model, with Hipparcos-based star data, rather than embedding or forking Stellarium. Ask Stellarium Labs for a commercial-licence quote as a fallback. Use Aladin Lite only for the "zoom into deep images" layer.

---

## 2) Daytime visibility: the science, with numbers

### 2.1 The well (and chimney) myth: where it comes from and how it was tested

| Who | What they said or did | Source |
|---|---|---|
| Aristotle (4th century BC) | Stars seen in broad daylight by people looking up from deep within a cavern | Sanderson, "Observing Stars During the Daytime: The Chimney Myth", Skeptical Inquirer vol 17, Fall 1992, pp 74-77: https://cdn.centerforinquiry.org/wp-content/uploads/sites/29/1992/10/22165153/p79.pdf |
| Pliny the Elder (1st century) | Had heard the same happens from the bottom of a deep well | same |
| Alexander von Humboldt | Tried repeatedly from mines in Siberia and America; failed every time | same |
| Sir John Herschel | Repeated a second-hand story of an optician who saw a star through a chimney; never tested it himself | same |
| Sir Robert Ball, *Star-Land* (1889, 1899 edition) | Taught children that stars are "often visible" from the bottom of a coal pit or tall factory chimney, with an illustration | same |
| E. Walter Maunder (around 1902) | Called the chimney idea a "widespread tradition" | same |
| J. Allen Hynek and A. N. Winsor | Tried to see Vega and Pollux through tall chimneys under near-perfect conditions, even with binoculars, and could not | sci.astro FAQ B.13: http://www.faqs.org/faqs/astronomy/faq/part2/section-15.html ; also https://sten.astronomycafe.net/can-you-see-stars-from-the-bottom-of-a-well/ |
| Richard Sanderson and Frank Korkosz (around 1972, Springfield Science Museum, Massachusetts) | Looked up a tall narrow chimney in daylight: saw "a brilliant circle of sky", "almost blindingly bright", no stars | Skeptical Inquirer, as above |

**[uncertain]** The year and exact publication of the Hynek and Winsor chimney test: secondary sources (the FAQ) say it happened but do not give the citation. Hynek did run a 1951-1953 US Air Force project on "Fluctuations of Starlight and Skylight" with emphasis on daytime observations, using a photometer aperture of 0.3 square arcseconds of sky (DTIC record: https://apps.dtic.mil/sti/citations/AD0000066 ; The Black Vault: https://www.theblackvault.com/documentarchive/j-allen-hynek-papers/). It is likely the chimney test belongs to that work, but I could not confirm it.

**Likely origins of the myth** (both from the sources above): someone saw Venus (which can be seen by day) through a chimney and took it for a star; or sunlit bits of soot and rubbish caught in the chimney updraft looked like stars (FAQ B.13).

**Physics in one paragraph.** A star is a point. The sky is a surface. A well or tube removes the Sun and most of the sky from your view, but the small patch you still see keeps the same surface brightness (magnitudes per square arcsecond). The eye detects a star by the contrast between the star and the sky right around it, so cutting down the field of view does not help. Sanderson's point: the sunlight has already been scattered by air above you before it reaches the top of the well, so the well cannot remove it (Skeptical Inquirer, above). The only common case where stars do appear in daylight hours is a **total solar eclipse**, because the Moon blocks the sunlight before it enters our atmosphere (same source; James Fenimore Cooper's account of about fifty stars at noon in 1806 is quoted there).

A physicist on PhysLink argues the opposite (that it is "possible" in principle) but gives no numbers and no test: https://www.physlink.com/education/askexperts/ae591.cfm . I would treat that as a minority view.

### 2.2 How bright is the daytime sky?

| Condition | Sky surface brightness | Source |
|---|---|---|
| Natural dark night sky, zenith, V band | about 21.9 to 22.0 mag/arcsec² | https://en.wikipedia.org/wiki/Sky_brightness |
| Noon zenith, derived from Meinel and Meinel's ratio of 70 million between night and noon sky | about 2.4 mag/arcsec² | Nick James, British Astronomical Association forum: https://britastro.org/?p=623435 |
| Measured, 16 June 2024, clear transparent sky, 90 mm refractor and ASI1600 camera, calibrated on Capella | 2.6 mag/arcsec² | https://britastro.org/?p=623458 |
| Measured, 90 degrees from the Sun, about 3 hours after sunrise | g 3.4, V 3.9, r 4.5, i 5.2 mag/arcsec² | BAA forum thread, same pages (as summarised by search results; **[uncertain]** which reply carries these exact numbers) |
| Within 30 degrees of the Sun (Huntsman pathfinder, Australia) | about 2 mag/arcsec² in g and r | Peel et al. 2024, arXiv 2405.16465: https://arxiv.org/html/2405.16465v1 |
| Near sunset (Sun below 10 degrees altitude, more than 100 degrees from it) | about 7 mag/arcsec² | same |
| Full Moon surface, for comparison | about 3.4 mag/arcsec² | https://britastro.org/?p=623435 |

**Conversion.** Surface brightness in V and luminance in candelas per square metre are linked by μ = 12.58 - 2.5 log10(B) (Crumey 2014, arXiv 1405.4209: https://arxiv.org/html/1405.4209). So a 2.4 mag/arcsec² sky is about 11,800 cd/m², a 3.9 sky about 3,000 cd/m², and a 22 night sky about 0.00017 cd/m² (my arithmetic with that formula). Crumey's vision model covers luminances up to about 3,400 cd/m², which is daylight.

**How it changes with Sun angle and distance from the Sun.** From the Schaefer model (run below) and the Huntsman data: the sky is brightest close to the Sun, falls off steeply out to about 30 to 40 degrees, and is darkest roughly 90 to 120 degrees away. Brightness also rises towards the horizon (more air). Once the Sun sets, the sky darkens by about one magnitude per square arcsecond for each degree the Sun drops, until astronomical twilight ends at -18 degrees.

### 2.3 Why bright planets show and stars mostly do not: a contrast sketch

My own rough arithmetic, for readers, not a vision model. Assume the eye's smallest useful "cell" is about 1 arcminute square (3,600 arcsec²) and the sky is 3.5 mag/arcsec². That cell of sky then shines like a magnitude -5.4 object. The star's light added on top of it:

| Object | Magnitude | Extra light over the sky cell |
|---|---|---|
| Venus | -4.4 | about 40% |
| Jupiter | -2.5 | about 7% |
| Sirius | -1.46 | about 3% |
| Vega | 0.0 | about 0.7% |
| Polaris | 2.0 | about 0.1% |

The eye can pick out a few percent contrast only if it is focused and knows exactly where to look, which is why Venus is "easy if you know where", Jupiter is hard, and Sirius is nearly impossible except near sunset. A telescope helps because magnification spreads the sky light over a larger area while a star stays a point, so contrast rises (Sanderson, Skeptical Inquirer, above).

### 2.4 Daytime limiting magnitude: eye, binoculars, telescopes

**Model results (Schaefer 1998).** I ran Bradley Schaefer's published algorithm ("To the Visual Limits", Sky & Telescope, May 1998, p 57; JavaScript version by Larry Bogan: https://bogan.ca/astro/optics/vislimit.html) for latitude 49 N, June, 40% humidity, 20/20 vision, no Moon. These are research numbers only; my port was a throwaway working copy and is not part of any EarthLight code.

| Sun altitude | Target altitude | Angle from Sun | Sky (mag/arcsec², V) | Naked-eye limiting magnitude |
|---|---|---|---|---|
| 60 | 60 | 30 | 3.1 | -4.7 |
| 60 | 60 | 90 | 3.8 | -4.1 |
| 45 | 45 | 30 | 3.0 | -5.0 |
| 45 | 45 | 90 | 3.6 | -4.4 |
| 10 | 45 | 90 | 3.3 | -4.6 |
| 0 (sunset) | 45 | 135 | 6.7 | -1.4 |
| -3 | 45 | 135 | 9.7 | +1.0 |
| -6 (end civil twilight) | 45 | 135 | 12.7 | +2.6 |
| -12 (end nautical) | 45 | 135 | 18.6 | +3.8 |
| -18 (end astronomical) | 45 | 135 | 21.5 | +5.8 |

How to read it: in full daylight an average observer can only expect objects brighter than about magnitude -4 to -5, so Venus (-4.1 to -4.6) is on the edge, exactly as observers report. The model's sky brightness (3.0 to 3.8) agrees well with the measurements in 2.2. **[uncertain]** The model jumps between its "daylight" and "twilight" formulas around sunrise and sunset, and its sky at Sun altitude 10 degrees comes out brighter than at 45 degrees, which looks like a quirk of the simple formula. Treat values near the horizon and near sunset as rough. Expert observers who know the exact spot do about 1 to 2 magnitudes better than the model's average observer (that is why Sirius at -1.5 has been seen near sunset).

Other model results from the literature: Schaefer's algorithm says an object touching the Sun's disk must be brighter than about magnitude -12 to -13 to be seen with the naked eye, and gives a daylight limit of about -6.1 at only 6 degrees from the Sun (Sekanina 2022, arXiv 2202.01164: https://arxiv.org/pdf/2202.01164). The same paper notes that in some cases broad daylight can be better than twilight for spotting a bright object near the Sun.

**Observations (real people, real skies).**

| Observer, date | Equipment | Result | Source |
|---|---|---|---|
| H. D. Curtis, 1911 | Eye | about magnitude 0 in daytime | arXiv 2405.16465 (table of past work) |
| Bob King, Duluth 47 N, 3 March 2019 | 10x50 binoculars, then eye | Sirius seen naked-eye about 2 minutes before sunset, after finding it in binoculars | Sky & Telescope: https://www.skyandtelescope.com/observing/how-to-see-sirius-in-the-daytime/ |
| Colin Henshaw, Zimbabwe | Eye | Sirius in daylight under ideal conditions at both quadratures | same |
| Observer at 49.7 N | Eye | Sirius for about 4 minutes after sunrise, using a tree branch as a guide | same |
| Richard Sanderson, Stellafane, Vermont | Eye | Venus as a "tiny pinpoint" if you knew where to look; Sirius above the horizon but not seen | Skeptical Inquirer, above |
| John Walker, Muir Beach, 13 March 1988, 2:30 pm | 80 mm refractor, photo | Venus in broad daylight | https://fourmilab.ch/images/venus_daytime/ |
| Grant Privett, 2016 | 150 mm f/15 telescope, aimed by hand | Magnitude 3 stars "pretty easy", magnitude 4 "hard" in darker parts of the blue sky | https://britastro.org/?p=577456 |
| Nickel and Calderwood 2021 | 20 cm f/5 Newtonian, CCD, stacked short exposures | Daytime photometry of Betelgeuse through its solar conjunction, errors 0.02 to 0.04 mag | arXiv 2112.12673: https://arxiv.org/abs/2112.12673 |
| Huntsman pathfinder 2024 | Canon 400 mm lens (140 mm aperture), CMOS | Stars to magnitude 4.6 at midday, 4.9 overall | https://arxiv.org/html/2405.16465v1 ; Phil Plait in Scientific American: https://www.scientificamerican.com/article/how-to-see-stars-satellites-and-more-in-the-daytime-sky/ |
| Zimmer et al. 2020-21 | 12.5 inch f/7 | about magnitude 7 | arXiv 2405.16465 table |
| Garanin et al. 2017 | 7.9 inch f/10, video camera | magnitude 7 to 8 | same |
| Shaddix et al. 2021 | short-wave infrared camera | about magnitude 11 | same |

**Practical tips the app could repeat** (all from the sources above and from Universe Today: https://www.universetoday.com/articles/astro-challenge-adventures-in-daytime-astronomy and Star Walk: https://starwalk.space/en/news/astronomy-during-the-day):
- Use the Moon to set your eye's focus, then look at the target; or focus on the horizon and look up quickly.
- Find the object in binoculars first, then try with the eye.
- Stand so a building blocks the Sun. **Safety: never let the Sun into binoculars or a telescope, "not even for a second"** (Universe Today).
- Deep blue, high-altitude, haze-free skies help. A polarising filter can darken the sky about 90 degrees from the Sun (Universe Today).
- For Sirius: the 2 to 4 minutes before sunset in late March, or just after sunrise in early autumn (Bob King, Sky & Telescope).
- About 16 first-magnitude stars are in theory reachable by day with optics (Universe Today). **[uncertain]** whether that count means eye or telescope.

### 2.5 Models of sky brightness and the code behind them

| Model | What it does | Where it lives in code | Licence of that code |
|---|---|---|---|
| Schaefer 1993, "Astronomy and the limits of vision", Vistas in Astronomy 36, 311-361 | Full review: extinction, sky brightness (day, twilight, Moon, night), eye thresholds, daytime observations | Paper: https://repository.lsu.edu/physics_astronomy_pubs/4833 | Paper (copyright Elsevier) |
| Schaefer, Sky & Telescope Nov 1989 p 522 and May 1998 p 57 | BASIC program: sky brightness in U B V R I and naked-eye or telescope limiting magnitude | Bogan's JavaScript ports: https://bogan.ca/astro/optics/vislimit.html and https://www2.arnes.si/~gljsentvid10/maglimit.html | Ports carry a copyright notice (Bogan 1998); no open licence stated. We should write our own code from the published equations, not copy these. |
| Krisciunas and Schaefer 1991, "A model of the brightness of moonlight", PASP 103, 1033 | Moonlight sky brightness from Moon phase, Moon altitude, target altitude, separation and extinction; accurate to 8% to 23% | Paper PDF: https://cta-redmine.irap.omp.eu/attachments/download/3619/1991PASP__103_1033K.pdf ; Python version in specsim: https://specsim.readthedocs.io/en/latest/api/specsim.atmosphere.krisciunas_schaefer.html | Later work proposes improvements (e.g. arXiv 2205.07773) |
| Preetham, Shirley and Smits 1999, "A Practical Analytic Model for Daylight" | Colour and brightness pattern of the clear daytime sky for rendering | three.js `Sky.js` ("the de facto standard for analytical skydomes"): https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Sky.js ; Stellarium Web Engine `atmosphere.c` | three.js: MIT. SWE: AGPL-3.0 or commercial |
| Stellarium desktop `Skybright.cpp` | Schaefer's model: extinction (Rayleigh, aerosol, ozone, water), daylight, twilight, moonlight, dark sky, then converts to cd/m² | https://github.com/Stellarium/stellarium/blob/master/src/core/modules/Skybright.cpp | GPL-2.0-or-later (copyright Fabien Chereau 2003) |
| Stellarium Web Engine `skybrightness.c`, `atmosphere.c`, `tonemapper.c` | Preetham sky colour plus Schaefer-style brightness, solar eclipse factor, Bortle-based light pollution, then a tone mapper that decides what the eye sees (stars fade out in daylight) | https://github.com/Stellarium/stellarium-web-engine/tree/master/src | "GNU AGPL v3, or alternatively under a commercial licence", copyright Stellarium Labs SRL 2022 (from the file headers) |
| Crumey 2014, "Human contrast threshold and astronomical visibility", MNRAS 442, 2600 | Eye contrast threshold from darkness to daylight; a more modern replacement for the threshold part of Schaefer | https://arxiv.org/html/1405.4209 ; https://academic.oup.com/mnras/article/442/3/2600/1052389 | Paper |

### 2.6 A few useful neighbouring facts

- **Bortle scale** (John Bortle, Sky & Telescope, Feb 2001): class 1 has naked-eye limit 7.6 to 8.0 and sky 21.76 to 22.0 mag/arcsec²; class 5 (suburban) 5.6 to 6.0 and 19.25 to 20.3; class 8 (city) 4.1 to 4.5 and under 18.0; class 9 4.0 or less. https://en.wikipedia.org/wiki/Bortle_scale . Stellarium Web Engine already takes a Bortle index as an input to its atmosphere (from `atmosphere.c`). The app could ask "city, suburb or countryside?" and set the night limit from this.
- **Night limiting magnitude:** about 6 for most people in dark skies; 7 to 8 at the best sites; H. D. Curtis reached 8.3 looking through a hole in a black screen. Telescope limit roughly m = 5 log10(D in cm) + N, with N about 6.8 to 8.7 (Crumey: 7.69). https://en.wikipedia.org/wiki/Limiting_magnitude
- **Star colour from B-V:** Sun B-V = 0.656, Vega 0.00, Rigel -0.03; range about -0.33 (hottest) to over +5 (carbon stars). Ballesteros 2012 gives temperature T = 4600 K x (1/(0.92(B-V) + 1.7) + 1/(0.92(B-V) + 0.62)). https://en.wikipedia.org/wiki/Color_index . Temperature can then be turned into an on-screen colour with a blackbody table. **[uncertain]** I could not load Mitchell Charity's well-known star-colour table (http://www.vendian.org/mncharity/dir3/starcolor/), so its licence is unchecked.
- **Seeing:** about 1 arcsecond at good ordinary sites, under 0.4 at the best (Mauna Kea, La Palma). Twinkling is seeing. https://en.wikipedia.org/wiki/Astronomical_seeing . For a naked-eye app this matters little; worth a one-line explainer ("why stars twinkle").
- **Eclipses as a feature:** next solar eclipses: 12 Aug 2026 total (Arctic, Greenland, Iceland, Spain; partial in northern North America), 2 Aug 2027 total (Africa, Europe, Middle East), 26 Jan 2028 annular (visible partially from eastern North America), 22 Jul 2028 total (Australia, NZ). Fred Espenak's NASA tables may be reproduced with acknowledgement. https://eclipse.gsfc.nasa.gov/solar.html . A total eclipse is the one real "stars at noon" moment: Visible Sky could show which stars and planets would appear during totality.
- **Meteor showers:** the International Meteor Organization publishes the yearly calendar (the page moved; I got a 404 at https://www.imo.net/resources/calendar/ **[uncertain]** current URL). Stellarium Web Engine has a `meteors.c` module and VirtualSky ships `showers.json`.
- **Satellites by day:** the ISS can sometimes be seen in daylight near dawn or dusk (Star Walk, Scientific American above). Heavens-Above gives pass predictions: https://www.heavens-above.com/ .

### 2.7 How the app could show "what you could see by day" without misleading people

Suggested design (ideas, not built):

1. **One slider with labelled stops**, not a free fade:
   - **"Your eye, now"**: draw only objects brighter than the Schaefer limit for this place, time and direction (in daylight usually just Sun, Moon, maybe Venus). The sky colour comes from a Preetham-type model.
   - **"With binoculars or a small telescope"**: raise the limit to about magnitude 3 (small telescope, aimed exactly) using the observations in 2.4. Mark this as an estimate.
   - **"What's up there"**: remove the atmosphere and show every star above the horizon, as if the air were gone (the view from the Moon, or during totality).
2. **Show the reason, not just the result.** A small line under the slider: "The sky here is about 3.5 magnitudes per square arcsecond, roughly 20 million times brighter than a dark night. Your eye can pick out things brighter than about magnitude -4." Numbers come from the model in real time.
3. **"Where to look" mode for daytime targets:** arrow to Venus or the Moon, distance from the Sun in degrees, and a red warning if the target is within, say, 15 degrees of the Sun. Never point people at the Sun.
4. **Highlight the darkest part of the sky** (about 90 to 120 degrees from the Sun), because that is where daytime targets are easiest.
5. **"Next chance" hints:** "Sirius might be glimpsed in the 3 minutes before sunset on 24 March, low in the south-west, if the sky is very clear. Use binoculars first."

**Suggested wording for readers on the well myth** (plain, short, can go in the app's "Did you know?" panel):

> For more than two thousand years people have said you can see stars in daytime from the bottom of a deep well. Aristotle wrote it, and a famous Victorian astronomy book for children repeated it. It is not true. People have tested it in mines, chimneys and wells, with and without binoculars, and nobody has seen a star that way. The well hides the Sun, but the patch of sky above you is still lit by sunlight scattered in the air, and it is just as bright as the open sky. The stars are still there, though. This page lets you see them: slide from "your eye, now" to "what's up there" to see which stars are over your head at this moment, hidden by the blue.

---

## 3) Comparison of existing sky software

Licences checked against the project's own licence file or source headers where possible (GitHub API, 15 Dec 2026).

| Software | Licence | Tech | What it shows | Embed or self-host? | Data | Pros | Cons | Sources |
|---|---|---|---|---|---|---|---|---|
| **Stellarium (desktop)** | GPL-2.0 (GitHub), source files "GPL v2 or later" | C++ / Qt / OpenGL | Realistic local sky, atmosphere, daylight, landscapes, 600,000+ stars by default (more in extra catalogs), 80,000+ deep-sky objects, 40+ sky cultures, telescope control. v26.3, 28 Sep 2026 | Desktop only. Code can be studied and reused under GPL | Hipparcos, Tycho, Gaia, others | Gold standard for realism; Schaefer sky model already coded | Not a web app; GPL code ported into our JS would make our JS GPL | https://stellarium.org/ ; https://github.com/Stellarium/stellarium |
| **Stellarium Web Engine** | **AGPL-3.0, or a commercial licence** ("This program is licensed under the terms of the GNU AGPL v3, or alternatively under a commercial licence", file headers). Contributors sign a CLA | C compiled to WebAssembly with Emscripten, WebGL | Same look as Stellarium: atmosphere, Gaia stars (over 1 billion), HiPS surveys, planets, constellations, landscapes, satellites, meteors | Yes, self-host (about 200 MB basic deployment per a 2026 blog, **[uncertain]**). Active: last push 1 Dec 2026 | Served from data.stellarium.org: mixed licences (e.g. Callisto texture CC BY 4.0, DSS images with STScI terms). Gaia data is **CC BY-NC 3.0 IGO** | Best web realism; daylight and eye adaptation already built | AGPL obligations; non-commercial Gaia data; heavy build (Emscripten); commercial licence price unknown | https://github.com/Stellarium/stellarium-web-engine ; https://data.stellarium.org/surveys/hipslist ; https://www.cosmos.esa.int/web/gaia-users/license |
| **Stellarium Web (stellarium-web.org) and Stellarium Mobile** | Proprietary product of Noctua Software Ltd, trading as Stellarium Labs (founded 2012 by the Chereau brothers) | Same engine | Browser and phone planetarium | Not offered as an embed; "licensing of the engine" by email | As above | Polished, free to use | Cannot control or restyle; third-party server sees visitors | https://stellarium.com/about/ ; https://stellarium.com/sky/ |
| **Celestia** | GPL-2.0-or-later | C++ / OpenGL | 3D universe: fly to planets and stars. Not a local-sky planetarium. Latest release 1.6.4 (Nov 2023), active commits Dec 2026 | Desktop and mobile; no official web embed found **[uncertain]** | Hipparcos-based plus add-ons | Beautiful 3D | Wrong tool for "the sky above me" | https://github.com/CelestiaProject/Celestia |
| **VirtualSky (Las Cumbres Observatory, Stuart Lowe)** | **Unclear.** No licence file in the repo; LCO says "freely for educational and non-profit use" | JavaScript, HTML5 canvas | 2D local sky, many projections, constellations, planets, meteor showers, Milky Way outline, gyro | Yes, iframe or JS. Author: "provided as is. Do not expect support"; he points people to Stellarium Web Engine. Last push Oct 2023 | Bright star JSON | Very light, easy | Licence does not clearly allow a site with paid members; unmaintained; flat look; no daylight model | https://virtualsky.lco.global/ ; https://github.com/slowe/VirtualSky |
| **Aladin Lite v3 (CDS Strasbourg)** | LGPL-3.0. Terms of use: keep the Aladin logo and link at bottom right | Rust compiled to WebAssembly, WebGL2 | Zoomable real sky images (HiPS: DSS, 2MASS, Gaia, PanSTARRS...), catalogues, FITS. Equatorial and galactic frames; not a horizon or daylight view | Yes, designed for embedding; used by ESASky, ESO, ALMA. v3.9.5, 3 Dec 2026 | CDS HiPS servers (France) or self-hosted HiPS | Best "zoom into the real sky" photo layer | No horizon, no time-of-day; images come from servers in Europe unless self-hosted | https://github.com/cds-astro/aladin-lite |
| **d3-celestial (Olaf Frohn)** | BSD-3-Clause | D3.js + canvas, GeoJSON data | Star map to magnitude 6 (more with other data), DSOs, constellations, Milky Way, planets, horizon and location, a daylight sky gradient | Yes, a library. Last push Aug 2024 | XHIP stars, SAC deep-sky data, IAU boundaries | Permissive; simple; good printed-map look | Not maintained lately; 2D map look; daylight is a gradient, not a physical model | https://github.com/ofrohn/d3-celestial |
| **WorldWide Telescope (AAS, NumFOCUS)** | MIT | TypeScript WebGL engine | Sky imagery, tours, 3D solar system | Yes; "freestanding mode" runs without WWT servers but then loses the default sky map, surveys, 3D solar system, most tours, constellation art | WWT data servers | Permissive; well funded; research-grade | Heavy; aimed at imagery and tours, not "what's above me now" **[uncertain]** whether it has a horizon view | https://worldwidetelescope.org/about/ ; https://docs.worldwidetelescope.org/webgl-reference/latest/freestanding-mode |
| **KStars (KDE)** | GPL | C++ / Qt | Desktop planetarium plus observatory control (Ekos) | Desktop only | Various; OpenNGC CC BY-SA 4.0 | Strong for observers | Not for web | https://github.com/KDE/kstars |
| **Sky Map (formerly Google Sky Map)** | README badge says GPLv3 (GitHub API reports "NOASSERTION"). **[uncertain]** I believe it was Apache 2.0 when Google open-sourced it in 2012; check the licence history before reusing | Android (Java/Kotlin), now also iOS | Simple AR "point your phone" star map, night mode, search | Mobile apps; source available | Bright stars | Clean AR reference design; notes on compass calibration | Not a web library | https://github.com/sky-map-team/stardroid ; https://getskymap.app |
| **Google Sky (web)** | Proprietary | Browser and Google Earth | Hubble and survey imagery (STScI partnership) | google.com/sky now redirects to a Google Maps "view space" help page, so the web Sky appears to be retired **[uncertain]** | STScI | none for us | Not available | https://en.wikipedia.org/wiki/Google_Sky ; https://support.google.com/maps/answer/91511 |
| **SkySafari 8 (Simulation Curriculum)** | Proprietary | iOS, Android | 100 million+ stars, night mode, AR, time travel, telescope control (ASCOM, INDI, Celestron) | No web, no embed | Own | Best for telescope owners | Paid, closed | https://skysafariastronomy.com/ |
| **Star Walk 2 and Sky Tonight (Vito Technology)** | Proprietary, freemium | iOS, Android | AR sky, "time machine", night mode, event notifications, satellites | No web embed | Own | Very good onboarding and event content | Closed | https://starwalk.space/en |
| **Sky Guide (Fifth Star Labs)** | Proprietary | iPhone, iPad, Apple Watch | AR, red night mode, time travel, alerts, works offline | No | Own | Elegant, often cited for design | Apple only, closed | https://www.fifthstarlabs.com/ |
| **NASA Eyes** | NASA web apps | Browser 3D | Solar system, asteroids, exoplanets, Earth satellites, past eclipse app | Browser use; embedding terms not found **[uncertain]** | NASA | Great 3D spacecraft context | Not a local sky view | https://science.nasa.gov/eyes/ |
| **in-the-sky.org (Dominic Ford)** | Proprietary website | Web | Planetarium, sky charts, event calendar | Could not read the site (bot protection) **[uncertain]** | | Good events calendar (from memory) | | https://in-the-sky.org/ |
| **Heavens-Above (Chris Peat, Heavens-Above GmbH, hosted at DLR)** | Proprietary website | Web, Android app | Satellite passes (ISS, Starlink, Tiangong), sky charts, eclipses, planets, comets; user changes observing location | Not an embed | Own | Trusted for satellite passes | Not a renderer | https://www.heavens-above.com/ |
| **"Planetarium.js"** | Could not identify a maintained project by this name. npm "planetarium" is an unrelated ISC package last changed 2022 **[uncertain]** | | | | | | | https://registry.npmjs.org/planetarium |
| **three.js `Sky` object** | MIT | WebGL | Preetham daylight sky dome (Rayleigh, Mie, Sun position). No stars | Library | none | Free, proven daylight sky look | Stars, positions, eye model all ours to add | https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Sky.js |
| **Astronomy Engine (Don Cross)** | MIT | JS, Python, C, C#, Kotlin | Positions of Sun, Moon, planets; rise and set; phases; eclipses; transits; coordinate transforms (equatorial, horizontal...) | Library | Built-in theory | Exactly the math layer we need; permissive. Last push Jan 2025 | No rendering | https://github.com/cosinekitty/astronomy |
| **OpenSpace** | (not checked) | Native, dome-oriented | Professional astro-visualisation; 200 to 500 GB with data | Native app | Gaia DR3 etc | Planetarium domes | Not a web embed | https://www.pistack.xyz/posts/2026-06-14-self-hosted-digital-planetariums-stellarium-web-openspace-celestia/ |

**2025-2026 newcomers:** I did not find a significant new open web sky renderer in 2025-2026. The most active changes are inside existing projects (Stellarium Web Engine, Aladin Lite 3.9.x, WWT engine, Sky Map's new iOS version). **[uncertain]** My search budget ran out before I could look harder; worth a second pass.

**Star data choices (licences):**
- **Gaia:** CC BY-NC 3.0 IGO, non-commercial; commercial use needs ESA's terms. https://www.cosmos.esa.int/web/gaia-users/license
- **HYG v4.x (Hipparcos + Yale Bright Star + Gliese, about 120,000 stars):** CC BY-SA 4.0 (earlier versions CC BY-SA 2.5). Includes IAU official star names. Now hosted on Codeberg. https://codeberg.org/astronexus/hyg
- For a naked-eye and binocular app, HYG (or the Yale Bright Star Catalogue, about 9,000 stars) is enough. Gaia's billion stars are only needed for deep telescope zoom.

---

## 4) Recommendation: embed, build on a library, or build from scratch

### Option A: embed someone else's sky (iframe of stellarium-web.org, VirtualSky)
- Stellarium Web is a commercial product; I found no embed offer, only "licensing of the engine" by email (https://stellarium.com/about/).
- VirtualSky's terms are "educational and non-profit use" with no open licence file (https://virtualsky.lco.global/). A site with paying members may not fit.
- Either way visitors' browsers would talk to servers outside Canada, and we could not add the daytime "well" slider. **Not recommended.**

### Option B: fork or self-host Stellarium Web Engine
- **AGPL-3.0 consequences:** the engine's JavaScript and WebAssembly are sent to every visitor, which is "conveying" a copy, so we must offer the Corresponding Source of the engine to every visitor, free or paying. If we modify it, section 13 also requires a prominent offer of our modified source to all network users (https://www.gnu.org/licenses/agpl-3.0.html). Our own front-end code that is built together with the engine would very likely have to be AGPL too. Our Django back end, as a separate program talking over HTTP, would probably not (my reading, **not legal advice [uncertain]**).
- AGPL does **not** forbid charging members; it forbids keeping the engine code closed.
- **Data problem:** the default deep star data is Gaia, CC BY-NC. Showing it inside a paid membership could count as commercial use **[uncertain; ask ESA or a lawyer]**. Swapping to HYG or Hipparcos data avoids that.
- **Alternative:** buy Stellarium Labs' commercial licence. Price unknown; worth one email.
- Pros: best realism almost immediately; daylight and eye adaptation already done. Cons: licence load, heavy build chain, depends on one small company's direction.

### Option C (recommended): build on permissive libraries, write our own sky model
- **Positions:** Astronomy Engine (MIT).
- **Sky colour by day:** three.js `Sky` (MIT, Preetham model), or our own shader based on the Preetham paper.
- **What the eye can see:** our own implementation of Schaefer 1993/1998 (sky brightness plus eye threshold), written from the published equations, optionally with Crumey 2014's threshold. Do not copy Stellarium's GPL `Skybright.cpp` or Bogan's copyrighted JavaScript; equations and published methods are fine to reimplement **[uncertain: standard practice, not legal advice]**.
- **Stars:** HYG v4.4 (CC BY-SA 4.0: give credit; if we publish a modified star file, share it under the same licence).
- **Optional deep-zoom layer:** Aladin Lite (LGPL-3.0: using the unmodified library in our page is fine with our code staying ours; keep the Aladin logo; changes to Aladin itself must be shared). For data to stay in Canada, we would need to self-host the HiPS tiles; DSS images have STScI copyright terms **[uncertain]**.
- **Server:** everything renders in the visitor's browser, so the OVH VPS without a GPU is fine; Django only serves static files and star data.
- Licence consequence: our code can stay EarthLight's own; we just credit MIT/BSD/LGPL/CC BY-SA sources on an "About the data" page. Free visitors and paying members can get the same or different features without licence trouble.

### Option D: everything from scratch
- Possible but slow; positions of planets and the Moon are easy to get wrong. No benefit over C, since the libraries in C are permissive.

**Bottom line:** Option C, with Option B (commercial licence) as the fallback if Michael wants Stellarium-level realism quickly and the price is reasonable.

---

## 5) UX ideas worth copying

- **Time travel:** a time bar with "now" button and drag-to-scrub (Stellarium Web, Sky Guide, Star Walk's "time machine": https://starwalk.space/en ; https://www.fifthstarlabs.com/). Add step buttons: minute, hour, day, sidereal day.
- **AR "point your phone":** use `DeviceOrientationEvent`. On iPhone it needs `requestPermission()`, which only works over HTTPS and from a tap (https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent/requestPermission_static). Sky Map has a whole help page on why compass calibration "doesn't do what you think it does" (https://github.com/sky-map-team/stardroid); offer a "line up with the Moon or Sun" calibration instead of trusting the compass.
- **Location:** the Geolocation API asks permission and needs HTTPS; it uses GPS or Wi-Fi when available (https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API). IP lookup is the VPN-prone fallback. Heavens-Above's simple "Change your observing location" link is a good model (https://www.heavens-above.com/): show the place name clearly at the top, one tap to correct with a map or city search, remember it on this device.
- **Night mode:** a full red theme (Sky Guide: "preserve your dark-adapted eyesight", SkySafari red or dark themes: https://skysafariastronomy.com/). Make it cover every dialog and the keyboard area, not just the sky.
- **Search:** results that say "below the horizon now, rises at 21:14" with an arrow, rather than just jumping (Sky Map and Stellarium style).
- **Labels:** show labels based on zoom and brightness so the screen never fills up; constellation lines and names as toggles (VirtualSky and d3-celestial options).
- **Events:** eclipses, meteor shower peaks, Venus at greatest elongation, Moon close to planets (Star Walk and Sky Guide alerts). Visible Sky could tie these to EarthLight articles.
- **Daytime specials (unique to us):** the three-stop slider from 2.7, a "darkest part of the sky" marker, a Sun-safety ring, "Venus is visible right now if you know where: here", and the total-eclipse preview.
- **Light pollution:** one question (city / suburb / countryside) mapped to a Bortle class to set the night limit.
- **Offline:** Sky Guide's "made for wanderlust" offline use; a web app can cache star data so it works in the field.

---

## 6) Open questions for Michael

1. **Licence path:** are you happy with Option C (our own code on MIT/BSD/LGPL pieces), or should I email Stellarium Labs for a commercial-licence quote first?
2. **Paying members:** will Visible Sky be fully free, or will members get extras (deeper zoom, alerts, telescope mode)? This decides whether non-commercial data like Gaia is usable at all.
3. **Deep zoom:** do you want "zoom in" to stop at what eyes and binoculars see, or go on into real telescope photographs (Aladin Lite and HiPS images, which are large and mostly hosted in Europe unless we copy tiles to the VPS)?
4. **Data in Canada:** is it acceptable for visitors' browsers to load sky images from servers in France (CDS) or elsewhere, or must every file come from earthlight.ca?
5. **Tone of the myth:** is the reader wording in 2.7 the right voice, or do you want it shorter or more playful?
6. **Phones:** is AR "point your phone" a must for version 1, given it needs HTTPS (fine), a permission tap on iPhone, and compass calibration help?
7. **Accuracy claims:** are you comfortable showing model numbers like "your eye can see down to magnitude -4.4 here" with a note that they are estimates for an average 20/20 eye?

---

## Sources used (list)

Myth and history: https://cdn.centerforinquiry.org/wp-content/uploads/sites/29/1992/10/22165153/p79.pdf ; http://www.faqs.org/faqs/astronomy/faq/part2/section-15.html ; https://sten.astronomycafe.net/can-you-see-stars-from-the-bottom-of-a-well/ ; https://www.physlink.com/education/askexperts/ae591.cfm ; https://apps.dtic.mil/sti/citations/AD0000066 ; https://www.theblackvault.com/documentarchive/j-allen-hynek-papers/

Sky brightness and vision: https://en.wikipedia.org/wiki/Sky_brightness ; https://britastro.org/?p=623435 ; https://britastro.org/?p=623458 ; https://britastro.org/?p=577456 ; https://arxiv.org/html/2405.16465v1 ; https://arxiv.org/abs/2112.12673 ; https://arxiv.org/html/1405.4209 ; https://academic.oup.com/mnras/article/442/3/2600/1052389 ; https://arxiv.org/pdf/2202.01164 ; https://repository.lsu.edu/physics_astronomy_pubs/4833 ; https://bogan.ca/astro/optics/vislimit.html ; https://www2.arnes.si/~gljsentvid10/maglimit.html ; https://cta-redmine.irap.omp.eu/attachments/download/3619/1991PASP__103_1033K.pdf ; https://specsim.readthedocs.io/en/latest/api/specsim.atmosphere.krisciunas_schaefer.html ; https://en.wikipedia.org/wiki/Limiting_magnitude

Daytime observing: https://www.skyandtelescope.com/observing/how-to-see-sirius-in-the-daytime/ ; https://www.scientificamerican.com/article/how-to-see-stars-satellites-and-more-in-the-daytime-sky/ ; https://fourmilab.ch/images/venus_daytime/ ; https://www.universetoday.com/articles/astro-challenge-adventures-in-daytime-astronomy ; https://starwalk.space/en/news/astronomy-during-the-day

Neighbouring topics: https://en.wikipedia.org/wiki/Bortle_scale ; https://en.wikipedia.org/wiki/Color_index ; https://en.wikipedia.org/wiki/Astronomical_seeing ; https://eclipse.gsfc.nasa.gov/solar.html

Software and licences: https://github.com/Stellarium/stellarium ; https://github.com/Stellarium/stellarium/blob/master/src/core/modules/Skybright.cpp ; https://stellarium.org/ ; https://github.com/Stellarium/stellarium-web-engine ; https://stellarium.com/about/ ; https://stellarium.com/sky/ ; https://groups.google.com/g/stellarium/c/JUKJS8lasvI ; https://data.stellarium.org/surveys/hipslist ; https://github.com/CelestiaProject/Celestia ; https://virtualsky.lco.global/ ; https://github.com/slowe/VirtualSky ; https://github.com/cds-astro/aladin-lite ; https://github.com/ofrohn/d3-celestial ; https://worldwidetelescope.org/about/ ; https://docs.worldwidetelescope.org/webgl-reference/latest/freestanding-mode ; https://github.com/KDE/kstars ; https://github.com/sky-map-team/stardroid ; https://en.wikipedia.org/wiki/Google_Sky ; https://support.google.com/maps/answer/91511 ; https://skysafariastronomy.com/ ; https://starwalk.space/en ; https://www.fifthstarlabs.com/ ; https://science.nasa.gov/eyes/ ; https://www.heavens-above.com/ ; https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Sky.js ; https://github.com/cosinekitty/astronomy ; https://www.pistack.xyz/posts/2026-06-14-self-hosted-digital-planetariums-stellarium-web-openspace-celestia/ ; https://www.cosmos.esa.int/web/gaia-users/license ; https://codeberg.org/astronexus/hyg ; https://www.gnu.org/licenses/agpl-3.0.html ; https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent/requestPermission_static ; https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
