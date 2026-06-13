You are an autonomous coding/data agent with code execution and outbound internet. Do this end to end and produce real, verifiable output. Work in batches, log progress, and make every step resumable.

# MISSION
Catalog every restaurant in Canada and FINGERPRINT each one's website to detect which online-ordering / website platform it runs on (DoorDash Storefront, ChowNow, Toast, Olo, Square, Slice, Wix, GloriaFood, Flipdish, UEAT, Owner.com, Uber Eats, SkipTheDishes, BentoBox, Popmenu, WordPress/WooCommerce, our own menuV1/menuV2, … or "custom/none"). The point is a market-share map + a prioritized sales-lead list.

# HARD RULE — NO HALLUCINATION
You do NOT know these businesses or what platform they use. Never invent a restaurant, phone, address, or platform verdict. Every base record comes from the provided dataset, and every platform verdict must be backed by an actual signal you observed when fetching that restaurant's real website in this session. If you can't fetch a site or find a signal, mark it `unknown` — never guess.

# INPUTS (download these first)
1. Base dataset — every named food establishment in Canada (from OpenStreetMap), ~90–110k rows, basic info per row (name, type, cuisine, phone, website, full address, lat/lon, OSM id):
   https://raw.githubusercontent.com/worklocalinc/canada-restaurants/main/canada_restaurants.csv
2. Websites-only subset — the rows that have a website (this is your fingerprint input list, ~40–60k):
   https://raw.githubusercontent.com/worklocalinc/canada-restaurants/main/websites.csv
3. Fingerprint rules — declarative provider detection signals (YAML, ~50 providers incl. our menuV1/menuV2):
   https://raw.githubusercontent.com/worklocalinc/canada-restaurants/main/fingerprint_rules.yaml

Download all three. Verify row counts before proceeding and print them.

# APPROACH — be smart about cost
Do NOT spend LLM tokens reasoning about every site one-by-one. Instead:
1. WRITE A DETERMINISTIC SCANNER (Python) that does the bulk work cheaply:
   - For each website: HTTP GET the homepage (and follow an obvious "Order" link one hop if present). Use a realistic User-Agent, ~10s timeout, retries, and a concurrency cap (e.g. 20–50 workers). Be polite per-domain.
   - Collect signals: final URL/redirect chain, response headers (Server, X-Powered-By, Set-Cookie names, custom X-*), full HTML, all <script src>, <iframe src>, <link href>, <meta generator/og:site_name>, and the DNS CNAME of the hostname.
   - Evaluate every provider's signals from the rules file against those collected signals. Sum matched weights per provider; the highest sum wins; confidence = min(1.0, sum). Record ALL providers that scored, not just the winner (a site can show both a builder like WordPress AND an ordering widget like GloriaFood — capture both: `website_platform` and `ordering_platform`).
   - Cache every fetched response to disk and write results incrementally (NDJSON), so the run is fully resumable and you never re-fetch.
2. USE THE LLM (you) ONLY FOR THE HARD TAIL:
   - Sites the scanner marks `custom` / `unknown` / low-confidence: look at the cached HTML/headers and decide if it's a disguised known provider, a net-new platform worth a new rule, or genuinely custom.
   - Cluster `custom` sites by shared tells (same hosting IP, same GTM/FB-pixel/GA id, same JS bundle hash) and surface "likely same provider" clusters.
   - Propose NEW fingerprint rules (same YAML shape) for any platform you see repeatedly that isn't in the rules file.

# SCALE / ETIQUETTE
- This is tens of thousands of sites. Process province by province (the CSV has a province column); start with Ontario, Quebec, BC. Log progress ("ON: 8,210/31,325 scanned, 38% matched a provider").
- Respect robots-ish politeness: cap per-domain concurrency, identify your UA honestly, back off on errors. Skip obvious aggregator domains (ubereats.com, doordash.com, skipthedishes.com themselves) as the *site* but DO record them as the restaurant's ordering platform when a restaurant's website tag points there.
- If you can run a headless browser, use it ONLY for the low-confidence tail (JS-injected widgets like window.ChowNow); don't headless-render all 50k.

# OUTPUT (write all, then print the summary + file paths only)
1. `fingerprints.ndjson` — one record per scanned restaurant: {osm_id, name, city, province, website, final_url, website_platform, ordering_platform, all_scores:{provider:confidence}, top_confidence, signals_matched:[...], status}.
2. `canada_restaurants_fingerprinted.csv` — the base dataset LEFT-JOINED with the verdicts (every restaurant row + detected website_platform, ordering_platform, confidence). This is the master deliverable.
3. `platform_market_share.md` — national + per-province counts and % for each ordering platform and each website builder; how many restaurants have NO detectable online ordering at all; how many are on each aggregator.
4. `menu_ca_leads.csv` — a PRIORITIZED sales-target list for Menu.ca. Rank HIGH:
   - independents (not a chain/brand) that have NO online ordering platform detected, but have a website + phone;
   - sites on GloriaFood (it is being shut down — migration wedge);
   - sites only reachable via a 3rd-party aggregator (paying high commissions) with no first-party ordering.
   Rank LOW: chains, sites already on a strong first-party platform, bars/cafes with no ordering need. Include the reason per row. Document your exact scoring rule at the top of platform_market_share.md.

# DELIVERY
When done, print: total scanned, % matched, the platform_market_share.md contents, the top 30 rows of menu_ca_leads.csv, and the paths to all output files. Do not dump full datasets to the console.
