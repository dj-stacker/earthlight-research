# Globe project, slice 2: places data, member comments, location privacy and law

Research date: 15 Dec 2026 (overnight). Research only, nothing built.
Scope: the three globe features ("zoom in on me", a "hit list" of places, geo-located member vacation comments hidden by default), seen from the angles of data sources, licences, privacy design, Canadian law and Django.

Marking used below: **[confirmed]** means read on the source page; **[reported]** means taken from a search summary or a secondary article; **[uncertain]** means I could not confirm it, or it is my reading and needs a lawyer or a second look.

---

## 1) Summary

- **Best core data source: Wikidata.** Its structured data is CC0 (public domain), so we can copy names, coordinates, UNESCO IDs and heritage flags into our own database with no share-alike strings. The public query service allows 60 seconds of query time per minute per client and 5 parallel queries per IP, so we should run a few batch queries offline and store the results, never query live from visitors' browsers. Sources: https://www.wikidata.org/wiki/Wikidata:Licensing , https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual
- **Text excerpts are the licence trap.** Wikipedia and Wikivoyage text is CC BY-SA 4.0: showing a paragraph is allowed, but needs a link, a licence notice, a note if we changed it, and our edits become CC BY-SA too. Safest pattern: our own one-line blurb (our copyright) plus a "Read more on Wikipedia/Wikivoyage" link. Sources: https://en.wikipedia.org/wiki/Wikipedia:Reusing_Wikipedia_content , https://en.wikivoyage.org/wiki/Wikivoyage:Copyleft
- **OpenStreetMap is usable but share-alike (ODbL).** A rendered map is a "Produced Work" we can licence as we like, but if we pull OSM points into our own database and mix them with ours, that combined database may have to be offered under ODbL. Keep OSM data in a separate table, never merged with member data. Source: https://osmfoundation.org/wiki/Licence/Community_Guidelines/Produced_Work_-_Guideline
- **Avoid: UNESCO's own feeds, Atlas Obscura, Google Earth View images.** UNESCO says republication of its data needs prior written permission (get the list from Wikidata instead). Atlas Obscura terms could not be read (403), so treat it as "link only, never copy". Google says Earth imagery may not be embedded online, only a handful of static images for non-commercial use with attribution, so Earth View pictures should not be reused as globe content.
- **Location is sensitive personal information in Canada.** The OPC's Tim Hortons app finding (2022) is the clearest Canadian precedent: granular location data "can be highly sensitive", and it reveals home, work and travel. Re-identification research shows that 4 random place-time points identify 95% of people in a 1.5 million person dataset, and that home plus work at city-block level makes most people unique.
- **Design answer:** hidden by default, coarse by default (about 5 km cells, never finer than about 1 km), snapped to a fixed grid (not random noise), posting delayed until the member is home, dates shown as month only, raw coordinates never stored on the server, EXIF stripped on upload, easy hard delete.
- **Law, short form:** BC PIPA probably governs most of what EarthLight does, PIPEDA applies to personal information crossing borders; both need consent fit for sensitive data and deletion when no longer needed. The Online Harms bill died in Jan 2025; its successor, the Safe Social Media Act (Bill C-34, June 2026), only covers services above a user threshold not yet set. The Lawful Access Act (Bill C-22, March 2026) is the bigger risk for a protest-friendly site: low-threshold demands for subscriber data and possible metadata retention duties. The best defence is to hold as little location data as possible. BC case law (Pritchard v. Van Nes) says a page owner can be liable for others' defamatory comments they know about and leave up, so place reviews need a report button and a takedown routine.

---

## 2) Hit-list data sources and licences

| Source | What it gives us | Licence / terms | Practical limits | Consequence for EarthLight | Source URL |
|---|---|---|---|---|---|
| **Wikidata** (structured data) | Names in many languages, coordinates (P625), images (P18), heritage designation (P1435), UNESCO ID (P757), links to Wikipedia/Wikivoyage | **CC0** for main/Property/Lexeme namespaces; other namespaces CC BY-SA 4.0 [confirmed] | Query service: 60 s hard timeout; 60 s of processing per 60 s per client (user agent + IP); 30 error queries/min; 5 parallel queries per IP; must send a good User-Agent [confirmed]. Since 9 May 2025 scholarly articles are split to a second endpoint; query.wikidata.org holds the "main" graph, which is what we need [reported] | Best backbone. Copy freely into our DB. Run batch queries monthly, store results. Credit is not required but polite | https://www.wikidata.org/wiki/Wikidata:Licensing ; https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual ; https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_graph_split ; https://www.wikidata.org/wiki/EntitySchema:E142 |
| **Wikipedia** (text and geotags) | Article summaries; "articles near a point" search | Text CC BY-SA 4.0: attribute (link), licence notice, indicate changes, share-alike on modifications [confirmed]. Same rules for short excerpts [confirmed] | GeoData API: radius 10 to 10,000 m, up to 500 results per call (5,000 for bots) [confirmed]. Wikimedia User-Agent policy requires a descriptive agent with contact details, or requests may get 403 [confirmed] | Prefer our own blurb plus a link. If we show an excerpt, add "From Wikipedia, CC BY-SA 4.0" with links, and do not edit it | https://en.wikipedia.org/wiki/Wikipedia:Reusing_Wikipedia_content ; https://www.mediawiki.org/wiki/Extension:GeoData ; https://foundation.wikimedia.org/wiki/Policy:User-Agent_policy |
| **Wikivoyage** | Travel-guide text ("see", "do", listings with coordinates) | CC BY-SA 4.0, attribution and share-alike [confirmed] | Same Wikimedia API rules | Link out; do not copy guide text into member comments or our pages | https://en.wikivoyage.org/wiki/Wikivoyage:Copyleft |
| **UNESCO World Heritage Centre** | Official list, descriptions, KML/XLS/XML feeds | Republication of UNESCO/WHC data needs **prior written authorization**; specific XML feeds need a subscription and licence, implying a fee; link back required [reported, page returned 403 to me]. Some WHC material is under CC BY-SA 3.0 IGO or CC BY-NC-SA 3.0 IGO, item by item [reported] | Site blocks automated fetches (403 to my tool) | Do **not** pull UNESCO feeds. Get the list of sites and IDs from Wikidata (P757), and link each site to its whc.unesco.org page | https://whc.unesco.org/en/faq/125/ ; https://whc.unesco.org/en/syndication/ ; https://whc.unesco.org/en/licenses |
| **OpenStreetMap** tourism tags | tourism=attraction, viewpoint, museum, artwork, picnic_site, camp_site, etc. | **ODbL**: credit OSM; "If you alter or build upon our data, you may distribute the result only under the same license" [confirmed]. Maps/images are usually Produced Works; but publishing a Produced Work can trigger a duty to offer the derived database under ODbL [confirmed] | Very large and uneven; "attraction" is a loose tag | Good for a "nearby viewpoints" layer. Keep in its own table, never mixed with member data, show "© OpenStreetMap contributors" | https://www.openstreetmap.org/copyright ; https://osmfoundation.org/wiki/Licence/Community_Guidelines/Produced_Work_-_Guideline ; https://wiki.openstreetmap.org/wiki/Key:tourism |
| **GeoNames** | Place names, populated places, features | **CC BY**; commercial use allowed; credit GeoNames with a link [confirmed] | Free web service: 10,000 credits/day, 1,000/hour per application [confirmed] | Useful for place-name lookup ("nearest town") so members can label a post without coordinates. Download the dump, do not call the API live | https://www.geonames.org/export/ |
| **Natural Earth** | Country borders, coastlines, populated places, at small scales | **Public domain**, no permission or credit needed [confirmed] | Small-scale only | Ideal for the globe's base layers and country outlines | https://www.naturalearthdata.com/about/terms-of-use/ |
| **Parks Canada / NRCan** | National park and park reserve legal boundaries (Shapefile, WMS, ESRI REST) | **Open Government Licence - Canada**; attribution mandatory, default wording "Contains information licensed under the Open Government Licence – Canada." [confirmed] | None stated | Good fit for a Canada-first list ("every national park"). Add the OGL line to the credits page | https://open.canada.ca/data/en/dataset/9e1507cd-f25c-4c64-995b-6563bf9d65bd ; https://open.canada.ca/en/open-government-licence-canada |
| **US National Park Service API** | Parks, places, alerts, things to do | Free key via api.data.gov [reported]; data licence wording not confirmed (most NPS content is US federal and generally public domain, but some photos are credited to others) [uncertain] | Default 1,000 requests/hour per key [reported] | Optional. Pull once into our DB; check each image's credit before showing | https://www.nps.gov/subjects/developer/get-started.htm ; https://www.nps.gov/subjects/developer/guides.htm |
| **DarkSky International** places | Certified dark-sky parks, reserves, sanctuaries, communities, urban night-sky places | No open-data licence found; site returned 403 [uncertain]. Over 270 places worldwide [reported] | No API found [uncertain] | Fits EarthLight's environmental theme. Facts (name, location, designation) are not copyrightable as such, but their descriptions are. Best: use Wikidata items for these places, link to darksky.org, or ask DarkSky for permission | https://darksky.org/what-we-do/international-dark-sky-places/ ; https://en.wikipedia.org/wiki/DarkSky_International ; https://darksky.org/news/250-international-dark-sky-places/ |
| **Atlas Obscura** | Unusual places, editorial text, member submissions | Terms page returned 403; could not read the scraping clause [uncertain]. robots.txt reportedly blocks GPTBot [reported]. Assume no copying | n/a | **Do not scrape or copy.** Fine to link to a place page in an editor's note | https://atlasobscura.com/adventures/terms ; https://www.atlasobscura.com/robots.txt |
| **Google "Earth View"** | About 2,500 curated satellite images (Chrome extension) | Google: Earth "may not be embedded online", but "a handful of static images, with proper attribution, for non-commercial purposes" is allowed; attribution always required [confirmed] | earthview.withgoogle.com now redirects to the Chrome Web Store [confirmed] | Inspiration only. Do not use the images as hit-list art. EarthLight is a business (memberships), so "non-commercial" is doubtful [uncertain] | https://about.google/brand-resource-center/products-and-services/geo-guidelines/ ; https://chromewebstore.google.com/detail/earth-view-from-google-ea/bhloflhklmhfpedakmangadcdofhnnoh |
| **Gov. of Canada travel advisories** (neighbouring topic) | Risk level for 230 destinations, JSON feeds | Open Government Licence - Canada [reported] | Feeds at data.international.gc.ca/travel-voyage/index-alpha-eng.json and index-updated.json [reported] | Nice safety touch: show the current advisory level on any hit-list place outside Canada, with a link to travel.gc.ca | https://open.canada.ca/data/en/dataset/bef2ebb3-ca9a-485f-aaff-5dc36eb89426 ; https://travel.gc.ca/en/travelling/advisories/explained |

### How to curate the hit list

1. **Seed from Wikidata in themed batches** (UNESCO natural sites, Canadian national parks, dark-sky places, famous viewpoints). Store: Wikidata ID, name, coordinates, theme, link to Wikipedia/Wikivoyage, image file name from Wikimedia Commons (each Commons image has its own licence, check per file) [uncertain about how many Commons images carry share-alike].
2. **Editor's picks layer:** Michael (or a staff editor) writes a short original blurb for each pick. Our own text avoids CC BY-SA entirely. Aim for quality: 50 to 200 picks to start, not 50,000 points.
3. **Member suggestions:** a "suggest a place" form that asks for a public place name plus a Wikidata or Wikipedia link (or a map pin on a public landmark), a reason, and a theme. Suggestions go to a moderation queue, never straight to the globe. Reject private homes, private land, sacred or sensitive sites the community asks to keep quiet, and anything that would bring crowds to fragile habitat (a known problem with geotagged nature photos) [uncertain, no source fetched for the crowding point].
4. **Metadata per place:** theme tags, accessibility notes if known, "free to visit" flag, travel-advisory level (auto), date last checked, source and licence field (so credits pages can be generated).
5. **Credits page:** list Wikidata (CC0, courtesy credit), OSM (ODbL, required), GeoNames (CC BY, required), OGL-Canada (required), Natural Earth (optional), Wikipedia/Wikivoyage when excerpts are shown.

---

## 3) Location-privacy design

### 3.1 What the research says (why this matters)

- **Few points identify people.** "Four spatio-temporal points taken at random" uniquely identify 95% of 1.5 million people in 15 months of mobile data; uniqueness falls only slowly as data gets coarser (a power function). https://pmc.ncbi.nlm.nih.gov/articles/PMC3607247 [confirmed via abstract summary]
- **Home and work give people away.** With home/work known at census-block level the median "anonymity set" is 1 person; at census tract it is 21; at county it is 34,980. https://crypto.stanford.edu/~pgolle/papers/commute.html [confirmed]
- **Top 2 or 3 places identify people.** Zang and Bolot (MobiCom 2011): a person's top two or three locations (home, work, then school/shopping) often make small anonymity sets. https://api.openalex.org/works/doi:10.1145%2F2030613.2030630 [reported]
- **Privacy circles can be reversed.** Strava's "endpoint privacy zones" were defeated with school geometry: homes found within a few metres with 84% success overall and 95.1% for active users (23 million activities, 3 million users). https://www.usenix.org/conference/usenixsecurity18/presentation/hassan ; https://cs.illinois.edu/news/you-can-run-can-you-hide [reported]
- **Repeated random noise averages out.** "Geo-indistinguishability" adds planar Laplace noise to a location (Andrés et al., CCS 2013). It is sound for a single report, but if each post from the same place gets fresh noise, the average of many posts points back to the true spot. https://arxiv.org/abs/1212.1984 [noise method confirmed; the averaging point is standard reasoning, not quoted from the paper]
- **The OPC's view:** the Tim Hortons app vendor could "infer where a User's home and place of work were located, and when the User was travelling (i.e., when the device was more than 100 km from the inferred home)", and trips to a clinic can reveal illness. https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2022/pipeda-2022-001 [confirmed]

### 3.2 What went wrong elsewhere (lessons)

| Service | What happened | Lesson for us | Source |
|---|---|---|---|
| Strava Global Heatmap (2017 to 2018) | Aggregated runs showed military bases and patrol routes; privacy zones were opt-in, not default | Aggregates leak too; defaults matter more than settings | https://techcrunch.com/2018/01/29/us-military-reviewing-tech-use-after-strava-privacy-snafu ; https://www.theregister.com/2018/01/29/strava_heatmap_military_base_locations/ |
| Strava, after | Heatmap opt-out moved to front of privacy page, still opt-out; later "hide start/end up to 1 mile" and "hide map" controls | A fixed hidden radius around a known point is weak; coarse cells are better | https://www.engadget.com/2018-03-01-strava-simplified-opt-out-heat-map.html ; https://road.cc/content/tech-news/strava-adds-privacy-features-hiding-data-285549 |
| "StravaLeaks" (Le Monde, Oct 2024) | Bodyguards' public runs revealed private movements of Macron, Biden, Trump, Putin | One person's posts expose the people with them; travel companions matter | https://www.theregister.com/2024/10/29/macron_location_strava/ ; https://fortune.com/2024/10/29/biden-trump-harris-confidential-movements-fitness-app-strava-le-monde/ |
| Snapchat Snap Map (June 2017) | Live friend-location map called "creepy" and "dangerous"; police urged Ghost Mode for kids. Ghost Mode was default once a user opened the map | Hidden-by-default is right, but people still need clear warnings | https://www.techsafety.org/blog/2017/7/6/whats-the-deal-with-snap-map ; https://globalnews.ca/news/3554398/snapchats-new-map-feature-could-be-tracking-you-all-the-time |
| Instagram Photo Map (removed 2016) | Map of where a user's photos were taken; early versions added photos automatically when location was on | Never auto-map old content; each post's location is a fresh, explicit choice | https://www.macrumors.com/2016/09/07/instagram-phasing-out-photo-maps/ ; https://www.engadget.com/2016/09/06/instagram-drops-photo-maps/ |
| Instagram Map (Aug 2025) | New friend map drew backlash; old location-tagged posts showed on the map; US senators asked Meta to drop it. Meta says sharing is off by default | Showing old posts on a new map breaks expectations; announce and re-ask before mapping existing content | https://www.nbcnews.com/tech/tech-news/instagram-maps-feature-raises-privacy-concerns-some-users-rcna223706 ; https://www.engadget.com/social-media/adam-mosseri-says-people-are-confused-about-how-the-instagram-map-works-184736070.html |
| Flickr geofences (2011) | Users can draw private zones (home, school); Flickr picks the most private of overlapping settings; but EXIF in original files still carried GPS, and the feature was shown to be leaky | Strip EXIF on our side; "most private setting wins" is a good rule | https://blog.flickr.net/en/2011/08/30/introducing-geofences-on-flickr ; https://petapixel.com/2011/08/31/flickrs-geofence-feature-not-as-secure-as-one-might-think/ |
| Please Rob Me (2010) | Site listed "Recent Empty Homes" from public Foursquare check-ins; a New Hampshire ring burgled about 50 homes using Facebook check-ins | Real-time "I'm away" posts are the burglary risk; delay posting | https://techcrunch.com/2010/02/17/please-rob-me-makes-foursquare-super-useful-for-burglars ; https://www.npr.org/2010/02/25/124043295/web-posts-may-make-you-vulnerable-to-crime |
| Burglary surveys | Nationwide poll: 35% of burglary victims had posted about a trip away. The often quoted "78% of burglars use social media" comes from a small ex-burglar survey [uncertain quality] | Use as a talking point only, not hard evidence | https://www.nationwide.co.uk/media/news/the-dark-night-complacent-brits-risk-becoming-victims-of-bad-man-and-robbing-as-winter-draws-in ; https://marieclaire.co.uk/life/burglar-tools-527844 |
| GiveSendGo (Feb 2022) | Hack leaked about 90,000 "Freedom Convoy" donors with names, emails, ZIP/postal codes and IP addresses | For a protest-friendly site, any stored location is a breach and doxxing risk, whichever side the members are on | https://haveibeenpwned.com/Breach/GiveSendGo ; https://techcrunch.com/2022/02/14/freedom-convoy-donor-leak-givesendgo/amp/ |

### 3.3 Precision levels (geohash)

Geohash cell sizes at the equator (cells get narrower east-west toward the poles). At Vancouver's latitude (about 49° N) the east-west width is about 0.66 times the equator figure (cos 49°, my arithmetic).

| Geohash length | Cell at equator (W x H) | Approx. at 49° N (W x H) | Max error (±) | Suitable for |
|---|---|---|---|---|
| 3 | 156 km x 156 km | ~102 km x 156 km | ±78 km | "Somewhere in the Okanagan" |
| 4 | 39.1 km x 19.5 km | ~26 km x 19.5 km | ±20 km | Region / large city. **Public default for the map** |
| 5 | 4.89 km x 4.89 km | ~3.2 km x 4.9 km | ±2.4 km | Town / district. **Finest level shown to anyone** (member opt-in) |
| 6 | 1.22 km x 0.61 km | ~0.8 km x 0.6 km | ±0.61 km | Neighbourhood. Hit-list places only, never member posts |
| 7 | 153 m x 153 m | ~100 m x 153 m | ±76 m | A building block. Never for members |
| 8 | 38.2 m x 19.1 m | ~25 m x 19 m | ±19 m | A house. Never for members |

Sources: https://www.movable-type.co.uk/scripts/geohash.html ; https://en.wikipedia.org/wiki/Geohash [table values confirmed via search summaries of both pages]

Plain decimal rounding, for comparison: one degree of latitude is about 111 km, so 1 decimal place is about 11 km and 2 decimal places about 1.1 km north-south (general geography fact, not fetched).

### 3.4 Proposed defaults

1. **Location hidden by default.** A new vacation comment has no location until the member chooses "show on globe". Even then the member chooses a level: country, region (geohash 4), or town (geohash 5). Default choice offered: region.
2. **Snap, do not jitter.** Store and show the **centre of the geohash cell**, the same point every time for that cell. This avoids the averaging attack on random noise and avoids pins landing in lakes or on someone's house.
3. **Name instead of pin where possible.** Let the member pick "Tofino, BC" from GeoNames, and store only that place's ID and the cell, never their GPS fix.
4. **Never store raw coordinates on the server.** If the browser's location is used to help pick a place, do the rounding in the browser before sending. The server only ever receives a geohash prefix (length 3 to 5) or a GeoNames ID.
5. **Delayed posting ("post after I'm home").** Default: the post is saved as a draft and published either when the member taps "I'm home" or after a delay they pick (default 7 days, minimum 24 hours for anything with a location). Show trip dates as month and year only ("July 2026"), never days.
6. **Home is never mapped.** Block posts whose cell matches the member's own home region, using a check that runs in the browser: the member can set a "home area" stored only in their own browser (localStorage), and the page warns "this looks like your home area" before posting. The server never learns the home area. (If localStorage is cleared the warning just stops appearing, which fails safe enough.) [design proposal]
7. **Crowd threshold for the public view.** On the public globe, show a member-post cluster only when a cell holds posts from at least 3 different members; single posts appear only to logged-in members, or only to the poster's chosen circle. [design proposal; k-anonymity style, numbers to be decided]
8. **No movement trails.** Never draw lines between one member's posts, never show "places this member has been" on a profile map, and rate-limit how many located posts one member can publish per month (for example 10) to stop a trail building up. (Instagram Photo Map lesson.)
9. **Photos:** run every upload through the existing Photo Privacy tool server-side (strip EXIF including GPS, camera serial, owner name) even if the member already stripped it. EFF notes photo metadata can include "the exact time and location where the photo was taken, and even your name" https://ssd.eff.org/module/attending-protest [confirmed]. Also warn about visible clues (street signs, licence plates, faces of others).
10. **Protest events are a separate case.** If a member writes about a protest, the location field should be off and locked, or limited to country/region, and faces blurred or consent obtained (EFF guidance, same URL). Consider a simple rule: no member-supplied location on posts tagged "protest" or "action".

### 3.5 What is stored (data model sketch, not code)

| Field | Stored? | Notes |
|---|---|---|
| Raw latitude/longitude of the member | **No** | Rounded in the browser |
| Geohash prefix (3, 4 or 5 chars) | Yes, on posts that opt in | One column, indexable with a plain text prefix index |
| Chosen display level | Yes | country / region / town |
| GeoNames place ID and name | Optional | For the label "near Tofino" |
| Trip month/year | Yes | No exact dates |
| Publish-after timestamp | Yes, until published | Then can be cleared |
| Member's home area | **No** | Browser only |
| Browser geolocation fixes for "zoom to me" | **No** | Used in the browser only; never sent |
| IP-based location | **No** for comments | If used for "zoom to me" fallback, do the lookup locally on the server and discard immediately (see feature 1) |
| Server access logs with IPs | Already exists | Keep short; this is the thing that links an account to a real location. Check current log retention |

### 3.6 Deletion and retention

- Member can delete a located post or just remove its location at any time; removal is a **hard delete** of the geohash field, not a hidden flag.
- When an account is closed, delete all located posts (or strip their location and anonymise them, if Michael prefers to keep the text).
- Backups: located posts will also live in nightly backups and the off-server copy. Write down how long backups keep deleted data (for example 30 days) and say so in the privacy notice. BC PIPA s.35 asks for destruction "as soon as it is reasonable to assume" the purpose is no longer served (with a one-year minimum only for information used to make a decision about the person) https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 [confirmed summary].
- Drafts waiting for "post after I'm home" that are never published: delete after, say, 90 days.

---

## 4) Legal notes and risks (not legal advice; check with a BC lawyer)

### 4.1 Which privacy law applies
- **BC PIPA** covers private organisations in BC, but "does not apply" where PIPEDA applies (s.3(2)(c)) https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 [confirmed].
- **PIPEDA** applies, even in BC, to "transactions involving personal information transferred across borders" https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/r_o_p/prov-pipeda/ [confirmed]. EarthLight's members outside BC and the server in Quebec mean both laws may touch us [uncertain which dominates; plan to meet both].
- **Coming:** Bill C-36, Protecting Privacy and Consumer Data Act, introduced 15 June 2026 to replace PIPEDA Part 1; would add a private right of action and a new regulator https://www.dlapiper.com/en/insights/publications/2026/06/canada-tables-bill-c36-the-protecting-privacy-and-consumer-data-act [reported; status in Parliament as of Dec 2026 not checked].

### 4.2 What the rules require for location
- Location is "highly sensitive" when granular (Tim Hortons finding, URL above) [confirmed].
- OPC consent guidance: **express consent** is needed when information is sensitive, outside reasonable expectations, or carries a meaningful risk of significant harm; and "Individuals cannot be required to consent to the collection... beyond what is necessary to provide the product or service" https://www.priv.gc.ca/en/privacy-topics/collecting-personal-information/consent/gl_omc_201805/ [confirmed]. So: location must be a separate, clear opt-in, never a condition of membership.
- PIPEDA 5(3) "reasonable person" test and "no-go zones" (for example collection that risks significant harm) https://www.priv.gc.ca/en/privacy-topics/collecting-personal-information/consent/gd_53_201805/ [confirmed].
- PIPA: implicit consent only where the purpose is obvious; security duty in s.34 (URL above) [confirmed].
- Tim Hortons also faulted a vague vendor contract allowing resale of "de-identified" location data, and the lack of a privacy programme (OPC URL above). Lesson: no third-party map or analytics scripts that see member locations.

### 4.3 Online Harms and moderation duties
- Bill C-63 (Online Harms Act) died at prorogation on 6 Jan 2025 https://en.wikipedia.org/wiki/Online_Harms_Act [reported].
- **Bill C-34, Safe Social Media Act**, introduced 10 June 2026: duties to act responsibly, protect children, and take down certain content (intimate images, child sexual content) within 24 hours; regulator would be a Digital Safety Commission https://www.lexpert.ca/news/technology-law/laws-rebooted-online-harms-act-and-safe-social-media-act/394705 [confirmed from article]. It applies to "regulated" services whose user numbers meet a threshold left to regulations https://mgeist.substack.com/p/the-law-to-be-named-later-bill-c ; https://www.dlapiper.com/en-us/insights/publications/2026/06/an-overview-of-canadas-safe-social-media-act [reported]. EarthLight is very likely under any threshold, but could be designated [uncertain]. Not law yet as of this research [reported].
- The speech half returned as the Combatting Hate Act (C-9), which one tracker says is now law https://reclaimthenet.org/bill/ca-bill-c63-online-harms [reported; uncertain, confirm on LEGISinfo].
- Good practice anyway: report button on every comment and place, takedown queue, a 24-hour target for urgent reports.

### 4.4 Defamation via place reviews and comments
- **Pritchard v. Van Nes, 2016 BCSC 686:** a page owner was liable for defamatory comments by others on her page because she knew of them and did not remove them, and "ought to have anticipated" them https://globalfreedomofexpression.columbia.edu/cases/pritchard-v-van-nes/ ; https://ablawg.ca/2016/05/18/pritchard-v-van-nes-imposing-liability-on-perpetrator-zero-of-defamatory-facebook-posts-gone-viral/ [reported]. Risk: a member review saying "this lodge's owner is a crook" on a hit-list place.
- **Crookes v. Newton, 2011 SCC 47:** a bare hyperlink is not publication of what it links to https://globalfreedomofexpression.columbia.edu/cases/crookes-v-newton/ [reported]. Linking out to sources is low risk.
- **BC Protection of Public Participation Act (2019)** lets defendants ask to dismiss lawsuits that target expression on public-interest matters https://cbabc.org/BarTalk/Articles/2020/June/Columns/The-Protection-of-Public-Participation-Act [reported]; but in **Peterson v. Deck, 2021 BCSC 1670** a patient's online reviews of a surgeon cost $30,000 and the anti-SLAPP motion failed https://pushormitchell.com/2021/09/28/online-complaints-defamation-and-the-application-of-the-protection-of-public-participation-act/ [reported].
- Practical rule: the hit list is about places, not people or businesses. Comments naming individuals or small businesses get extra review; remove promptly on a credible complaint; keep a log of what was removed and when.

### 4.5 The protest angle: data demands and keeping the server dull
- Protesters' locations reveal political opinion, associations and routines; EFF warns photos online can let "law enforcement or vigilantes" track people down https://ssd.eff.org/module/attending-protest [confirmed].
- **Existing Canadian tools:** preservation demands (Criminal Code s.487.012) and production orders (s.487.014) can be served on any "person" holding data https://laws-lois.justice.gc.ca/eng/acts/c-46/section-487.012.html ; https://laws-lois.justice.gc.ca/eng/acts/c-46/section-487.014.html [reported]. **R v Spencer, 2014 SCC 43:** reasonable expectation of privacy in subscriber information; police generally need a warrant or order https://en.wikipedia.org/wiki/R_v_Spencer [reported].
- **Lawful Access Act, Bill C-22** (first reading 12 March 2026, split from Bill C-2): "information demands" on a "reasonable grounds to suspect" standard; production orders for subscriber information; "electronic service provider" defined very broadly; designated "core providers" may have to retain metadata, including location, for up to a year https://blog.privacylawyer.ca/2026/03/lawful-access-is-back-part-1-is-much.html ; https://en.wikipedia.org/wiki/Lawful_Access_Act [reported]. Still before Parliament as of Nov 2026 per https://thehub.ca/2026/11/18/parliament-today-strong-borders-act-back-before-the-house/ [reported; which bill is "back before the House" needs checking].
- **What reduces our exposure:** what we never collect cannot be demanded or leaked. Google's own answer to geofence warrants was to move Location History onto devices; by July 2025 it "can no longer respond to geofence warrants based on Location History data" https://www.americanbar.org/groups/criminal_justice/resources/magazine/2024-summer/geofence-warrants-headed-extinction ; https://iapp.org/news/b/google-takes-steps-to-protect-location-history [reported]. Same idea for us: round in the browser, keep IP logs short, no precise location columns, publish a short transparency note on how we handle legal demands.
- **Data stays in Canada:** good, but OVHcloud is a French group; whether foreign laws can reach its Canadian subsidiary was not researched here [uncertain].

---

## 5) Feature outlines

### Feature 1: "Zoom in on me"
- **Primary method:** browser Geolocation API, only on a button press (never on page load). Requires HTTPS and a permission prompt https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API [confirmed]. Use low accuracy (do not set enableHighAccuracy): a city-level view is all we need.
- **Privacy rule:** the coordinates stay in the browser. The globe flies to them; nothing is sent to the server, nothing logged. Say so next to the button: "Your location stays on your device."
- **Round before use:** fly to a geohash-4 or 5 cell centre, not the exact fix, so a screenshot or screen-share does not show the member's street.
- **Fallback if denied:** let the member type a city (GeoNames lookup), or offer IP-based "roughly where you are". If IP lookup is used, do it with a local database on our server (DB-IP City Lite is CC BY 4.0 and needs a link to DB-IP; MaxMind GeoLite2 needs an account, licence key and EULA) and do not store the result https://github.com/sapics/ip-location-db ; https://www.maxmind.com/en/geolite [reported]. Never call a third-party IP API from the browser (it would leak the visitor's IP abroad).
- **Permissions-Policy header:** allow geolocation only for our own origin https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API [confirmed].
- **Accessibility:** the button must work by keyboard, announce "Moved to your area" for screen readers, and a list view must exist alongside the globe https://boia.org/blog/interactive-maps-and-accessibility-4-tips ; https://mn.gov/mnit/about-mnit/accessibility/maps/web.jsp [reported].

### Feature 2: The hit list
- **Data:** a `Place` table seeded from Wikidata (CC0), with our own blurbs; optional OSM viewpoints in a separate table; Natural Earth base layers; OGL-Canada parks.
- **Views:** globe pins (clustered), plus a plain, searchable, keyboard-friendly list grouped by theme and region (accessibility and low-bandwidth fallback).
- **Each place card:** our blurb, photo with its credit, "Read more" links (Wikipedia, Wikivoyage, official site, UNESCO page), travel-advisory level if outside Canada, "near me" distance (computed in the browser).
- **Member actions:** "add to my list" (private by default), "I've been" (private by default), "suggest a place" (moderated).
- **Clustering:** supercluster (ISC licence, clusters millions of points, takes GeoJSON) https://github.com/mapbox/supercluster [confirmed]. With a few thousand places we can ship one GeoJSON file and cluster entirely in the browser.
- **Geo-search:** for a list this size, plain `lat`/`lon` float columns with a bounding-box filter are enough; see Django notes below.

### Feature 3: Geo-located vacation comments (hidden by default)
- **Post flow:** write text, add photos (EXIF stripped), then an optional "Show on globe?" step with three levels (country / region / town), a preview of how big the shown area is, and a publish timing choice ("when I'm home", "in 7 days", or a date). Defaults: not shown; if shown, region; publish when home.
- **Audience:** choose who sees the location: only me, members I follow, all members. Public (logged-out) globe shows only crowd-threshold clusters, never single posts.
- **Display:** cluster by geohash cell; tapping a cluster shows a list of post titles, not pins.
- **Safety:** warnings before posting ("You are posting while away", "This looks like your home area", "Faces of other people are visible"); a hard rule of no location on protest-tagged posts; monthly cap on located posts.
- **Moderation:** report button; queue; 24-hour target for urgent reports; extra review for posts naming people or businesses; log takedowns.
- **Deletion:** remove location or delete post any time, hard delete; account closure removes all located posts.
- **Django storage options:**
  - *Plain fields (recommended to start):* a `CharField` geohash prefix (max 5 chars, indexed), plus the level. Prefix queries (`geohash__startswith`) give area filters with a normal index; counting posts per cell for the crowd threshold is a simple GROUP BY. No new system libraries. Python geohash encoding can be done in the browser and checked server-side [design proposal].
  - *SQLite R*Tree:* SQLite's built-in spatial index module for bounding-box queries over millions of rows; may need `SQLITE_ENABLE_RTREE` at compile time https://www.sqlite.org/rtree.html [confirmed]. Usable from Django via raw SQL if needed later.
  - *GeoDjango + SpatiaLite:* needs GEOS, PROJ, GDAL and libspatialite, SQLite with R*Tree and extension loading; on Debian `libsqlite3-mod-spatialite`, on Mac Homebrew plus `SPATIALITE_LIBRARY_PATH` https://docs.djangoproject.com/en/6.0/ref/contrib/gis/install/spatialite/ [confirmed]. SpatiaLite supports distance lookups but not `dwithin` and several functions https://docs.djangoproject.com/en/6.0/ref/contrib/gis/db-api/ [confirmed]. Some Python builds on macOS cannot load SQLite extensions [reported, older docs]. Verdict: more moving parts on the server and the Mac copy, for features we do not need while member locations are deliberately coarse.

---

## 6) Open questions for Michael

1. **Default visibility level:** is "region" (about 20 to 25 km cells) the right default when a member does choose to show a location, with "town" (about 3 to 5 km) as the finest allowed? Or country only for launch?
2. **Public globe:** should logged-out visitors see member posts at all (as crowd clusters), or should member posts be members-only?
3. **Delay rule:** OK with "publish when I'm home or after 7 days", with a 24-hour minimum for any located post?
4. **Protest posts:** OK to forbid locations on posts tagged protest/action entirely?
5. **Wikipedia excerpts:** do you want short Wikipedia excerpts on place cards (needs CC BY-SA notice on each card), or only our own blurbs plus links?
6. **OpenStreetMap points layer:** worth adding viewpoints/attractions from OSM (ODbL, kept separate), or keep the hit list to curated Wikidata picks?
7. **Who curates?** You alone, or named member editors? How many picks to launch with?
8. **IP fallback for "zoom to me":** acceptable to run a local IP-to-city database on the server (no storage), or skip IP lookup and only offer "type your city"?
9. **Server logs:** how long are web server access logs (with IPs) kept today? Shortening them may be the single biggest privacy gain.
10. **Backups:** how long do nightly backups keep deleted posts? This sets what the privacy notice can promise.
11. **Lawyer check:** worth a one-hour BC privacy/media lawyer review of the location consent text, takedown process and a legal-demand policy, given Bill C-22 and Bill C-34?
12. **DarkSky and UNESCO:** should we write to DarkSky International and UNESCO WHC asking for permission to use their lists and short descriptions, or rely on Wikidata and links only?

---

### Source count
About 75 distinct URLs cited above. Pages that refused my fetch tool (403) and so are marked "reported" or "uncertain": whc.unesco.org, atlasobscura.com, darksky.org.
