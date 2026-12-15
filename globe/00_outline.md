# The globe ("Google Earth at the site"): build outline

Compiled by Claude on 15 Dec 2026 from two research reports written overnight:
`01_globe_options.md` (globe engines, Google's terms and prices, alternatives) and `02_places_comments_privacy.md`
(the hit list's data, member comments, location privacy and law). Every fact below has its source there.
Nothing has been built. Items marked UNCERTAIN in the reports are still uncertain here.

## 1. The short answer

**Google Earth itself can't be put on the site.** Google's brand rules say Google Earth "may not be embedded online
or in apps", and the old Earth API was switched off on 12 Dec 2015.

**Google does sell an Earth-like 3D view** (3D Maps, or Photorealistic 3D Tiles drawn in CesiumJS), with conditions:
- **Cost:** free up to a monthly cap, then roughly US$600 a month at 100,000 views.
- **No storing:** nothing may be kept on our side.
- **No mixing:** no non-Google map may sit on the same page (EU accounts are exempt, Canadian ones are not).
- **Terms:** our own terms must point to Google's.
- **Privacy:** every view sends the visitor's IP address, and the area they're looking at, to Google.

**What we can have instead:** a globe of our own that looks like an Earth from space and zooms down to streets, served
from Canada, for a few dollars a month. A plain "Open in Google Earth" button on each place gives the Google look
whenever a visitor chooses it.

## 2. Recommended stack

| Part | Choice | Why |
|---|---|---|
| Globe engine | MapLibre GL JS v5, globe mode | Open source (BSD, to confirm); globe, terrain, 3D buildings, our own layers |
| Map data | Protomaps planet file (PMTiles, about 120 GB) on OVH Object Storage in Beauharnois | No charge for outgoing traffic; matches the Reel-Cut storage plan; stays in Canada |
| Imagery | NASA Blue Marble (far out) + Sentinel-2 cloudless 2016 (medium zoom) | Both free for commercial use; the 2018 and later Sentinel years are NOT |
| Terrain | A low-zoom Mapterhorn extract; NRCan HRDEM for Canada later | Self-hosted |
| 3D buildings | Extruded from OpenStreetMap / Overture heights | Simple boxes, free |
| Google look | "Open in Google Earth" link on every place | Zero cost; Google sees nothing unless the visitor clicks |

**Fallback while setting up:** the same globe using the free OpenFreeMap tiles (no key, no cookies, no service
guarantee, and the server's country is unknown). Switching later means changing one address.

**Optional extra:** a separate "Fly over in 3D" page with Google's photoreal tiles. It loads only after a click that
says "This view is served by Google", and has its own key with a daily cap and a budget alert. It could also run on
the member's own Google key, like Animate.

## 3. The three features

### 3.1 "Zoom in on me"
- Only on a button press. The browser asks permission; low accuracy is enough.
- **The position never leaves the device.** The globe flies to a rounded area (about 3 to 25 km), so a screenshot
  doesn't show your street. The button says "Your location stays on your device."
- **If the browser refuses:** type a city (from GeoNames, credited), or optionally "roughly where you are" from a local
  IP-to-city table on our own server (DB-IP Lite, credited), used once and never stored. Never a third-party IP
  service called from the browser.
- **This is the same need as Visible Sky's location step**, so one shared "where am I" component could serve both,
  including the VPN-correction flow.

### 3.2 The hit list of cool places
- **Base data:** Wikidata (public domain, fetched in batches and stored), with EarthLight's own short write-ups and
  "Read more" links to Wikipedia, Wikivoyage and official pages.
- **Avoid:** copying Wikipedia text (it needs credit and keeps its licence on any edits), UNESCO feeds (written
  permission needed), Atlas Obscura (link only) and Google Earth View images (embedding not allowed).
- **Other usable data:** Natural Earth (public domain), Parks Canada open data, GeoNames (credit), and OpenStreetMap
  points kept in their own table (their licence is share-alike).
- **Views:** clustered pins on the globe plus a plain searchable list, which also serves keyboards, screen readers
  and slow connections.
- **Member actions:** "add to my list" and "I've been" (both private by default), and "suggest a place" (moderated).
- **Curation:** editor's picks to start, plus member suggestions.
- **Neighbouring layers:** Government of Canada travel advisories, and dark-sky places, which tie in with Visible Sky.

### 3.3 Vacation comments with a location (hidden by default)
- **Why this needs care:** four place-and-time points identify 95% of people ("Unique in the Crowd"). Strava's privacy
  zones were reversed to find homes for 95% of active users. Snap Map and Instagram's Photo Map had similar troubles.
- **Proposed defaults:**
  1. No location unless the member chooses "show on globe". The choices are country, region (about 20 to 25 km,
     offered first) or town (about 3 to 5 km, the finest anyone can pick).
  2. Pins snap to the centre of a fixed grid square, never to random scatter (random scatter can be averaged away).
  3. The browser rounds before sending, so **the server never receives exact coordinates.** It stores only a
     short grid code, or a place name ID.
  4. Posts with a location are published "when I'm home" or after a delay (7 days by default, 24 hours at least).
     Trips show the month and year only.
  5. A home area kept only in the member's browser gives a warning: "this looks like your home area".
  6. On the public globe, a cluster shows only when posts from at least 3 different members share a square.
  7. No trails: never join one member's posts with lines, and cap located posts per month.
  8. Every photo goes through the existing Photo Privacy step (GPS and camera details removed).
  9. **No location at all on posts about protests or actions.**
- **Deletion:** removing a location is a real delete. Closing an account removes all located posts. The privacy
  notice says how long backups keep deleted posts.
- **Moderation:** a report button on every comment and place, a takedown queue, a 24-hour target for urgent reports,
  extra review for posts that name people or small businesses, and a log of what was removed.
- **Storage:** plain fields to start: a short text grid code with an index, and the chosen level. No GeoDjango or
  SpatiaLite, which would add system libraries to both the server and the Mac for precision we deliberately don't keep.

## 4. Law and risk (research, not legal advice)
- **Privacy law:** location is sensitive information under PIPEDA and BC PIPA. It needs a separate, clear opt-in and
  can never be a condition of membership. Bill C-36, which would replace PIPEDA's private-sector part, was tabled in
  June 2026 (its status is not checked).
- **Online harms:** the Online Harms Act died in January 2025. The Safe Social Media Act (C-34, June 2026) applies only
  above a user threshold that hasn't been set. EarthLight is very likely below it.
- **Defamation:** Pritchard v. Van Nes (BCSC 2016) made a page owner liable for others' comments she knew about and
  left up. Rule: the hit list is about places, not people; act quickly on credible complaints.
- **Data demands:** the Lawful Access bill (C-22, March 2026) would allow "information demands" on suspicion alone.
  The best protection is not holding the data: round in the browser, keep IP logs short, and publish a short note on
  how we answer legal demands.
- **Open point:** OVHcloud is a French group. Whether foreign law can reach its Canadian subsidiary wasn't researched.

## 5. Phased build (proposal)
1. **Globe and zoom in on me:** MapLibre globe on OpenFreeMap tiles, NASA Blue Marble, the "zoom in on me" button with
   in-browser rounding, and the "Open in Google Earth" link. Public page; no member data.
2. **Hit list:** the Place table seeded from Wikidata, our write-ups, clustered pins and a list view, and private
   "my list".
3. **Self-hosting:** Protomaps planet file and imagery moved to OVH Object Storage in Beauharnois.
4. **Vacation comments:** the privacy defaults above, the delay, the crowd rule, moderation and the privacy notice
   text (worth a lawyer's hour first).
5. **Optional:** the Google 3D fly-over page.

Each phase is a script with check / apply / undo, tested on the clone first, and recorded in the Manual.

## 6. Questions for Michael (merged from both reports)
1. How much do you want Google's photoreal look, compared with keeping views private and in Canada? Is the "Open in
   Google Earth" link enough, or do you also want the optional fly-over page?
2. Expected visits to the globe a month: 1,000, 10,000 or 100,000? (This changes Google's price a lot.)
3. Where to keep the 120 GB map file: OVH Object Storage (recommended), a bigger server, or a world map with less
   detail plus full detail for Canada?
4. Rounding for "zoom in on me" and for comments: region (about 20 to 25 km) by default and town (3 to 5 km) at the
   finest? Or country only at launch?
5. Should logged-out visitors see member posts at all (as clusters of 3 or more), or members only?
6. Is "publish when I'm home or after 7 days" (24 hours at least) acceptable?
7. Forbid locations on protest and action posts entirely?
8. Our own write-ups plus links, or short Wikipedia excerpts with their licence notice?
9. Who chooses the places: you alone, or named member editors? How many to launch with?
10. Allow a local IP-to-city table for "roughly where you are", or only "type your city"?
11. How long are web server logs (with IP addresses) kept today? Shortening them may be the biggest single privacy gain.
12. A one-hour BC privacy and media lawyer review of the consent wording, takedown process and legal-demand policy?
13. Write to DarkSky International and UNESCO for permission to use their lists, or rely on Wikidata and links?

## 7. Still to check (the search allowance ran out)
- Google 3D Maps' exact price per 1,000 views; whether Esri's free tier allows a paid-membership site; EOX's price for
  recent Sentinel-2 years; the size of a low-zoom terrain extract and of Blue Marble tiles; OpenFreeMap's server
  country and log retention; MapLibre's exact licence; the status in Parliament of C-22, C-34 and C-36.
