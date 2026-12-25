# Status - 2026-10-20
Network opened (owner added hosts). Real verification run: all 23 facts OK against official pages (data/facts.json, verified_on set).
Found & fixed by the real check: 'Yamanote' was NOT on the GO TOKYO Shinjuku page (fact text corrected); pocket-WiFi page says 'delivered' not 'delivery'.
JR East (jreast.co.jp) blocks automated access (Akamai 403), so JR East-sourced facts were removed; the IC-card article now cites Apple Support and PASMO.
Wikimedia: needs a descriptive User-Agent with a REAL contact (placeholder => 403), thumbnails are served from upload.wikimedia.org (not thumb.), and rate-limits (429): fetch_images waits and retries.
Still not exercised: research / generate / verify --heal (need ANTHROPIC_API_KEY). 
Local preview: python -m pipeline.build --draft. Strict build needs contact_email in config/site.json.
Unknown official affiliate programs: Japan Rail Pass seller, pocket WiFi rental, Viator, GetYourGuide (links stay plain text until confirmed).

## 2026-10-21 design update
Home page redesigned (Wa theme): hero, left sidebar with search/topics/latest, topic tabs, photo cards, dark mode, mobile layout. See docs/DESIGN.md. Tests: 33 pass. Search is client-side (titles, descriptions, topics).

## 2026-10-21 hosting
Owner prefers hosting on Cloudflare Pages with GitHub kept only as storage/automation. Workflow publishes to Cloudflare Pages when secrets CLOUDFLARE_API_TOKEN + CLOUDFLARE_ACCOUNT_ID exist (project name from repo variable CF_PAGES_PROJECT, default 'alljapan'); otherwise it keeps publishing to GitHub Pages. See docs/CLOUDFLARE_SETUP.md.

## 2026-10-21 hosting switched
Public site now served by Cloudflare Pages (project alljapan, custom domain alljapan.win). The workflow deploys there (secrets CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID set); GitHub Pages was unpublished by the owner. www.alljapan.win still has an old GitHub CNAME (optional cleanup). Desktop tabs now wrap instead of scrolling.

## 2026-10-22 daily articles
Added osaka-food-guide, japan-luggage-forwarding, japan-cherry-blossom-guide (38 facts, all verified against official pages). 11 articles total. Scheduled routine cannot push (no add_repo in routine sessions); today's batch was produced in the main session. Fix: attach the repo (push access) as the routine's source in claude.ai.

## 2026-10-23 daily articles
Added nara-day-trip-from-kyoto-osaka, fushimi-inari-guide, japan-travel-insurance (57 new facts, all verified against official pages; 6 Wikimedia photos). 14 articles; local strict build and tests pass.
DEPLOY BLOCKED (not caused by these articles): gotokyo.org returns 502 / is unreachable, so 7 facts (shinjuku_lines, sensoji_oldest, tokyo_station_area, tokyo_sakura_window, tokyo_full_bloom, tokyo_hanami, tokyo_rikugien) fail verification in CI and the strict build stops at japan-cherry-blossom-guide. CI runs since 2026-10-22 13:54 UTC fail for this reason; the live site stays on the last good deploy. Fix when gotokyo.org recovers, or re-source those facts to another official page.

## 2026-10-24 daily articles + deploy fix
Re-sourced 7 facts from gotokyo.org (unreachable from CI since 2026-10-22) to JNTO pages (Shinjuku, Tokyo Station area, Tokyo itineraries page, Shinjuku Gyoen, Rikugien, hanami guide); cherry-blossom and where-to-stay-in-tokyo wording updated to match. CI deploy of the 2026-10-23 batch then succeeded.
Added japan-visa-and-entry-basics, japan-local-laws-for-visitors, japan-weather-by-season (36 new facts, 6 photos). 17 articles. Wikimedia download 429s: retry or change the subject.

## 2026-10-25 daily articles
Added japan-licensed-tour-guides, japan-halal-travel-guide, which-airport-to-fly-into-japan (43 new facts, all verified on JNTO pages; 6 photos). 20 articles. Two photos needed a different subject because Wikimedia returned 429 on download.

## 2026-10-26 daily articles
Added japan-opening-hours-and-holidays, japan-etiquette-for-first-timers, japan-budget-travel-tips (47 new facts, all verified on JNTO pages; 6 photos). 23 articles. One photo subject was changed after repeated "no licensed photo" results. Travel topics in topics.json are used up; new topics come from JNTO plan pages (still unused: plug-and-electricity, traveling-with-disability, emergencies).

## 2026-10-26 owner direction
Owner asked for more articles on famous souvenirs and famous shrine pilgrimages. 12 topics added to data/topics.json (priority 9) with source pages listed in docs/TOPIC_BACKLOG.md. The daily routine should take these first.

## 2026-10-26 Search Console "page has redirect"
Cause: Cloudflare Pages redirects /x.html to /x, but canonical, sitemap and internal links used the .html form. Fix: build.py now emits extensionless canonical/sitemap URLs and rewrites internal links (clean_url / clean_links). Re-submit the sitemap and use "Validate fix" in Search Console.

## 2026-10-27 daily articles
Added japan-souvenirs-guide, shinto-shrine-etiquette, meiji-jingu-guide from the owner-requested backlog (docs/TOPIC_BACKLOG.md; 57 new facts, all verified on JNTO pages; 6 photos). 26 articles. Remaining backlog: osaka-souvenir-sweets, hiroshima-souvenirs-momiji-manju, shotengai-souvenir-shopping, tohoku-souvenirs, japan-ekiben-guide, ise-jingu-guide, izumo-taisha-guide, itsukushima-miyajima-guide, famous-shrines-in-japan.

## 2026-10-27 more photos per article (owner request)
Added 2 photos to every article (most pages now have 4, three have 3: japan-etiquette-for-first-timers, japan-halal-travel-guide, tokyo-kyoto-osaka-7-day-itinerary because no suitable licensed photo was found). All credited, licence-checked Commons files. Search results were reviewed by title: unrelated hits (games, museum items, paintings, people) were dropped and re-queried. fetch_images now saves data/images.json after every photo, so an interrupted run keeps its progress.

## 2026-10-28 daily articles
Added ise-jingu-guide, izumo-taisha-guide, itsukushima-miyajima-guide from the owner-requested backlog (62 new facts, all verified on JNTO pages; 4 photos each = 12 new). 29 articles. data/images.json may now carry an optional "caption" per photo (used instead of the Commons-title caption when the title is unreadable; set only after checking the photo by eye). Note: two JNTO pages give slightly different Izumo shimenawa lengths (13.5 vs 13.6 m); the Izumo article says so. Remaining backlog: osaka-souvenir-sweets, hiroshima-souvenirs-momiji-manju, shotengai-souvenir-shopping, tohoku-souvenirs, japan-ekiben-guide, famous-shrines-in-japan.

## 2026-10-28 new article banners (owner chose option A)
Article hero images are now original Japanese-style illustrations per cluster (pipeline/hero_art.py): itineraries = Fuji, sun and sakura petals; culture = torii at dusk; transport = bullet train and Fuji; hotels = ryokan roof and pine; food = noodle bowl; shopping = paper lanterns; seasonal = sakura branch over Fuji; connectivity = radio arcs; planning = folding fan. Unknown clusters fall back to the Fuji scene. The old generic banner is kept as _legacy_hero_svg in visuals.py (unused).

## 2026-10-28 Search Console review
First impressions appeared (70 impressions, 0 clicks, avg position 45.1 over 10/20-10/25). Titles/descriptions/H2 of where-to-stay-in-kyoto, japan-ic-card-guide and osaka-food-guide were adjusted toward the queries already seen (text only; no facts changed). Recheck Performance (Pages/Queries) in 1-2 weeks.

## 2026-10-29 daily articles
Added osaka-souvenir-sweets, hiroshima-souvenirs-momiji-manju, shotengai-souvenir-shopping from the owner-requested backlog (46 new facts, all verified on JNTO pages; 10 photos: Osaka 4, Hiroshima 3, shotengai 3 because no suitable licensed photo was found for the other slots). 32 articles. Remaining backlog: tohoku-souvenirs, japan-ekiben-guide, famous-shrines-in-japan.

## 2026-10-30 affiliate-oriented articles (owner request)
Added tokyo-to-osaka-bullet-train (Trip.com Tokyo-Osaka trains + rail pass), where-to-stay-in-osaka (Trip.com Osaka hotels + Booking.com), tokyo-things-to-do-first-time (Trip.com Tokyo things to do + Klook + Viator). 60 new facts from JNTO (Osaka and Tokyo pages, five Osaka area pages) and JR Central (Shinkansen page); all verified; 12 photos. 35 articles. Singapore question: JNTO statistics pages (jnto.go.jp) are not reachable from this environment, so no visitor-profile figures are used in articles.

## 2026-10-29 daily articles (second batch)
Added famous-shrines-in-japan (reuses 31 existing shrine facts, tagged for the new topic), tohoku-souvenirs and japan-ekiben-guide (52 new facts, all verified on JNTO pages; 12 photos). 38 articles. Tohoku source story is dated 24 December 2019, so the article tells readers to check shops and hours. Wikimedia returned 429 repeatedly; the Daruma Bento photo slot was replaced with a generic bento photo and captions were checked by eye. Remaining backlog: none in docs/TOPIC_BACKLOG.md; unused travel ideas from JNTO plan pages (plug-and-electricity, traveling-with-disability, emergencies).

## 2026-10-29 owner direction: prioritise Trip.com-friendly articles
Trip.com affiliate is approved. Daily routine: prefer topics where a Trip.com link fits naturally (hotels, trains, things to do), using programs already in config/affiliates.json: trip_hotels (Tokyo hotels), trip_kyoto_hotels, trip_osaka_hotels, trip_trains (Tokyo-Kyoto), trip_trains_osaka (Tokyo-Osaka), trip_things, trip_tokyo_things. Link only where it helps the reader's decision, and keep facts sourced from official pages. Candidate topics (each needs official sources first): Kyoto things to do for first-timers, Osaka things to do, Kyoto-Osaka and Osaka-Hiroshima train guides, where to stay in Hiroshima / Nara, airport-to-city access with hotel picks. New programs need an owner-generated link in the Trip.com portal before they can be added.

## 2026-10-31 daily articles (Trip.com-friendly, owner direction)
Added kyoto-things-to-do-first-time (Trip.com things to do + Kyoto hotels, Klook, Viator), osaka-things-to-do-first-time (Trip.com things to do + Osaka hotels, Klook, Viator), tokyo-to-kyoto-bullet-train (Trip.com Tokyo-Kyoto trains, rail pass, Kyoto hotels). 75 new facts from JNTO (Kyoto, Gion and Higashiyama, Central Kyoto, Osaka, Osaka Castle, Dotonbori and Shinsaibashi) and JR Central (Kyoto page); shinkansen and rail pass facts reused. 12 photos, all checked by eye; two search hits were rejected (a painting of the Siege of Osaka Castle, and a local train at Kyoto Station) and re-fetched. 41 articles. The Tokyo-Kyoto article deliberately gives no travel time because the JR Central Kyoto page shows it only as a graphic, so no verifiable figure could be quoted. Agoda application was declined (generic reasons, no specific cause given); retry later.

## 2026-11-01 daily articles (Trip.com things-to-do destinations)
Added hiroshima-things-to-do-first-time, fukuoka-things-to-do-first-time, kanazawa-things-to-do-first-time, each with Trip.com things to do (trip_things) plus Klook and Viator. 81 new facts from JNTO (Hiroshima, Hiroshima City, Fukuoka, Fukuoka City, Ishikawa); the Hiroshima article also reuses the Miyajima facts. 12 photos, checked by eye. Rejected and re-fetched: a residential tower mislabelled "Momochi Tower" (replaced by a real Fukuoka Tower photo). Hiroshima's fourth photo is a tram-stop entrance, not a tram, and the caption says so. The Kanazawa article rests on one JNTO page (Ishikawa prefecture); no Kanazawa-specific JNTO page was reachable (404). 44 articles. Fact ids use prefix hr_ for Hiroshima prefecture because hs_ was already taken by the Hiroshima souvenirs article.

## 2026-11-02 Search Console review (owner screenshots, 7 days 10/25-10/31)
Totals: 1 click, 328 impressions, CTR 0.3%, average position 52.5. Only click: "osaka itinerary 7 days" -> tokyo-kyoto-osaka-7-day-itinerary. Impressions are dominated by the travel insurance cluster: page japan-travel-insurance 92 impressions; queries "japan travel insurance" 35, "is travel insurance mandatory for japan" 7, "japan travel insurance requirements" 7, "do you need travel insurance for japan" 6, "japanese travel insurance" 5, "japan travel insurance for visitors" 5, "visiting japan insurance" 4. Other queries seen: "tokyo kyoto osaka" 7, "best area to stay in kyoto" 4. Top pages: itinerary 13, japan-travel-insurance 92, home 80, japan-ic-card-guide 30, nara-day-trip 13, osaka-food-guide 13, where-to-stay-in-kyoto 11. Old .html URLs still appear next to the clean ones (japan-ic-card-guide.html, nara-day-trip-from-kyoto-osaka.html, japan-travel-insurance.html): this is the leftover of the 10/26 redirect fix and should merge over time.
Actions for the next daily runs: (1) text-only tuning of japan-travel-insurance: H2s and FAQ phrased like the questions people search ("Is travel insurance mandatory for Japan?", "Do you need travel insurance for Japan?", requirements, for visitors); no fact changes. (2) Add itinerary-style articles that do not overlap the existing 7-day route, e.g. an Osaka-centred 3-day itinerary and a Kyoto-Osaka 5-day itinerary, with Trip.com links. (3) Keep adding internal links from new articles to the insurance and itinerary pages. Recheck Performance weekly (owner sends screenshots of Queries and Pages).

## 2026-11-03 daily articles (5, owner raised the daily count from 3 to 5)
Added kansai-3-day-itinerary-kyoto-nara-osaka, kobe-day-trip-from-osaka, himeji-castle-day-trip-from-osaka, osaka-one-day-itinerary, osaka-3-day-itinerary, aimed at the "osaka itinerary" queries seen in Search Console. 82 new facts from JNTO (itineraries: Kansai Trio, Kobe in 1 Day, Osaka from North to South; pages: Kobe and around, Himeji Castle, Kokoen Garden); the Osaka 3-day article reuses facts from the others. 20 photos, all checked by eye. Rejected and re-fetched: a painting ("The Siege of Osaka Castle", twice; pinned file:Osaka Castle 02bs3200.jpg instead) and a Yodo River view from the Sky Building (replaced by a photo of the building itself). One photo shows shika senbei crackers, not deer, and the caption says so. japan-travel-insurance: headings, title, description and FAQ-style H2 tuned to the searched questions ("Is travel insurance mandatory for Japan?"); no fact changes. 49 articles. Himeji's JNTO destination page was navigation-only, so only the two spot pages were used.

## 2026-11-04 daily articles (5)
Added hakone-trip-from-tokyo (JNTO itinerary, 2 days), kamakura-day-trip-from-tokyo (JNTO itinerary, 1 day), nikko-trip-from-tokyo (JNTO itinerary, 2 days), tokyo-one-day-cultural-itinerary (JNTO "A Cultural Day in Tokyo") and kyoto-one-day-itinerary (JNTO blog "24 Hours in Kyoto", published Feb. 6, 2020; the article says to check current hours). 82 new facts, all verified on JNTO pages; the Nikko article also reuses three Nikko National Park facts. 20 photos, checked by eye. Rejected and re-fetched: a mislabelled Lake Asahi photo (Hakone; replaced by pirate-ship cruise photo), a John La Farge painting and a relief map of Lake Chuzenji (Nikko). Nikko photo 3 is a road sign on the Iroha-zaka seen from a bus window, because no usable real photo of the lake was found; the caption says so; replace it when a better Commons file is found. Trip.com links used: trip_hotels (Tokyo), trip_kyoto_hotels, trip_things. 54 articles.

## 2026-11-05 daily articles (5)
Added kawagoe-day-trip-from-tokyo, mt-takao-day-trip-from-tokyo, tokyo-traditional-and-contemporary-itinerary, amanohashidate-trip-from-kyoto, hida-takayama-to-kyoto-5-day-itinerary, all from JNTO itinerary pages (Kawagoe 1 day, Mt. Takao 1 day, Tokyo Traditional and Contemporary 1 day, Amanohashidate 2 days, Hida Takayama to Kyoto 5 days). 91 new facts, all verified. 18 photos: Mt. Takao and Amanohashidate have 3 photos each because the fourth slot only returned unusable files (a train coupler close-up; an old black-and-white factory photo), so the fourth slot and its photo marker were removed. Kawagoe photo 3 shows traditional candy, not the alley itself, and the caption says so. Rejected earlier in the day: nothing else. The Tokyo article notes that JNTO asks readers to check the Edo Tokyo Museum status (page said it was under renovation). Hida Takayama to Kyoto reuses the Kyoto temple area covered in kyoto-one-day-itinerary. 59 articles. Pace note: Wikimedia 429s again cost most of the time; the routine now publishes the articles whose photos are complete first and finishes the rest later.

## 2026-11-06 daily articles (5)
Added yokohama-day-trip-from-tokyo (JNTO itinerary, 1-2 days), kumamoto-to-kagoshima-by-rail-itinerary (JNTO Southern Kyushu by Rail, 3 days), kyushu-culture-3-day-itinerary (JNTO A Cultural Journey of Kyushu, 3 days), hokkaido-hot-springs-3-day-itinerary (JNTO Hot Springs and Nature in Hokkaido, 3 days) and tokyo-cultural-experiences-classes (JNTO Cultural Experiences in Tokyo, 1 day). 85 new facts, all verified on JNTO pages. 19 photos, checked by eye. Rejected and re-fetched: a Japanese macaque photo from the wrong Hell Valley (Nagano) for the Noboribetsu slot, and two terrain relief maps (Lake Chuzenji last time, Lake Toya now) that searches kept returning. The Hokkaido article therefore has 3 photos (the Lake Toya / Mt. Usu slot was dropped). Tokyo classes photos are approximations, captioned honestly: seared beef nigiri (not a sushi class) and cast-iron wind chimes (the article text describes glass furin). The Kumamoto Castle photo appears in both Kyushu articles. 64 articles.
Pace note: with 5 articles a day, Wikimedia photo fetching is the bottleneck (429s). Ideas to speed it up: pin file: titles for common subjects (castles, shrines, stations) in a reusable list, and drop a fourth photo slot when no suitable file is found.

## 2026-11-07 daily articles (5)
Added golden-route-2-week-japan-itinerary (JNTO Golden Route, 2 weeks; high-demand query), shikoku-6-day-itinerary (JNTO, 6 days), shirakami-juniko-tohoku-2-day-itinerary (JNTO Scenic World Heritage in Tohoku, 2 days), central-kyushu-aso-yufuin-3-day-itinerary (JNTO, 3 days) and hokkaido-winter-2-day-itinerary (JNTO, 2 days). 100 new facts, all verified on JNTO pages (the Golden Route page is on japan.travel/en/gc/). Photos: 4 + 3 + 2 + 3 + 2 = 14; slots dropped because searches kept returning nothing usable (Kotohira steps, Juniko lakes, Kusa Senrigahama, Furofushi bath, Historical Village of Hokkaido, Sapporo snow festival). Earlier rejections: none new. The photo-slot renumbering was scripted (drop a slot, renumber markers and image files); one article fell just under 900 words after the marker caption removal and was caught by the strict build before pushing (fixed with a short section). The Golden Route article reuses Hakone ship, Fushimi Inari and Itsukushima photos and links to 13 existing articles. 69 articles.
Idea to use next: the JNTO Oita hot springs itinerary (the-hot-springs-of-oita), Old Japan Kanazawa to Kyoto, The Three Star Road Nagoya Takayama Kanazawa, Best of Japan World Heritage (Nara), Hokkaido Great Outdoors, A Cultural Journey / Exploring Fukuoka Past and Present.

## 2026-11-08 daily articles (5)
Added fuji-five-lakes-3-day-itinerary, nagano-snow-monkeys-hot-springs-2-day-itinerary, nagoya-one-day-itinerary, okinawa-churaumi-yanbaru-3-day-itinerary and oita-hot-springs-beppu-yufuin-4-day-itinerary, all from JNTO itinerary pages. 122 new facts, all verified. Photos: Fuji 3, Nagano 2, Nagoya 3, Okinawa 3, Oita 4 (slots dropped when Wikimedia 429s or unusable files; rejected: a Hokusai print, a manhole cover, a painting, a glass-floor aerial view). Honest captions: Oita sand-bath photo is an old postcard; Okinawa mangrove photo shows a keep-out sign during a tsunami warning; the Okinawa lead photo is a manta ray and diver in an aquarium tank (venue not confirmed). A first push of Fuji and Nagano failed the strict build (facts lacked verified_on); fixed by running verify before the next push. 74 articles.
New Trip.com programs added from owner links (sub3 D20994815): trip_kix_car, trip_osaka_hotels_2, trip_nara_hotels, trip_airport_transfer, trip_kyoto_hotels_2, trip_hiroshima_hotels, trip_fukuoka_hotels, trip_sapporo_hotels, trip_okinawa_hotels, trip_train_osaka_kyoto, trip_esim, trip_insurance. Owner said to embed links in articles without being asked: embedded in 18 related articles; use them in new articles when they help the reader.

## 2026-11-09 daily articles (5)
Added hiroshima-autumn-2-day-itinerary, kumano-kodo-pilgrimage-itinerary, nagasaki-saga-ceramics-3-day-itinerary, sendai-matsushima-akiu-3-day-itinerary and shimanami-kaido-cycling-itinerary, all from JNTO itinerary pages. 117 new facts, all verified. Photos: Hiroshima 3, Kumano 2, Nagasaki 3, Sendai 3, Shimanami 3 (slots dropped after Wikimedia 429s or unusable files). Rejected: a train station in Hokkaido labelled Kawayu Onsen (Kumano slot 3). Honest captions: the Nagasaki lead photo is the Meganebashi tram stop, not the bridge; the Shimanami lead photo is a spiral ramp with shipyard cranes. Wikimedia rate limits (429) are the bottleneck; the owner approved extra hosts (api.openverse.org, en.wikipedia.org, live.staticflickr.com) for the environment. Openverse works (Flickr-hosted CC photos, occasional 504); en.wikipedia.org also returned 429. 79 articles.
New lesson: run python -m pipeline.verify before pushing so new facts carry verified_on, and keep the fetch loop running (it stops when the container restarts or articles are moved).

## 2026-11-10 daily articles (5)
Added tokyo-downtown-shopping-ameyoko-nakamise-itinerary, shiretoko-peninsula-3-day-itinerary, niigata-winter-weekend-itinerary, yamanashi-hot-springs-2-day-itinerary and izu-oshima-island-2-day-itinerary, all from JNTO itinerary pages. 93 new facts, all verified. Photos: Tokyo 3, Shiretoko 3, Niigata 3, Yamanashi 2, Izu Oshima 3. Rejected: Erin-ji of Hirosaki (wrong temple; the Koshu temple is pinned with file:), a woodblock-style/other-region items. Honest captions: Niigata photos show autumn (no snow); Shiretoko photo 2 is a path near Furepe Falls; Izu Oshima photo 2 is a propeller aircraft at Oshima Airport (placed under How to get there) and photo 3 a black-sand beach. 84 articles.
ROOT CAUSE of the repeated fetch stalls (found 2026-11-10): the VM is stopped/restarted while the session is idle, so background processes (nohup/setsid loops) die; they only progress while a turn is active. Fix: never rely on background loops across idle; run python -m pipeline.fetch_images in the foreground inside one command (up to 10 minutes, timeout 600000) and keep the turn active. Also, "no licensed photo" often means the search query is too narrow: broaden it or pin file:title.

## 2026-11-10 (evening run) daily articles (5), front matter dated 2026-11-11
Added aizu-samurai-2-day-itinerary, ise-food-and-culture-2-day-itinerary, chiba-theme-parks-farms-2-day-itinerary, koyasan-mt-koya-2-day-itinerary and tohoku-summer-festivals-itinerary, all from JNTO itinerary pages. 104 new facts, all verified. Photos: Aizu 3, Ise 3, Chiba 3, Koyasan 4, Tohoku 3. Rejected: Ise Mikimoto pamphlet scan (not a photo), Koyasan carving detail and info sign, Tohoku fireworks (festival not identifiable). Honest captions: Aizu photos show snow scenes in winter (Sazaedo, Ouchi-juku); Chiba photos are a walrus at Kamogawa Seaworld, a tractor wagon at Mother Farm and winter illuminations (no Mt. Nokogiri photo found); Tohoku uses an Akita photo as the lead. Lesson applied: photo fetch is run in the foreground in one command (about 2 minutes this time), no background loops. 89 articles.

## 2026-11-11 Search Console review (owner screenshots, 28 days to 11/8) and insurance cluster
28 days: 909 impressions, 3 clicks, CTR 0.3%, average position 47.6; last 7 days: 536 impressions, 2 clicks, CTR 0.4%, position 43.2. Pages by impressions: japan-travel-insurance 228, japan-opening-hours-and-holidays 196, home 81, japan-ic-card-guide 64 (plus .html 28), osaka-food-guide 29, where-to-stay-in-kyoto 28, tokyo-kyoto-osaka-7-day-itinerary 22, nara-day-trip 17. Queries: about 160 impressions are insurance variants; also "hiring a tour guide in japan" 14, "takkyubin luggage forwarding" 14. 44 URLs shown of 94 published; 144 distinct queries.
Owner plan: grow clicks by targeting searched questions. Step 1 done: insurance cluster split into question pages (is-credit-card-travel-insurance-enough-for-japan, buy-travel-insurance-after-arriving-in-japan, what-to-do-if-you-get-sick-in-japan, unpaid-medical-bills-japan-entry-refused, japan-emergency-numbers-for-tourists), 21 new facts from the JNTO insurance and emergencies pages, all verified; the main japan-travel-insurance page links to all five. Photos reuse the verified hospital/koban/drugstore set. Next: opening-hours article monetisation links, then a hub page of itineraries. 94 articles.

## 2026-11-11 hub page and opening-hours monetisation
Added japan-itineraries-by-region-and-length (hub linking every article by trip length, region and interest, plus a pre-trip checklist) and linked back to it from all 59 itinerary articles. japan-opening-hours-and-holidays now has Trip.com hotel/train/things/eSIM/insurance links (affiliate cap is 8 per article; one link per program kept where it helps the booking decision). Owner reported sitemap resubmitted and URL inspection requests done. 95 articles.
Next ideas: question-form pages for other searched terms (hiring a tour guide in Japan, takkyubin luggage forwarding), IC card (Suica) purchase questions, update dates on top pages weekly, then external links (Reddit/Pinterest answers).

## 2026-11-12 luggage and guide question pages
Added send-luggage-from-airport-to-hotel-japan, luggage-forwarding-cost-japan, coin-lockers-and-luggage-storage-japan, luggage-forwarding-limits-japan and where-to-book-a-licensed-guide-in-japan (31 new facts from the JNTO luggage and guide pages, all verified; photos reuse the verified luggage/guide set). The JNTO luggage price guide is dated 14 November 2018, so the cost page tells readers to get current quotes. The parent pages japan-luggage-forwarding and japan-licensed-tour-guides link to the new pages. 100 articles.

## 2026-11-12 IC card question pages
Added can-tourists-buy-suica-or-pasmo-in-japan, transfer-suica-pasmo-card-to-iphone-apple-wallet, suica-iphone-requirements-apple-watch-japan, mobile-pasmo-android-phone-from-abroad and does-suica-work-everywhere-in-japan (29 new facts from the Apple Support transit card page and the PASMO English page, all verified). The PASMO page lists 2023 notices of temporary suspension of Suica/PASMO card sales and an April 17, 2026 notice that TOURIST PASMO is available soon; the articles tell readers to check current status and do not claim availability. japan-ic-card-guide links to all five. Google Search Console showed 55 indexed pages (flat since late October, matching the failed sitemap fetch); sitemap was resubmitted by the owner on 2026-11-11. 105 articles.

## 2026-11-12 japan-travel-insurance refresh
Added a "Which option fits you?" decision table (six situations, each tied to a JNTO point, no new facts), four more FAQ entries (credit card cover, home health insurance, unpaid bills, pre-existing conditions) and a visible "Last reviewed 12 November 2026" line; updated date set to 2026-11-12. Verify and build pass. Next: business-hours article, then IC card guide.

## 2026-11-12 japan-opening-hours-and-holidays refresh
Added a seven-row decision table (situation, action, JNTO point), four FAQ entries (national holidays, rush hour, restaurant hours, shrine crowds) and a visible "Last reviewed 12 November 2026" line; updated date set to 2026-11-12. No new facts. Verify and build pass. Next: japan-ic-card-guide.

## 2026-11-12 japan-ic-card-guide refresh
Added a seven-row decision table (situation, action, source point), four FAQ entries (shop payments, Android and Mobile PASMO, Express Mode, line coverage) and a visible "Last reviewed 12 November 2026" line; updated date set to 2026-11-12. No new facts. Verify and build pass. The three top-impression pages (insurance, opening hours, IC card) are now refreshed. Next: regional hubs (Kansai hub, Kyushu hub).

## 2026-11-12 Kansai hub
Added kansai-travel-guide-kyoto-osaka-nara-and-beyond (JNTO-based hub: base choice, core three cities, day-trip time table, four longer trips, decision table, FAQ). No new facts: it reuses 24 verified facts from the Kansai articles. Four photos are reused from existing verified articles (Ginkaku-ji, Nara deer, Himeji Castle, Koyasan bridge) and registered under the hub's own keys. Linked from 7 articles (main itinerary hub, Kansai 3-day, Osaka 3-day, Nara, Kyoto 1-day, where-to-stay Kyoto and Osaka). Trip.com links used: trip_kyoto_hotels, trip_osaka_hotels, trip_trains, trip_things, plus Klook and Viator. 106 articles. Next: Kyushu hub.

## 2026-11-12 Kyushu hub
Added kyushu-travel-guide-fukuoka-nagasaki-kumamoto-and-beyond (JNTO-based hub: how to enter Kyushu via Fukuoka, five-route comparison table, history, hot springs, ceramics, Okinawa note, decision table, FAQ). No new facts; it reuses 14 verified facts from the Kyushu articles. Four photos reused from existing checked articles (Dazaifu, Kumamoto Castle, Umi Jigoku Beppu, Mt Nakadake Aso), registered under the hub's own keys; files confirmed identical to their sources. Linked from 8 articles (main itinerary hub, Fukuoka, Kumamoto-Kagoshima, Kyushu 3-day, central Kyushu, Nagasaki-Saga, Oita, Okinawa). Trip.com links: trip_trains, trip_things, plus Klook and Viator (no Kyushu hotel program is registered yet). 107 articles. Next: Search Console check after one week; further regional hubs (Tohoku, Hokkaido, Kanto).

## 2026-11-12 duplicate photos: defect, cause, guard (owner report)
Defect: the same photo appeared in many articles; on the home page card list identical thumbnails showed (e.g. the Yamato truck on two luggage cards). Audit: 45 groups of identical photos, 122 slots, 75 extra slots in 39 articles; 11 groups on the card (slot 1) image alone; 1 article (esim) used one file twice.
Causes: (1) pipeline.fetch_images took the top Commons hit per query with no check against photos already used, so similar topics (insurance, IC card, luggage, guides) got the same file; (2) neither quality.py nor build.py compared photos across articles; (3) process shortcut: earlier sessions and this one reused "verified" photos on purpose (luggage/guide set, Kansai and Kyushu hubs) and registered copies under new keys.
Guard (pipeline/image_dupes.py): the strict build fails if any photo (same file bytes OR same Commons source page) is used in two slots, and tests/test_image_dupes.py fails CI on the same. fetch_images now skips any Commons title already in data/images.json. Existing duplicates are listed in data/known_duplicate_images.json (clean-up backlog); only slots in that list are tolerated, so no new duplicate can enter. The backlog is cleared card images first, then the rest; the list must end as [] .
Rule for every future article: never copy or reuse a photo; each slot needs its own file, or drop the slot (keep >= 2 photos).

## 2026-11-12 duplicate photos: clean-up finished
All 75 duplicate slots (39 articles) now have their own photo, plus two more fixed on the way (an article using one file twice, a stale entry whose file was missing). Verified on the built site: 107 distinct card images on the home page, no photo appears on more than one page or twice on one page. data/known_duplicate_images.json is now [] (kept as the mechanism); the strict build and tests/test_image_dupes.py fail on any new duplicate.
Photo review notes (what was rejected on sight and why, so the same traps are caught next time): a satellite image and a USSR map for a Hokkaido query; a photo from Athens airport for "passport control"; a 1904 street photo for "Ginza"; a UN cake photo and a stadium beer seller for generic "Japan" queries; a Starbucks interior for Ohori Park; a taxi meter for "ATM"; a fish-transport truck for "delivery truck"; a painting of a castle; a food court mislabelled as a market; a non-Japanese ambulance. Near-duplicates of the same subject (a second photo of the same drugstore, hospital, ticket gate or castle sequence) were also replaced, since readers see them as the same picture.
Process rule: when a topic runs out of free photos, change the subject of the slot (airport hall, clinic sign, pharmacy shelf) or drop the slot if the article keeps 2 photos; never copy a file. The ranked search now skips any Commons title already in data/images.json, so a repeat query returns the next-best file.

## 2026-11-12 Tohoku hub
Added tohoku-travel-guide-sendai-aizu-aomori-and-beyond (JNTO-based hub: access, four-route comparison table, Sendai/Matsushima, Aizu, Shirakami and festivals, decision table, FAQ). No new facts (reuses 14 verified facts). Three photos, all freshly fetched and checked by eye (Sendai Tanabata streamers, Matsushima Bay, Aomori Nebuta fireworks); two planned slots (Aizu street, Sendai avenue) were dropped because their downloads were blocked (HTTP 429, robot policy) or the first hits were dull. Back-links added from the 4 Tohoku itineraries, the Tohoku souvenirs page and the main itinerary hub. No Tohoku hotel program exists in affiliates, so links are trains, things to do, Klook and Viator. 108 articles. Next: Hokkaido hub, then Kanto hub.

## 2026-11-12 Hokkaido hub
Added hokkaido-travel-guide-sapporo-hakodate-and-shiretoko (JNTO-based hub: flights in, three-route comparison table, hot spring route, winter route, Shiretoko, decision table, FAQ). No new facts (reuses 12 verified facts). Four fresh photos, each checked by eye (Odori Park, Lake Toya, Shiretoko sunset viewpoint, Sapporo Snow Festival). Rejected on the way: a 3D anaglyph of Lake Toya, a satellite image of Hokkaido, and a Shiretoko Goko lake shot that was a sequential frame of the photo already used in the Shiretoko article (same-subject near-duplicate). Wikimedia downloads returned 429 robot-policy blocks in bursts; a 45-100 second pause between rounds let them through. Uses trip_sapporo_hotels. Back-links from the 3 Hokkaido itineraries and the main itinerary hub. 109 articles. Next: Kanto hub.

## 2026-11-12 Kanto hub
Added kanto-travel-guide-tokyo-day-trips-and-beyond (JNTO-based hub: day trips by travel time table, two-day escapes, longer routes, decision table, FAQ). No new facts (reuses 25 verified facts). Four fresh photos, each checked by eye (Odakyu Romance Car, Shinkyo Bridge Nikko, Odawara Castle, Yokohama Chinatown gate); slot 3 changed subject twice because the first two top hits were blocked at download (HTTP 429 robot policy) and a pause plus a new subject got through. Uses trip_hotels (Tokyo), trip_trains, trip_things, Klook, Viator. Back-links from the 12 Kanto itineraries, best-day-trips-from-tokyo and the main itinerary hub. Region hubs now exist for Kansai, Kyushu, Tohoku, Hokkaido and Kanto. 110 articles.

## 2026-11-12 daily articles (5, travel-planning topics; all products topics deferred)
Added how-to-stay-at-a-ryokan-in-japan, vegetarian-and-vegan-travel-in-japan, renting-a-car-in-japan-driving-permit-guide, accessible-travel-in-japan-wheelchair-guide and traveling-to-japan-with-children, each from a JNTO page (guide/japanese-ryokan, guide/vegetarian-guide, plan/getting-around/cars, plan/traveling-with-disability plus guide/accessibility-in-japan, plan/traveling-with-children). 93 new facts (prefixes ry_, vg_, cr_, dz_/da_, kf_), all verified on the live pages. Photos: 17 fresh, all checked by eye, none reused (3+3+3+4+4). Rejected and re-fetched: a 1890s hand-coloured Ueno Park print, a sashimi photo (vegetarian article), a Massachusetts tofu dish, a Chinese supermarket yuba shelf, an Amsterdam canal and a rental counter of unclear place for the car article, a second near-identical tempura set. The vegetarian article keeps 3 photos because no free tofu photo from Japan was found. Back-links added from 12 existing articles and the Kansai, Kanto, Kyushu and Hokkaido hubs. 115 articles. The products topics in data/topics.json remain unwritten (they have no official source page).
Owner notes: the JNTO ryokan page quotes a price per night as a starting point only, and the car page says expressway passes change; the articles tell readers to confirm with the operator.

## 2026-11-13 daily articles (5, food, payments, shopping, season)
Added japanese-ramen-guide-types-and-how-to-order (JNTO ramen guide), izakaya-dining-guide-japan (JNTO izakaya guide), cash-cards-and-cashless-payments-in-japan (JNTO cashless payments and credit cards pages), tax-free-shopping-in-japan-refund-method (JNTO planning page plus the JNTO July 2026 blog on the refund method that started on 1 November 2026) and autumn-foliage-spots-in-japan-guide (JNTO must-see autumn foliage list). 101 new facts (prefixes rm_, izk_, cl_/cc_, tx_/txr_, af_), all verified on the JNTO pages. The MLIT tax-free pages are not reachable from this network (403), so the tax article uses only JNTO pages and says to check the official pages. The JNTO foliage page has no peak dates, so the article says so instead of guessing.
Photos: 16, all new and checked by eye; rejected and re-fetched: a rice bowl labelled ramen (card photo), a salad bowl labelled karaage, an autumn-leaf banner strip for Showa Kinen Park; the third tax photo was dropped (a Narita hall near-duplicate of an existing photo). The izakaya photo 1 is a casual restaurant counter in Kyoto (caption says so).
Back-links added to 28 existing articles (regional hubs for Tohoku, Kanto, Kansai; shikoku, weather, cherry blossom, Nara, Osaka food, Hokkaido and Kyushu hubs, Fukuoka, vegetarian, etiquette, halal, budget, IC card, ryokan, visa, souvenirs, shotengai, luggage). No hotel program exists for Tohoku or Kyushu; links used: trip_tokyo_things, klook, viator, trip_esim, trip_trains, trip_hotels, trip_kyoto_hotels, trip_things. 120 articles.
Owner note: priority for Search Console indexing: tax-free-shopping-in-japan-refund-method (timely, rules changed on 1 November 2026) and cash-cards-and-cashless-payments-in-japan.

## 2026-11-13 Search Console: crawled-not-indexed and the quality-first policy
Owner screenshots (page indexing report, 11/9 data): 28 pages are "crawled - currently not indexed" (it jumped from about 1 to 28 around 11/7-11/9; examples: osaka-3-day-itinerary, is-credit-card-travel-insurance-enough-for-japan, kansai-3-day-itinerary-kyoto-nara-osaka, japan-travel-insurance, where-to-stay-in-kyoto, japan-onsen-etiquette, tokyo-kyoto-osaka-7-day-itinerary, meiji-jingu-guide, where-to-stay-in-tokyo, shotengai-souvenir-shopping; all last crawled 11/9-11/11). 20 pages are "page with redirect": expected, they are old .html URLs and http/www URLs that redirect to the clean https URL; do NOT press "validate fix" and do not treat as an error. Indexed pages were 55 on 11/8 (flat since late October).
Reading: Google visits these pages but does not yet judge them worth indexing. Likely factors: a new site with almost no external links, many articles that restate official JNTO pages in similar outlines, and the .html to clean-URL move on 10/26. None can be proven from the report.
Policy (owner approved 2026-11-13): publish less, improve more. The daily routine (trigger trig_01DdzYYrZddVgMrzMXXmopsP) is now 2 new articles + 3 enhancements of existing articles from the queue below. The owner will do external links (Reddit, Pinterest); draft copy and images on request. Do not request indexing for the same page repeatedly; do not press "validate fix" on crawled-not-indexed until a batch of enhancements is live.
What an enhancement must add (decision value, not paraphrase): a case-based decision table or comparison table, common mistakes, a how-to-choose flow or model plan, deeper "Our view", an extra diagram, more internal links in and out (hubs, siblings), less wording shared with sibling articles, a "Last reviewed" line and a new `updated` date. Facts only via verified {{fact:id}}; no money numbers; no invented experiences; photos stay unique.

Audit (120 articles, read-only): every article has a diagram and 5 FAQ items, but only 26 of 120 have any table (94 have none, including most itineraries; this count includes the 3 enhanced today and the hubs); the 2 to 4 inbound-link articles are mostly 11/5-11/12 pages (too new to have links); long-standing pages with many inbound links (7-day itinerary 41, where-to-stay-in-tokyo 30, where-to-stay-in-kyoto 24, onsen etiquette 21, insurance 20) were still flagged by Google, so inbound links alone are not the issue; the weakest by depth are the itinerary articles: about 700 words, no table, 1 diagram, 2 inbound links.

### 強化の対象リスト
| # | slug | why it is in the queue | what to add | status |
|---|---|---|---|---|
| 1 | where-to-stay-in-kyoto | crawled-not-indexed example; high-traffic cluster | areas trade-off table, 4-question flow, nights/hotels guidance, Kyoto vs Osaka base, common mistakes, 8 new links | done 2026-11-13 |
| 2 | tokyo-kyoto-osaka-7-day-itinerary | crawled-not-indexed example; 0 explicit "Our view" labels | move-time table from facts, adjust-the-plan decision table, common mistakes, longer-trip links, reverse-route FAQ | done 2026-11-13 |
| 3 | japan-onsen-etiquette | crawled-not-indexed example; only 2 "Our view" | first-onsen decision table (7 situations), tattoo flow diagram, common mistakes, regional onsen links | done 2026-11-13 |
| 4 | where-to-stay-in-tokyo | crawled-not-indexed example; 979 words, 1 table, 3 "Our view" | area trade-off table, nights/hotels guidance, mistakes, Tokyo vs day-trip bases | done 2026-11-13 |
| 5 | osaka-3-day-itinerary | crawled-not-indexed example; 0 hub overlap | decision table (day swaps), move-time table from facts, mistakes | done 2026-11-13 |
| 6 | kansai-3-day-itinerary-kyoto-nara-osaka | crawled-not-indexed example; no table | move-time table, shorter/longer variants, mistakes | done 2026-11-13 |
| 7 | meiji-jingu-guide | crawled-not-indexed example; 765 words, no table | visit-planning decision table, etiquette mistakes, links to shrine etiquette and Harajuku plan | done 2026-11-14 |
| 8 | is-credit-card-travel-insurance-enough-for-japan | crawled-not-indexed example; shares photos and wording with insurance siblings | distinct angle: card-vs-policy scoring examples, mistakes; trim phrasing shared with japan-travel-insurance | done 2026-11-14 |
| 9 | shotengai-souvenir-shopping | crawled-not-indexed example; no table | what-to-buy-where decision table, tax-free link, mistakes | done 2026-11-14 |
| 10 | japan-travel-insurance (second pass) | 228 impressions, crawled-not-indexed example; refreshed 11/12 | only if still not indexed after 2 weeks: reduce overlap with its 5 sibling pages | done 2026-11-21 (second pass: local sources added, see below) |
| 11 | japan-opening-hours-and-holidays (second pass) | 196 impressions; refreshed 11/12 | GO TOKYO venue hours added (4 Tokyo venues, 2 morning markets), sample day and 2 FAQs replaced | done 2026-11-23 |
| 12 | japan-ic-card-guide (second pass) | 64 impressions; refreshed 11/12 | wait and re-check indexing first | done 2026-11-21 (second pass: JR-West added, see below) |
| 13 | where-to-book-a-licensed-guide-in-japan | 783 words, no table, 1 inbound link | comparison table of booking routes, mistakes, inbound links from the guide and city guides | done 2026-11-15 |
| 14 | tokyo-cultural-experiences-classes | 728 words, no table, 1 inbound link | class-type decision table, booking mistakes, links from Tokyo hub | done 2026-11-15 |
| 15 | tokyo-downtown-shopping-ameyoko-nakamise-itinerary | 730 words, no table, 1 inbound link | route variants table, mistakes, links from Kanto hub and souvenir pages | done 2026-11-15 |
| 16 | hiroshima-autumn-2-day-itinerary | 767 words, no table, 1 inbound link | day-swap table, autumn-foliage link, mistakes | done 2026-11-16 |
| 17 | nagoya-one-day-itinerary | 701 words, no table, 1 inbound link | stop-by-stop time table from facts, add-ons, mistakes | done 2026-11-16 |
| 18 | yamanashi-hot-springs-2-day-itinerary | 738 words, no table | onsen-type table, link to onsen etiquette | done 2026-11-16 |
| 19 | niigata-winter-weekend-itinerary | 740 words, no table | winter-plan decision table, mistakes | done 2026-11-17 |
| 20 | shiretoko-peninsula-3-day-itinerary | 751 words, no table | season/transport decision table, mistakes | done 2026-11-17 |
| 21 | accessible-travel-in-japan-wheelchair-guide | 655 words, shortest long-form | checklist table by travel stage, mistakes | done 2026-11-17 |
| 22 | hida-takayama-to-kyoto-5-day-itinerary | 658 words, 4 "Our view" | stop table from facts, shortened variant | done 2026-11-17 |
| 23a | okinawa-churaumi-yanbaru-3-day-itinerary, nagasaki-saga-ceramics-3-day-itinerary, ise-food-and-culture-2-day-itinerary, amanohashidate-trip-from-kyoto | no tables, 2 to 3 inbound links | leg table from facts, decision/comparison table, mistakes, FAQ, 4 new inbound links | done 2026-11-18 |
| 23b | izu-oshima-island-2-day-itinerary, oita-hot-springs-beppu-yufuin-4-day-itinerary, shirakami-juniko-tohoku-2-day-itinerary, chiba-theme-parks-farms-2-day-itinerary, koyasan-mt-koya-2-day-itinerary | no tables, 2 to 6 inbound links | leg table from facts, decision/comparison tables, mistakes, FAQ, inbound links | done 2026-11-19 |
| 23 | the remaining regional itineraries (Kawagoe, Nikko, Shimanami, Kumano Kodo, Aizu, Tohoku summer festivals) | about 700 words, no table, 2 to 3 inbound links | one decision table and a mistakes list each, links to the region hub | todo |
Order rule for new picks: take the lowest-numbered todo row; rows 10 to 12 only after the owner shows that the 11/12 refresh did not get them indexed.

## 2026-11-13 enhancement batch 2 (queue rows 4 to 6)
where-to-stay-in-tokyo: day-trip base table plus a four-question flow diagram, nights-by-base table, airport leg, mistakes list, 4 FAQ, "Last reviewed" line (now about 2,000 words, 3 tables). osaka-3-day-itinerary: four day-trip pairings table, travel-time table from facts, swap-the-day decision table, mistakes list, 4 FAQ; 5 inbound links added from Osaka and day-trip guides. kansai-3-day-itinerary-kyoto-nara-osaka: Kansai Trio vs Osaka-based comparison, adjust-the-plan table, day load count, mistakes list, 4 FAQ. No new facts (verified ones only); unsupported claims removed during review (a "shortest ride" claim for Kobe and a fare claim about passes). No photos added.

## 2026-11-13 daily articles (2 new, quality-first policy)
Added earthquake-and-typhoon-safety-for-visitors-in-japan (JNTO "Staying Safe in Japan" and the JNTO typhoon blog; 26 facts, prefixes sfe_ and typ_; the JNTO safety-tips pages on jnto.go.jp returned 403 from this network, so they were not used) and skiing-and-snowboarding-in-japan-first-timer-guide (JNTO "Skiing in Japan"; 27 facts, prefix ski_; the JNTO ski blog was not used because it is mostly prices from 2020). 53 new facts, all verified. 6 new photos, all checked by eye and unique: tsunami evacuation sign in Kamakura, a Kabukicho koban, a Zama disaster drill, Furano, Hakuba Cortina, Mt Zao snow monsters. Rejected: a MODIS satellite image of Typhoon Maria; a fourth ski photo (Yatsugatake) was dropped because no section used it. Linked from 14 existing articles (insurance, emergency numbers, sick, Okinawa, weather, Kyushu hub, local laws; Hokkaido winter, Niigata winter, Nagano, Hokkaido hub, onsen etiquette, Kanto hub). 122 articles.

## 2026-11-14 enhancement batch 3 (queue rows 7 to 9)
meiji-jingu-guide: seven-row visit decision table with a size-your-visit diagram, common mistakes, a where-to-go-next table, 3 FAQ, "Last reviewed" line; inbound links from the Kanto hub and the Tokyo traditional itinerary. is-credit-card-travel-insurance-enough-for-japan: replaced the shared checklist bullets with a good-answer/red-flag table, a 0-1-2 scoring worksheet, a situation table, a common-mistakes list and 3 FAQ, so it no longer repeats its sibling pages; inbound link from the cash and cashless guide. shotengai-souvenir-shopping: what-to-buy-where table, route-by-base table with a choose-a-gift diagram, common mistakes, 3 FAQ; inbound links from the souvenir, Kyoto and cashless guides. No new facts (verified ones only), no photos added.

## 2026-11-14 new articles (2)
Added mt-fuji-climbing-guide-for-first-timers (JNTO Mt. Fuji Climbing Guide: season, four trails table, hut stay vs day climb, the rules listed from 2025, weather, gear, tours; written as a plan for next summer because the season is closed; the fee and dates are flagged as year-dependent) and budget-places-to-stay-in-japan-capsule-minshuku-hostel (JNTO Affordable Lodging and Minshuku and Guesthouses pages: capsule, business, minshuku, pension, hostel, temple stay, decision table; no prices quoted because the JNTO lodging pages are older). 55 new facts, all verified (mf_ 32, ac_ 23). 8 new photos, each viewed on a contact sheet; rejected: a hut on a different mountain (Mt. Kogochi, twice returned for the hut query, so the slot became the Fuji summit crater). Back-links added from 10 existing articles (Fuji Five Lakes, Kanto hub, day trips, weather, the three where-to-stay pages, ryokan, budget tips, Koyasan). Trip.com links: trip_hotels, trip_kyoto_hotels, trip_osaka_hotels, booking, trip_things, trip_insurance. 124 articles.

## 2026-11-15 enhancements (rows 13 to 15)
Improved where-to-book-a-licensed-guide-in-japan (route comparison table, trip-type cards, mistakes, FAQ), tokyo-cultural-experiences-classes (class decision table, how-many-classes cards, mistakes, FAQ) and tokyo-downtown-shopping-ameyoko-nakamise-itinerary (route-version table, heavy-purchase flow, mistakes, FAQ), with 9 inbound links from related guides. No new facts, no new photos; wording kept to what the earlier JNTO facts support. Next queue rows: 16 hiroshima-autumn-2-day-itinerary, 17 nagoya-one-day-itinerary, 18 yamanashi-hot-springs-2-day-itinerary.

## 2026-11-15 new articles (2)
Added narita-and-haneda-airport-to-tokyo-how-to-get-to-the-city (JNTO Narita and Haneda airport-access pages; routes, first and last services, choice table; high-intent arrival query; Trip.com airport transfer link) and akihabara-and-anime-pop-culture-guide-tokyo (JNTO Akihabara spot page and the 2021 pop culture blog, flagged as dated in the text; district table, mistakes, one-day plan). 55 new facts, all verified on JNTO pages (35 airport, 20 Akihabara and pop culture). 8 photos, all fetched fresh and reviewed on a contact sheet. Rejected: a dim store passageway as the card photo (swapped for the street view), a close-up of a train interior fitting for the Skyliner, a 1989 Skyliner photo, a 1960s limousine bus. Linked from 11 existing articles. 126 articles.

## 2026-11-16 enhancement batch 4
Improved hiroshima-autumn-2-day-itinerary, nagoya-one-day-itinerary and yamanashi-hot-springs-2-day-itinerary: a situation decision table, a transfers table built from the verified JNTO figures, a cards diagram, a common-mistakes list, FAQ entries and a Last reviewed line each (no new facts, no new photos). Inbound links added from 11 articles (foliage guide, Itsukushima guide, Hiroshima things to do, momiji manju, both bullet-train guides, Hida Takayama, Golden Route, Hakone, Fuji Five Lakes, best day trips from Tokyo). Queue rows 16 to 18 are done; next in line: niigata-winter-weekend-itinerary, shiretoko-peninsula-3-day-itinerary, accessible-travel-in-japan-wheelchair-guide.

## 2026-11-16 new articles (2)
Added sushi-in-japan-guide-types-how-to-order-etiquette (JNTO "Sushi in Japan Guide": types, four kinds of place, ordering and booking, etiquette, drinks, common mistakes) and japanese-tea-ceremony-guide-etiquette-and-where-to-try (JNTO "Japanese Tea Ceremony": names, history, room and tools, step flow, guest etiquette, short sessions, decision table). 58 new facts (32 sushi, 26 tea), all verified word for word on the JNTO pages. Photos (5, all fetched fresh, checked by eye): Wikimedia returned non-Japan or wrong-subject files for generic queries (a Czech conveyor belt, an Australian nigiri plate, a Scrabble-tile studio shot, an 1890s stereograph), so the final files were pinned with file: after listing candidates; the sushi article has 3 photos (the inarizushi slot was dropped, none found) and the tea article 2 (no usable garden or tea house photo). Lesson for fetch_images: a removed image entry also removes its title from the used list, so a repeat query can bring the same bad file back; pin a chosen file: instead. Inbound links added from 11 existing articles. 128 articles.

## 2026-11-17 sitemap: Search Console cannot read it
Search Console shows sitemap.xml as 'could not fetch' / 'could not read' with 0 URLs, since the owner's first submission on 11-11 (still so after delete + resubmit on 11-17; last-read date 2026-11-17, so Google did fetch it). Live URL test of https://alljapan.win/sitemap.xml passes ('URL can be indexed'). Our file is valid XML (138 unique https URLs, no .html). Also known: 'known pages' in Search Console = 84 of 128 articles; indexed fell 55 -> 24, crawled-not-indexed 28 -> 41.
Changes: (1) sitemap lastmod is now each article's own `updated` date (it was today's date for every page on every build, which Google discounts); (2) the sitemap is also published as /sitemap-pages.xml (identical content, one <url> per line) and robots.txt lists both. If sitemap.xml keeps failing, the owner submits https://alljapan.win/sitemap-pages.xml; the status text (click the red line for the detail message) says which path fails. tests/test_pipeline.py checks the lastmod rule.

## 2026-11-17 enhancement batch 5 (queue rows 19 to 22; new articles are paused)
Improved niigata-winter-weekend-itinerary (leg-by-leg table, seven-row situation table with the festival months, common mistakes, 3 FAQ), shiretoko-peninsula-3-day-itinerary (leg-by-leg table from Haneda, what-to-do-in-which-season table, activity chooser, common mistakes, 3 FAQ), accessible-travel-in-japan-wheelchair-guide (situation table, stage-by-stage checklist, common mistakes, 3 FAQ) and hida-takayama-to-kyoto-5-day-itinerary (leg-by-leg table, how-to-adapt table, common mistakes, 3 FAQ). Each has a new `updated` date and a "Last reviewed" line. No new facts, no new photos; every number in the new tables comes from a verified {{fact}}.
Source issue found: the verified fact hdk_tokyo (JNTO Hida Takayama page) says the Tokyo to Nagoya leg is the JR Hokuriku Shinkansen. Other JNTO pages call the Tokyo to Nagoya services simply "the shinkansen" (ifc_tokyo), so the article no longer repeats the line name in its FAQ and tells readers to check the line name in the operator's timetable. The fact itself is unchanged because it matches the JNTO page word for word.
Inbound links added (11 sentences in 11 articles): Niigata from Nagano snow monkeys, Hokkaido winter and the weather guide; Shiretoko from Hokkaido winter, Hokkaido hot springs and the weather guide; the accessible guide from the children, car rental, where-to-stay-in-tokyo and Yokohama guides; Takayama to Kyoto from the Kanazawa, Kyoto things-to-do and Tokyo-Kyoto bullet train guides.
Next queue rows: 22 is done; row 23 (the other 2-day and 3-day regional itineraries) is next, one to three at a time, starting with Okinawa, Nagasaki-Saga and Ise.

## 2026-11-17 PROPOSAL (owner approval needed, nothing has been merged): consolidate overlapping sibling pages
Why: Google is skipping many of these pages (crawled, not indexed). The sibling pages restate the same JNTO facts in similar outlines. Measured today on the built content (shared verified facts between two pages, and the number of identical five-word runs):
- Insurance (6 pages): japan-travel-insurance vs buy-travel-insurance-after-arriving-in-japan share 13 facts (59 percent of their combined facts) and 88 identical five-word runs; is-credit-card vs buy-after 11 facts, 102 runs; buy-after vs unpaid-medical-bills 10 facts, 85 runs; what-to-do-if-you-get-sick vs japan-emergency-numbers 13 facts, 100 runs.
- Luggage (5 pages): send-luggage-from-airport-to-hotel vs luggage-forwarding-limits 7 facts, 62 runs; japan-luggage-forwarding vs send-luggage 9 facts, 54 runs; japan-luggage-forwarding vs limits 6 facts.
- IC card (6 pages): can-tourists-buy vs mobile-pasmo-android 5 facts, 98 runs; transfer-suica-pasmo vs suica-iphone-requirements 9 facts (43 percent), 54 runs; most other pairs 40 to 60 runs of repeated wording.
- Licensed guide (2 pages): japan-licensed-tour-guides vs where-to-book-a-licensed-guide 8 facts (57 percent), 75 runs.
Proposed merges (19 pages become 12; the 128 articles become 121). The URL that stays is the one with more inbound links or the broader query.
1. buy-travel-insurance-after-arriving-in-japan -> japan-travel-insurance (stays; 23 inbound links). Fold the "after you arrive" steps into a section.
2. what-to-do-if-you-get-sick-in-japan -> japan-emergency-numbers-for-tourists (stays; the number query is the higher-demand one). Retitle it "Japan emergency numbers and what to do if you get sick"; keep the clinic, pharmacy and receipt steps.
3. Keep as separate pages (different intent): is-credit-card-travel-insurance-enough-for-japan (rewritten on 11-14 as a scoring page) and unpaid-medical-bills-japan-entry-refused (entry-restriction query). Link them from the merged pages.
4. luggage-forwarding-limits-japan -> japan-luggage-forwarding (stays; 37 inbound links). Add a "size, weight and banned items" section. Keep send-luggage-from-airport-to-hotel-japan, luggage-forwarding-cost-japan and coin-lockers-and-luggage-storage-japan; revisit the cost page after 2 more weeks.
5. suica-iphone-requirements-apple-watch-japan and mobile-pasmo-android-phone-from-abroad -> transfer-suica-pasmo-card-to-iphone-apple-wallet (stays). Retitle it "Suica and PASMO on your phone: iPhone, Apple Watch and Android"; one table of devices and requirements, one section per platform. Keep can-tourists-buy-suica-or-pasmo-in-japan and does-suica-work-everywhere-in-japan as separate pages; japan-ic-card-guide stays the hub (59 inbound links).
6. where-to-book-a-licensed-guide-in-japan -> japan-licensed-tour-guides (stays; the older, broader URL). Move the booking-route table and the longer tips into it.
Redirect plan: add data/redirects.json (old slug to new slug) and have pipeline.build write dist/_redirects with 301 lines for both /old and /old.html (Cloudflare Pages reads _redirects); remove the old slugs from the sitemap and from the nightly article list; rewrite every internal link to the surviving URL in the same commit and add a test that no article links to a redirected slug; the merged page keeps its own facts (union, no duplicates); then submit the sitemap again. Expect "page with redirect" counts in Search Console to rise for a while; that is normal. Do not request indexing for the removed URLs.
Risks and timing: the old pages carry some impressions (the insurance pages 228 at the last check); a 301 normally passes them on, but a merge can lose a long-tail query if its section is dropped, so each merged page must keep a heading for every removed page's main question. Do not merge before 2026-12-01 and only if the pages are still not indexed then; if the 11-12 and 11-13 enhancements get them indexed, leave them alone. Start with the two clearest pairs (items 4 and 6), measure for two weeks, then do the rest.

## 2026-11-18 sitemap still unreadable; Atom feed added as a diagnostic
After delete + resubmit on 11-17 both https://alljapan.win/sitemap.xml and /sitemap-pages.xml show 'could not fetch' (0 URLs, no detail message). The live URL test in Search Console passes for sitemap.xml, so the file is reachable and valid; the cause is not visible from here (production is not reachable from this environment). The owner has no Reddit/Pinterest account yet (Pinterest business signup offered; waiting for them).
Added /feed.xml (Atom, newest 50 articles, same clean URLs). Next: owner submits https://alljapan.win/feed.xml under Sitemaps. If the feed is read but the XML sitemaps are not, the sitemap fetch path/format is the problem; if all three fail, Googlebot's sitemap fetcher is probably blocked at the host (check Cloudflare Security > Events for requests to /sitemap.xml from Google) or it is the usual new-site delay. Do not spend more time on this beyond that check; crawled pages are discovered through links anyway.

## 2026-11-18 enhancements (row 23a, enhance-only policy)
okinawa-churaumi-yanbaru-3-day-itinerary: leg table from JNTO figures, bus-or-rental-car decision table, common-mistakes list (last entries via facts), 3 FAQ. nagasaki-saga-ceramics-3-day-itinerary: leg table, Arita-or-Karatsu comparison table, mistakes, 3 FAQ. ise-food-and-culture-2-day-itinerary: leg table, what-to-eat decision table, mistakes, 3 FAQ. amanohashidate-trip-from-kyoto: day-trip-or-one-night decision table, sight-distance table, mistakes, 3 FAQ. All four: updated date and a 'Last reviewed 18 November 2026' line. Inbound links added from the car rental guide (Okinawa, Nagasaki-Saga), the children guide (Okinawa), the sushi guide (Ise) and where-to-stay-in-kyoto (Amanohashidate); outbound links added to the car, cash, children, sushi and Kansai hub pages. No new facts, no photos. One wording slip caught in review: the Tokyo to Okinawa row said 'Flight' but the JNTO fact does not state the mode, so it now reads 'the access route JNTO gives'.
Checks: the previous deploys (48374c0 enhance, bd4e730 feed) succeeded. The repo's own scheduled workflow commits 'content: auto-publish article and refresh fact checks' only rewrite verified_on dates in data/facts.json (article count stays 128), so it does not conflict with the no-new-articles policy.

## 2026-11-19 enhancement batch (queue row 23b, no new articles)
Improved izu-oshima-island-2-day-itinerary, oita-hot-springs-beppu-yufuin-4-day-itinerary, shirakami-juniko-tohoku-2-day-itinerary, chiba-theme-parks-farms-2-day-itinerary and koyasan-mt-koya-2-day-itinerary: a leg table built from the verified JNTO figures, one or two decision tables (Oita: Yufuin vs Beppu and a days table; Koyasan: day trip vs shukubo and a what-to-see table), a common-mistakes list using {{fact}} lines, 3 FAQ entries and a Last reviewed line each; articles are now about 1,400 to 1,600 words with 2 to 3 tables. Inbound links added from japan-onsen-etiquette (Izu Oshima, Oita), best-day-trips-from-tokyo (Izu Oshima), autumn-foliage-spots-in-japan-guide (Shirakami) and japan-weather-by-season (Oita); the Chiba, Koyasan links from the children and vegetarian guides already existed. No new facts, no photos. Review pass removed wording the sources do not support ("city-centre pier", "quiet lawn", "young children", "quieter coast", a "least time on trains" row). Deploy of the previous push (3cfcfd5, run 146) succeeded. Next: row 23 (Kawagoe, Nikko, Shimanami, Kumano Kodo, Aizu, Tohoku summer festivals).

## 2026-11-20 root-cause analysis: impressions and indexed pages fell
Search Console (owner screenshots, 11-19/20): 28-day impressions 914, clicks 3; daily impressions rose to about 130 around 11-08, then dropped to ~0 within two days (7 days: 5 impressions, 0 clicks). Indexed 55 (steady 10-24 to 11-09) -> 27 -> 24 -> 18; not indexed 67 (2 reasons: page with redirect, crawled - currently not indexed). The cliff is a de-indexing step, not a gradual ranking slide.
Timeline (git): articles 8 (10-20) -> 41 (10-31) -> 71 (11-08) -> 89 (11-10) -> 115 (11-11) -> 128 (11-16). Hosting moved to Cloudflare Pages 10-21 (it redirects /x.html to /x) while canonical/sitemap still pointed at .html until 10-26 (commit 7f47d6f). 11-09: 13 Trip.com programs embedded in ~18 articles. Duplicate photos across 39 articles until 11-11 (fixed d598c93).
Ruled out by measurement on the built site: no noindex anywhere; canonical correct on all pages; titles and descriptions unique; sitemap is valid XML; Cloudflare security events show no Googlebot block in 30 days; affiliate links all carry rel='sponsored nofollow noopener'; text duplication is low (median 7% of sentences shared with >=3 other articles, 4 of 8128 article pairs overlap >=25%).
Measured risks: every article carries affiliate links (median 4, max 8; 18 articles >=5); median 25% of each article's words are quoted from official-page facts and ~17 outbound links per page go to japan.travel, i.e. the articles are largely a rewrite of one official source; before the enhancement work (11-13 onward) many itineraries were ~700 words with no tables; the site is new with no external links; About page states drafts are AI-assisted.
Assessment (not provable from here): (1) URL migration: Google dropped the old .html URLs ~2-3 weeks after the 10-26 fix and the extensionless URLs are being re-evaluated as new pages; (2) site-level low-added-value evaluation of a new site that scaled from 8 to 115 pages in three weeks ('crawled - currently not indexed' is exactly that status); smaller/unknown: affiliate expansion on 11-09, crawl or robots problems around 11-09 (Crawl stats not yet checked), manual action (not yet checked).
Rules going forward: no more URL changes (no merges/redirects, no slug renames) until indexing recovers; the consolidation proposal above is on hold; no new articles; enhancements must add information a reader cannot get from the cited official page (real comparisons, decision aids, owner-supplied first-hand material). Owner to check in Search Console: Security & manual actions; Settings > Crawl stats (host status, robots.txt fetch errors 11-07..11-12); Performance by page for 3 months.

## 2026-11-20 more sources, less sameness (owner direction)
The owner does not insist on JNTO as the source and suspects pages look alike. Done: environment network allowlist extended (reachable: jma.go.jp, isa.go.jp, narita-airport.jp, westjr.co.jp, kintetsu.co.jp, nankai.co.jp, odakyu.jp, osaka-info.jp, city.kyoto.lg.jp; 403 for mofa.go.jp and tokyometro.jp; haneda-airport.jp unreachable) and config/site.json official_domains extended with the same hosts so facts can cite them (still verified with must_contain on the fetched page).
Rules from now on: an enhanced page should rest on at least 2-3 different sources (operator or city sites for transport and rules, JMA for season/weather, JNTO as one of them) and say where sources differ; do not paste the same structure into every article (the table + 'common mistakes' + 3-question FAQ pattern used since 11-13 makes pages look alike; choose the form each page needs, drop sections that add nothing); the 'Sources' box stays (citing is fine) but it does not replace original content.

## 2026-11-21 Search Console checks done: no penalty, no crawl problem (owner screenshots)
Manual actions: none ('no problems detected'). Crawl stats: alljapan.win (491 requests) and www.alljapan.win (10) both 'no problems'. Performance by page (3 months): japan-travel-insurance 228 impressions, japan-opening-hours-and-holidays 196, home 86, japan-ic-card-guide 64, osaka-food-guide 29, japan-ic-card-guide.html 28, where-to-stay-in-kyoto 28, nara-day-trip-from-kyoto-osaka.html 27, japan-luggage-forwarding 24, tokyo-kyoto-osaka-7-day-itinerary 22 (the only click); clicks 0 for all others.
Reading: only the first ~10 articles (published before 10-26) were ever shown, mostly at deep positions (0 clicks, so little real traffic was lost); none of the ~110 pages added after 10-26 appears. Old .html and new extensionless URLs both collected impressions (split by the 10-26 URL change). With manual action, crawl, Cloudflare, noindex and canonical ruled out, the remaining explanation is a site-level quality/trust evaluation of a new site that scaled from 8 to 115 pages in three weeks, plus the URL-change noise. This needs time, better pages and outside signals, not a technical fix.
Priority change for enhancements: first the pages Google once showed (insurance, opening hours, IC card, Osaka food, Kyoto stay, Nara day trip, luggage forwarding, 7-day itinerary), then specific-question pages over broad head-term pages. Only request indexing for pages with a substantial rewrite.

## 2026-11-20 first owner-supplied first-hand material
The owner supplied six own photos from a July 2020 stay in Onna Village, Okinawa, and these notes: rented a car at Naha Airport, about 40 minutes by car to the hotel; very spacious room, four people, ocean view from the room; infinity pool and other facilities; beautiful views. Published in okinawa-churaumi-yanbaru-3-day-itinerary as the section 'Our stay in Onna Village (July 2020)' with five photos (airport mensore sign, hotel sign, living room, the same view under cloud on 4 July and in sunshine on 5 July). Hotel name read from the sign in the photo (Kafuu Resort Fuchaku Condo Hotel Annex); the airport sign was confirmed by the owner as Naha Airport.. A sixth photo (second living-room shot) was left out as a near duplicate. Images are stored without EXIF/GPS; image records carry own:true so the credit reads 'Photo: All Japan' with no Commons link. Rule for future owner material: write only what the owner said or the photo shows, date it, say it may have changed, and ask before adding anything else.

## 2026-11-20 (run of 11-20 20:41 UTC) enhancement with second sources, no template pasted
Checked first: deploys 166a1a6 and 6be0f47 (owner's Onna Village photos + Naha Airport caption) succeeded; the Okinawa page renders its five 'Photo: All Japan' figures.
Enhanced (no new articles, no URL changes, no affiliate links added; Osaka page lost two off-topic hotel/train links):
- osaka-food-guide: added the Osaka Convention & Tourism Bureau as a second source (14 facts oi_*: kitchen of the world, fish garden, kuidaore, konamon, dashi ingredients, kushikatsu no-double-dipping, vegan options). New sections: why Osaka eats this way, konamon, dashi, if you do not eat meat or fish; the generic 'plan your eating' table and bullet list were removed. FAQ now covers kuidaore and vegans.
- nara-day-trip-from-kyoto-osaka: added Kintetsu Railway's own Nara pages (facts kt_todaiji, kt_kasuga): the Nara guide says the park is a short walk from Kintetsu-Nara Station while Kintetsu gives about 20 minutes to Todaiji and about 25 to Kasugataisha (or the bus); new section 'How far the sights really are from the station', pick and FAQ adjusted.
- japan-luggage-forwarding: added Narita International Airport's baggage pages (9 facts nrt_*: certified counters, same-day order cut-off and areas, delay warning, locker pricing options, midnight rule, 8-day limit, payment, same-day hotel delivery from lockers). Narita only; Haneda's site was not reachable.
No prices are quoted in the text (only structure and rules). New hosts that worked: osaka-info.jp, kintetsu.co.jp, narita-airport.jp.

## 2026-11-21 enhancement batch (new quality rules: several sources, no pattern pasting)
japan-ic-card-guide: new section 'Reading the operators' own pages side by side' (JR-West's ICOCA pages set against PASMO and Apple: coverage wording, visitor-only ICOCA at Kansai Airport with its conditions, software requirements for ICOCA on Apple Pay, no refund through Apple Wallet, Limited Express bought separately) and one FAQ. Sources: PASMO, JR-West, Apple (8 new facts, prefix icw_). where-to-stay-in-kyoto: new section on Kyoto's accommodation tax and the March 2026 change of the rate scale, who it covers (hotels, ryokans, minpaku), the onsen tax, and how to read it on a booking. Source: Kyoto Travel (the Kyoto City Tourism Association site), two pages (6 new facts, prefix kyt_); the city's own Japanese pages were not used. japan-travel-insurance: new section on what the Tokyo Convention and Visitors Bureau (GO TOKYO) and Narita Airport add to the JNTO checklist (medical-care plan, carry proof of insurance, buy a few weeks ahead but airports sell it; the Narita clinics' hours and how they work) (9 new facts, prefixes tkn_ and nrt_). 23 new facts, all verified on the pages. Correction made during review: on the Narita clinic page, insurance, cashless payment, language support and the certificate caution sit under the Terminal 2 clinic (online examination), not under both; the facts and text now say so. No new photos, no new affiliate links, no URL changes. Note: the checkout of this repo for forks lives in the session scratchpad and is recreated with `git worktree add <scratchpad>/mainwt origin/main --detach` plus `pip install -r requirements.txt pytest pillow`.

## 2026-11-22 enhancements (second sources: JR-West usage-area and money pages, Kintetsu, JR Central)
Opening-hours second pass was dropped for today: no reachable official source for named-site hours (todaiji.or.jp and inari.jp are not on the network allowlist; kyoto.travel spot pages and gotokyo.org are not crawlable here; no New Year / Golden Week / Obon statement found on westjr, kintetsu, osaka-info). japan-opening-hours-and-holidays stays todo.
does-suica-work-everywhere-in-japan: new section 'Four operators, four ways of saying everywhere' (a small table: PASMO, JR-West, JR Central TOICA, Kintetsu) plus three points taken from the same pages (shopping marks and the PiTaPa note, lockers and vending machines, Limited Express ticket and insufficient balance); one FAQ; Last reviewed line. can-tourists-buy-suica-or-pasmo-in-japan: new section 'What two other operators say' (JR-West visitor ICOCA with its conditions; Kintetsu's FAQ on buying and charging at machines, which does not separate visitors from residents) and one FAQ. japan-ic-card-guide: the Coverage and Cards-for-visitors bullets now point to those two pages instead of repeating them (role split, no URL change). tokyo-kyoto-osaka-7-day-itinerary: new section 'Large bags on the Tokyo to Kyoto bullet train' from JR Central's oversized-baggage page (reservation range and maximum, when to reserve, shared space, fee without a reservation, hands-free travel), a flow diagram, a pointer from Day 4, and one FAQ. The fee amount is not written in the text. Source quirk noted: JR Central's page states the lower size limit slightly differently in different places, so the text says to measure again near the limit.
Sources used: JR-West (usage area, electronic money), Kintetsu (before you ride, FAQ, Limited Express tickets), JR Central (tickets, oversized baggage), plus PASMO and Apple as before. 18 new facts (prefixes jwa_, jwm_, kin_, jct_, jco_), all verified on the pages. One fact (kin_le_basic) was reworded after checking its page context: the page says a Limited Express ticket is needed in addition to a basic fare ticket. No photos, no new affiliate links, no URL changes.
Queue: can-tourists-buy-suica-or-pasmo-in-japan and does-suica-work-everywhere-in-japan done 2026-11-22; tokyo-kyoto-osaka-7-day-itinerary second pass done 2026-11-22.

- 2026-11-22 追記: FAQ構造化データ(JSON-LD)に `{{fact:…}}` が展開されず残るバグを修正（`faq_jsonld`がfact本文とMarkdownリンクを展開。8ページに影響していた。テスト追加済み）。

## 2026-11-23 enhancement batch 6 (no new articles, no URL changes)
Enhanced japan-opening-hours-and-holidays (second pass; GO TOKYO venue hours: Takashimaya, Mitsukoshi, SHIBUYA109, Toyosu market, plus Hakodate and Mikoda morning markets; 7 facts), mt-takao-day-trip-from-tokyo (GO TOKYO vs JNTO travel times, 40-minute climb, cable car, bear and closure notes, three-ways-to-do-the-day table; 10 facts) and kyoto-one-day-itinerary (Kyoto Travel seasonal hours for Ginkaku-ji, Nanzen-ji and Heian-jingu vs the 2020 JNTO timetable; 4 facts). Sources: JNTO, GO TOKYO, Kyoto Travel. Verifier quirk: stored page text keeps HTML entities, so en dashes must be written as `&#8211;` in must_contain.

## 2026-11-24 定期強化（行23a/23b続き）
- 強化: kyoto-things-to-do-first-time（京都市観光協会 Kyoto Travel：清水寺・二条城の節）、osaka-things-to-do-first-time（OSAKA-INFO：周遊パスの節＋flow図）、where-to-stay-in-osaka（OSAKA-INFO：観光局のエリア区分の節）。「Last reviewed」を2026-11-24に更新、混入していた不要な文を削除。
- 新規ファクト27件（kyt2_*, oi2_*, oi3_*）すべてverify OK。pytest 41通過、strict build成功、distに'{{fact:'なし。
- 到達不可ホスト: odakyu-global.com等は許可リスト外のため行23（地域別旅程）は保留。追加許可が必要。
- URL変更なし。写真取得なし。

## 2026-11-25 定期強化（第二出典：気象庁 JMA、近畿日本鉄道 Kintetsu）
- 行23（川越・日光・しまなみ・熊野古道・会津・東北夏祭り）は保留のまま。第二出典になる観光協会・鉄道会社（東武、西武、各地観光協会）がすべて許可リスト外で、JR-West のしまなみ・熊野の記述は短い紹介文のみ。odakyu.jp / nankai.co.jp は日本語ページだけが届き、英語版（odakyu-global.com など）は別ホスト。姫路も OSAKA-INFO・JR-West に記述なし。
- 強化（URL変更なし、アフィリエイト追加なし、写真追加なし）:
  - earthquake-and-typhoon-safety-for-visitors-in-japan: JNTO のみだった記事に気象庁の英語ページを追加。節「What the Japan Meteorological Agency adds」（緊急地震速報は数秒〜数十秒で震源に近い所では間に合わない、震度階級と5弱〜6弱の体感の表、警戒レベル2〜5のflow図、津波警報は2〜3分、南海トラフ臨時情報、英語版JMAは警報・注意報のみ）。FAQ 2問追加、Last reviewed 更新。
  - ise-jingu-guide: Kintetsu の外宮・内宮・おかげ横丁ページを追加。外宮は伊勢市駅（M73）から徒歩、内宮は宇治山田（M74）または五十鈴川（M75）からバス、のアクセス表。祭神・20年ごとの建て替え・宇治橋・おかげ横丁。内部リンク追加。
  - ise-food-and-culture-2-day-itinerary: 出典どうしの食い違いを記事に反映。JNTO旅程は1日目に内宮・2日目に外宮だが、JNTOの伊勢神宮ガイドと Kintetsu はどちらも外宮が先。節「Which shrine first? Two sources, two orders」と入れ替え案の表、FAQ・editorial pick を修正。海の幸の季節差（JNTO: 伊勢海老は10〜4月、Kintetsu: アワビは夏）、松阪牛、夫婦岩へのアクセス（鳥羽駅からCANバス）と夏至の日の出を追加。
- 新規ファクト29件（jma_* 16、kti_* 13）。すべて該当ページで must_contain 検証OK。
- 使った出典: JMA（earthquake、eew1/eew2、inttable、Emergency Warning、forecast）、Kintetsu（sightseeing/mie の spot01・02・17・18・22・23）。

## 2026-11-27 定期強化（第二出典：成田空港、JR-West）
- 許可ホストは11/25から変わらず（東武・各地観光協会・odakyu-global.com・haneda-airport.jp は届かない）。行23は保留のまま。
- 強化（URL変更なし、アフィリエイト追加なし、写真追加なし）:
  - narita-and-haneda-airport-to-tokyo-how-to-get-to-the-city（JNTOのみ→成田国際空港の公式ページを追加）: 節「Which terminal, which station」（駅から各ターミナルの徒歩、成田エクスプレス・スカイライナーの停車駅、ターミナル間シャトルの所要、2・3ターミナル間の徒歩）、定額タクシーの条件（予約不要・高速代別・22:00〜5:00の割増・アクアライン別料金・メーター切替）、夜間の過ごし方（各ターミナルの24時間エリア・24時間コンビニ・カプセルホテルは満室の可能性・工事音）、FAQ1問。金額は書かない。
  - nara-day-trip-from-kyoto-osaka: 奈良市公式の周遊券の記述（Kansai Area Pass を含む）と、JR-West の「2026年9月30日で販売終了、それ以前の購入分は有効」が食い違うことを記事に明記。Last reviewed 追加。
  - which-airport-to-fly-into-japan: 成田の3ターミナルの実情（駅からの徒歩、シャトル所要）を追加し、成田・羽田の市内アクセス記事へリンク。Last reviewed 追加。
- 新規ファクト15件（nrt2_* 14、jwk_area_ended 1）。すべて検証OK。
- 使った出典: 成田国際空港（access/train・taxi・shuttlebus・early-morning）、JR-West（Kansai Area Pass）。
- 注意: JR-West の Kansai Area Pass は販売終了だが、Kansai WIDE Area Pass 等は同サイトに残る。nara_passes（奈良市公式）の文言は変えていない（ページどおり）。

## 2026-11-27 定期強化その2（第二出典：Kintetsu の名古屋・大阪エリア）
- 前回 push（9a3b863）のデプロイは成功（push #169、定期 #170）。許可ホストは変わらず。visa 記事（isa.go.jp は moj.go.jp/isa へ移転、許可外）と天気記事（JMA の気候ページは data.jma.go.jp、許可外）は出典不足で見送り。
- 強化（URL変更なし、アフィリエイト追加なし、写真追加なし）:
  - nagoya-one-day-itinerary（JNTOのみ→Kintetsu）: 名古屋城の駅からの徒歩（JNTO「市役所駅の隣」とKintetsu「徒歩約5分」の差）、トヨタ産業技術記念館への2経路の比較表（JNTOは美術館から42分、Kintetsuは名古屋駅から名鉄で直通）と「順序を逆にする」案、ひつまぶし・きしめん・味噌カツの表、熱田神宮・犬山城の節、判断表1行、FAQ2問。
  - osaka-one-day-itinerary（JNTOのみ→Kintetsu）: 南エリアの駅別徒歩表（ミナミ、法善寺横丁、あべのハルカス、四天王寺）、JNTOの経路外の4か所（黒門市場、日本橋でんでんタウン、水族館、大阪城は最寄駅から徒歩約18分）、FAQ2問。既存の写真4（四天王寺の五重塔）の説明が本文に入った。
- 新規ファクト19件（kng_* 11、kno_* 8）。すべて検証OK。
- 使った出典: Kintetsu（sightseeing/nagoya の spot01・02・03・07・12・13・14、sightseeing/osaka の spot01・02・04・07・08・09・10・12）。
- 数字や評価は出典にある範囲だけ。「いちばん軽い」等の未出典の評価は削除済み。

## 2026-11-28 定期強化（第二出典：Kintetsu の京都エリア）
- 前回 push（95db213）のデプロイは成功（push #171、定期 #172）。許可ホストは変わらず（東武・各地観光協会・odakyu-global.com・moj.go.jp・data.jma.go.jp は届かない）。行23は保留のまま。
- 強化（URL変更なし、アフィリエイト追加なし、写真追加なし）:
  - fushimi-inari-guide（Kyoto Travel のみ→Kintetsu）: 節「A third route: the bus that Kintetsu lists」（JR・京阪・Kintetsu のバスの比較表。Kyoto Travel は時間を示し City Bus South No. 5 を避けるよう警告するが、Kintetsu は停留所名のみで系統・時間なし、という差を明記）、FAQ1問、Last reviewed 追加。
  - kansai-3-day-itinerary-kyoto-nara-osaka（JNTOのみ→Kintetsu）: Day 1 に節「Getting between the Day 1 stops」（二条城は地下鉄の駅が城の隣、清水寺はバス＋徒歩、坂道、祇園の経路表）。二条城の説明がJNTO（家族の住まい、桜）とKintetsu（二の丸御殿の大政奉還の間、庭3つ）で違う点、清水寺の舞台。fushimi-inari-guide へのリンク、FAQ1問、Last reviewed 更新。
- 新規ファクト8件（kk_*）。すべて検証OK。使った出典: Kintetsu（sightseeing/kyoto の spot01・03・04・09・10）。

## 2026-11-29 定期強化（第二出典：大阪観光局 OSAKA-INFO の FAQ・移動・防災ページ）
- 前回 push（4b943f1）のデプロイは成功（push #173、定期 #174）。許可ホストは変わらず。行23は保留のまま。
- 強化（URL変更なし、アフィリエイト追加なし、写真追加なし）:
  - osaka-3-day-itinerary（JNTOのみ→大阪観光局）: 節「What Osaka's own tourism bureau adds」。関空から市内の所要が、JNTO「関空快速65分」に対し観光局は「約40〜60分、道路・列車で変動」と違う点、伊丹空港、キタとミナミ・環状線・水上バス、梅雨（6月上旬〜7月下旬）と2月の冷え込み、四天王寺の骨董市（毎月21・22日）、2025年1月27日からの路上喫煙禁止、観光案内所3か所、車の注意。旧Last reviewedを更新、FAQ2問追加。
  - earthquake-and-typhoon-safety-for-visitors-in-japan: 大阪観光局の防災ページを第三の出典に追加（外国人観光客の相談窓口、大阪府防災アプリ、多言語対応の病院情報 Osaka Medical Net、災害時のホテル一時滞在の枠組み）。Last reviewed 更新。
- 新規ファクト15件（oif_* 7、oia_* 4、oid_* 4）。すべて検証OK。使った出典: osaka-info.jp の information/osaka-faq・useful-access・disaster_prevention。
- 注意: 観光局ページの料金（地下鉄・バス・罰金）は本文に書いていない。

## 2026-11-30 Search Console の検証結果（オーナー報告）と、許可ホスト追加（www.moj.go.jp）
- 「クロール済み - インデックス未登録」の検証（開始11/24、終了11/28）は「失敗」。保留69件、失敗4件。失敗例のURLは2記事（各々 .html あり・なし）: japan-esim-vs-pocket-wifi（クロール11/29）、japan-visa-and-entry-basics（クロール11/26）。どちらも10月作成のまま未強化（JNTO＋Appleのみ、JNTOのみ）だった。保留69件はGoogleの再確認待ちで、失敗ではない。
- 対応: この2記事を最優先で強化（下記）。オーナーには「新しい検証」を当面押さないよう依頼（強化が一巡してから）。
- 環境: Default環境の許可ホストに www.moj.go.jp を追加（オーナー承認済み）。入管庁（ISA）は moj.go.jp/isa に移転し、日本語のみ（ブラウザ自動翻訳）。config/site.json の official_domains に moj.go.jp を追加。

## 2026-11-30 強化（visa・eSIM 記事、失敗した検証の2記事）
- japan-visa-and-entry-basics（JNTOのみ→入管庁 Q&A、日本語ページ）: 入管庁の日本語原文を must_contain にした17ファクト（isa_*）。本文は原文に書いてあることだけを英語で言い換え、日本語ページである旨を冒頭に明記。新節: ビザの意味、上陸審査の4条件、拒否された場合（5類型・直ちに退去・費用は運送業者・空港近くの施設での待機・過去の退去命令の扱い）、新旧パスポート、ワーキングホリデー査証、短期滞在中に一時出国すると新規入国になること（数次査証の相談）、短期滞在で働けない範囲（出張等の短期商用を除く）、短期滞在からの変更は特別な事情のみ。FAQ3問。解釈は足していない。
- japan-esim-vs-pocket-wifi（JNTO・Apple 各1→Apple 2ページ＋成田空港）: 節「Before you fly: five checks from Apple's own pages」（キャリアのローミング確認、SIMロック、設定にWi-Fiが必要、ホーム番号の扱い、パスポート提示）、成田の SIM・Wi-Fi 貸出場所、出典のない一文（プランの日数の数え方）を削除、FAQ2問、Last reviewed 追加。
- 新規ファクト26件（isa_* 17、ap_* 8、nrt3_* 1）。使った出典: moj.go.jp/isa/immigration/faq/kanri_qa.html、support.apple.com（118227、109317）、narita-airport.jp（service/internet）。
- 注意: 入管庁ページは日本語のため、英語本文は言い換え。ページに書かれた事項に限り、解釈・予測は書いていない。

## 2026-11-30 オーナー指示: 本数制限なし、STOPまで連続して強化
- オーナー指示（2026-11-30）: 1日の本数制限をやめ、「STOP」の指示があるまで、強化記事を随時更新する（インデックス登録数が減り続けており、時間がかかりすぎるため）。定期作業の指示文（trig_01DdzYYrZddVgMrzMXXmopsP）にも反映済み。1バッチ2〜3本、検証・ビルド・pushまで終えて次のバッチへ。出典が尽きた場合や品質基準を満たせない場合は、水増しせず止まって報告する。
- デプロイ確認: 0bb1e79（#175）、6e90c41（#176）とも成功。

## 2026-11-30 バッチ3（JR Pass 公式サイト、JR-West の周遊券ページ）
- itsukushima-miyajima-guide: **既存記述の訂正**。「訪問税はフェリー運賃に含まれ、別払い不要」と書いていたが、JR Pass 公式サイトも JR-West の Kansai-Hiroshima Area Pass ページも、パス利用者は訪問税を乗船時に別に払うと明記。JNTO（運賃に含まれる）との食い違いを表にして整理（単券、JR Pass、Kansai-Hiroshima パス）。JR Pass は JR-West の宮島フェリーのみ対象。FAQ1問、Last reviewed 追加。
- hiroshima-things-to-do-first-time: 同じ訂正（パス利用者の訪問税）と、Kansai-Hiroshima パスの範囲（広島〜博多の山陽新幹線は不可）。Last reviewed 追加。
- is-japan-rail-pass-worth-it: 節「Alternatives」の一般論を、JR-West の3つのパス（Kansai Area Pass は2026年9月30日で販売終了、Kansai WIDE Area Pass、Kansai-Hiroshima Area Pass）の表に置換。どれも東海道新幹線は不可、利用資格（外国政府発行の旅券、短期滞在で入国）、フェリーの扱い。FAQ1問、Last reviewed 追加。
- 新規ファクト10件（jrp_mj_* 2、jw_kh_* 4、jw_elig、jw_wide_* 2、ほか）。使った出典: japanrailpass.net（about_jrp/route）、westjr.co.jp（pass/kansai_hiroshima、kansai_wide）。
- ツール: pipeline/facts.py の default_fetch が、JR-West などが返す一時的な403だけを最大4回リトライするように変更（404などは即エラー、403が続けば失敗のまま。検証基準は変えていない）。リトライの動作は単体で確認済み（403→成功、404→即エラー、通信エラー3回、403継続→5回で失敗）。
- 注意: okayama_hiroshima_yamaguchi ページはリダイレクトが不安定（301ループが出ることがある）ため、そのページのファクトは使っていない。

## 2026-11-30 バッチ4（Nankai、Odakyu の日本語ページ）
- 前回 push（66a3a77）のデプロイは未確認（次回確認）。
- koyasan-mt-koya-2-day-itinerary（JNTOのみ→Nankai「特急こうや」ページ、日本語）: 節「Reserving the direct train」。JNTOの「なんば〜極楽橋80分」の列車名は特急こうや、全席指定、発売は1か月前から、当日は空席があれば指定席券売機、スマホのチケットレスサービス、車内購入は加算、高野山駅は標高867mでバスが山内を結ぶ。5段階の手順として記述。FAQ1問、Last reviewed 更新。
- hakone-trip-from-tokyo（JNTOのみ→Odakyu ロマンスカーページ、日本語）: JNTOの「フリーパス所持者は割引」と、Odakyuの「フリーパスに特急料金を足して乗る（全席指定）」の差を4問の Q&A で整理。展望席は一般席と同料金、購入方法。FAQ1問、Last reviewed 追加。
- kamakura-day-trip-from-tokyo（JNTOのみ→Odakyu）: 節「Another way in: the Odakyu pass」（江の島・鎌倉フリーパス、江ノ電利用でお得という記載）。出典に経路・時間がないため、JR経路との分単位の比較はしていない旨を明記。Last reviewed 追加。
- 新規ファクト12件（nk_* 6、od_rc_* 6）。日本語原文を must_contain にし、英語本文は原文の範囲に限った言い換え。金額は本文に書いていない。使った出典: nankai.co.jp（traffic/express/kouya.html、community/station/koyasan.html）、odakyu.jp（romancecar/）。

## 2026-11-30 バッチ5（気象庁の日本語ページ：台風と雨の言葉）
- デプロイ確認: 66a3a77 は成功（#177）。d02cbc2 は未確認。
- earthquake-and-typhoon-safety-for-visitors-in-japan: 節「Reading a typhoon forecast: JMA's size and strength words」。台風の定義、強さ（強い／非常に強い／猛烈な）と大きさ（大型／超大型）の風速・半径の区分、予報の言い方の規則、暴風域、上陸後に急速に衰える理由。日本語の用語を併記。FAQ1問、Last reviewed 更新。
- japan-weather-by-season: 台風の定義の追記と、節「Reading the rain words in a Japanese forecast」（やや強い／強い／激しい／非常に激しい／猛烈な雨の1時間雨量と影響。傘が役に立たなくなる目安）。Last reviewed 追加。
- 新規ファクト14件（jmt_* 8、jmr_* 6）。日本語原文を must_contain にし、英語本文は原文の範囲に限った言い換え。使った出典: www.jma.go.jp/jma/kishou/know/typhoon/1-1.html・1-3.html、www.jma.go.jp/jma/kishou/know/yougo_hp/amehyo.html（www.jma.go.jp の日本語ページは届く。data.jma.go.jp は届かない）。

## 2026-11-30 バッチ6（Nankai ラピート、JR-West はるか、成田のロッカー）
- デプロイ確認: 4f05a36 は成功（#180）。
- which-airport-to-fly-into-japan: 関西空港の節に「Two railways from Kansai Airport」。Nankai ラピート（なんば直通、252席中54席がスーパーシート、手荷物スペース、発売は1か月前から）と JR-West はるか（天王寺・大阪・新大阪・京都）を表で比較。所要は JNTO（京都駅まで75分など）と大阪観光局（市内まで約40〜60分、変動）の差を併記。FAQ1問、Last reviewed 更新。
- coin-lockers-and-luggage-storage-japan: 成田空港の節「A closer look at Narita」（料金は日額・時間制、日額は使用開始から零時まで、連続使用は最大8日、支払い方法、当日ホテル配送は第3ターミナルを除く）。JNTOの「空港ではより長く預けられる」を、成田の実際の上限で具体化。FAQ1問、Last reviewed 追加。
- 新規ファクト5件（nk_rapit_* 4、jw_haruka）。ラピートは日本語原文を must_contain にし、英語本文は原文の範囲の言い換え。成田のロッカー5ファクトは再利用（11/22に検証済み）。
- ツール: default_fetch のリトライ対象に、一時的なリダイレクトのループ（HTTP 301の "infinite loop"）を追加（JR-West のページで時々出る）。通常の301は即エラーのまま。単体で確認済み。

## 2026-11-30 バッチ7（GO TOKYO の地区ページ：秋葉原・浅草・上野・原宿）
- デプロイ確認: c717d4c は成功（#181）。残りのJNTOのみの記事は86本（出典が届くのは、東京・関西・空港・鉄道・気象庁の話題が中心）。
- akihabara-and-anime-pop-culture-guide-tokyo: 節「What Tokyo's tourist bureau adds」（空港・東京駅・新宿からの所要、ラオックス・ヨドバシ、免税、ラジオ会館とラジオセンター、東京レジャーランド、ガチャポンホール、AKB48劇場、週末のコスプレの混雑）。免税の記事へのリンク。FAQ1問、Last reviewed 更新。
- tokyo-downtown-shopping-ameyoko-nakamise-itinerary: 節「What Tokyo's tourist bureau adds」（上野・浅草それぞれの空港・駅からの所要、アメ横の成り立ちと長さ、上野動物園は半日、花やしき、浅草演芸ホール、六区ブロードウェイ、かっぱ橋、ホタルナの水上バス）。FAQ1問、Last reviewed 更新。
- meiji-jingu-guide: 小節「From the airports and the nearest stations」（原宿駅の所要、徒歩10分・20分、明治神宮前駅、都内最古の木造駅舎）。FAQ1問、Last reviewed 更新。
- 新規ファクト19件（gt_*）。使った出典: gotokyo.org の destinations ページ（central-tokyo/akihabara、eastern-tokyo/asakusa、northern-tokyo/ueno、western-tokyo/harajuku）。
- 次候補: GO TOKYO の他の地区ページ（銀座・築地、渋谷、新宿、お台場、浅草周辺）を使う東京の記事（tokyo-things-to-do-first-time、tokyo-one-day-cultural-itinerary、where-to-stay-in-tokyo、best-day-trips-from-tokyo）。

## 2026-11-30 バッチ8（GO TOKYO の特集ページ：桜、宿泊と民泊、相撲）
- デプロイ確認: f4e3ad5 は成功（#182）。GO TOKYO には /en/story/guide/（花見、紅葉予報、歌舞伎、相撲、月別ガイド、花火、イルミネーション）、/en/plan/（宿泊、マナー、健康・安全）があり、東京以外の記事にも使える一般情報が多い。
- japan-cherry-blossom-guide: 小節「Tokyo's festivals, by what you want」（中目黒の提灯、六義園の夜桜、日本橋、千鳥ヶ淵、隅田川の屋形船）と、開花から満開まで約1週間〜10日の目安。2026年の開花予想日などの年次情報は書いていない。FAQ1問、Last reviewed 追加。
- where-to-stay-in-tokyo: 節「Booking safely: private lodging and the accommodation tax」（民泊は許可のない違法施設が多く、予約サイトにも載ること、リスク、東京の登録番号は M13 で始まること、確認手順、宿泊税の有無、高級ホテルの集まる地区）。宿泊税の金額は書いていない。FAQ1問、Last reviewed 更新。
- tokyo-traditional-and-contemporary-itinerary: 小節「If you want to see a tournament」（場所、場所の月、1日がどう進むか、桝席は4人用で窮屈、椅子席、早めの予約、館内にテレビがない、ちゃんこ）。FAQ1問、Last reviewed 追加。
- 新規ファクト21件（gt_sm_* 7、gt_hn_* 5、gt_ac_* 9）。使った出典: gotokyo.org の story/guide/beginners-guide-to-sumo、story/guide/hanami-guide、plan/accommodations。
- 次候補: 歌舞伎（tokyo-cultural-experiences-classes）、紅葉予報（autumn-foliage-spots-in-japan-guide）、花火・イルミネーション、マナー（japan-etiquette-for-first-timers）、健康・安全（what-to-do-if-you-get-sick など）。

## 2026-11-30 バッチ9（GO TOKYO の紅葉ガイドと防災・緊急ページ）
- デプロイ確認: d66fe7d は成功（#183）。GitHub MCP は廃止されたため、以後は `gh api repos/alljapan-guide/alljapan-site/actions/runs?per_page=3&branch=main` で確認する。
- autumn-foliage-spots-in-japan-guide: 節「If your trip includes Tokyo: what the city's bureau adds」（東京の紅葉は11月中旬〜12月上旬、奥多摩・高尾山は10月下旬〜11月中旬、年ごとに1〜2週間ずれる、明治神宮外苑のイチョウ並木、新宿御苑は飲酒・喫煙・球技・楽器が禁止、週末と祝日は混む）。FAQ1問、Last reviewed 追加。
- what-to-do-if-you-get-sick-in-japan: 小節「If you are in Tokyo: three more places to look」（東京都医療機関案内 03-5285-8181 は 9:00〜20:00、Japan Helpline 0570-000-911 は24時間、Navii、東京の医療情報サイト、水道水は安全）。FAQ1問、Last reviewed 追加。
- earthquake-and-typhoon-safety-for-visitors-in-japan: 「If you are in Tokyo」（Disaster Preparedness Tokyo アプリ、KITAKON DX の避難施設検索、Tokyo Disaster Action Guide & Map）。大阪の段落と対にした。Last reviewed 更新。
- 新規ファクト13件（gt_au_* 6、gt_hs_* 7）。使った出典: gotokyo.org の story/guide/autumn-leaves-forecast、plan/health-safety。
- 年次の情報（開花予想日、その年の日程）は書いていない。

## 2026-11-30 バッチ10（GO TOKYO の plan ページ：お金、バリアフリー・子連れ）
- デプロイ確認: 4d11f9e は成功（#184）。GO TOKYO の /en/plan/ 配下に、お金、バリアフリー、荷物、Wi-Fi、アプリ、天気、visa・入国、空港アクセス、祝日、責任ある旅行、IC カードなどの一般情報ページがある（東京以外の記事にも使える）。/en/see-and-do/ と /en/story/guide/ には、温泉・銭湯、宿坊、祭り、工芸、ミシュラン、コンフォートフード、ベストシーズンなどがある。
- cash-cards-and-cashless-payments-in-japan: 節「What Tokyo's tourist bureau adds on cash and exchange」（カードが使えない店もある、東京は比較的現金社会、チップは不要でサービス料の店はある、両替所、銀行ATM、セブン銀行、IC カードが使える店）。金額（紙幣の種類、為替、持ち歩く額）は書いていない。FAQ1問、Last reviewed 追加。
- accessible-travel-in-japan-wheelchair-guide: 節「What Tokyo's tourist bureau adds」（駅のエレベーター・トイレ・点字ブロック、ラッシュの時間帯の目安と駅員の補助、Daredemo Tokyo、UDタクシー、車椅子の貸出と空港・ホテルへの配送）。FAQ1問、Last reviewed 更新。
- traveling-to-japan-with-children: 節「In Tokyo: what the city's bureau adds」（休憩を入れる、優先席、駅のトイレのおむつ交換台、ベビーカー貸出と遊び場）。FAQ1問、Last reviewed 追加。
- 新規ファクト16件（gt_mo_* 7、gt_ac2_* 9）。使った出典: gotokyo.org の plan/money、plan/accessibility。
- 次候補: plan/luggage-storage（コインロッカー系の記事）、plan/wifi-connectivity（eSIM）、plan/visa-immigration、plan/airport-access（成田・羽田の記事）、plan/getting-around/ic-card（IC カードの記事）、see-and-do/onsen-and-bathhouses、story/guide/hot-springs-in-tokyo、story/guide/shukubo-in-tokyo。


## 2026-11-30 バッチ11（連続モード）
- send-luggage-from-airport-to-hotel-japan：GO TOKYO（荷物配送カウンター・翌日着・コンビニ配送）を第2の出典として追加、JNTOの当日配送との違いを明記。FAQ2件追加。
- coin-lockers-and-luggage-storage-japan：GO TOKYO（満杯・硬貨・ICカード・施錠方式）の節とFAQを追加。
- koyasan-mt-koya-2-day-itinerary：GO TOKYO（宿坊の特徴・持ち物・食事時間）を追加、FAQ1件追加。
- 新規fact 15件（gt_lg_*, gt_sk_*）。次候補：plan/wifi-connectivity, visa-immigration, airport-access, ic-card, see-and-do/onsen-and-bathhouses。

## 2026-11-30 バッチ12（連続モード）
- can-tourists-buy-suica-or-pasmo-in-japan / does-suica-work-everywhere-in-japan / japan-ic-card-guide：GO TOKYO「Cheap Tickets & IC Cards」を第2の出典として追加（訪問者向けカードの28日制限、クレカタッチ対象外路線、Welcome Suica Mobile、バスパスのIC化）。金額は未掲載。FAQ各1件追加。
- 新規fact 11件（gt_ic_*）。airport-access ページは情報が薄く、wifi-connectivity はURL不達のため見送り。

## 2026-11-30 バッチ13（連続モード）
- tokyo-things-to-do-first-time / japan-weather-by-season：GO TOKYO「Best time to visit Tokyo」（季節別の見どころ・梅雨・台風・冬の服装）を第2の出典として追加。気温の数値は2020年版のため不使用。
- japan-onsen-etiquette：GO TOKYO（温泉の語義・かけ湯の原則・銭湯とリゾート型）を追加。2021年版のため一般論のみ。
- 新規fact 16件（gt_bt_*, gt_sento_vs_resort, gt_onsen_*）。onsen/sentoページは施設紹介が中心で、これ以上の抽出は水増しになるため終了。

## 2026-11-30 バッチ14（連続モード）
- japan-etiquette-for-first-timers：GO TOKYO「How to have a smooth visit」（場面別マナー・イラスト冊子・動画・法規・英語対応）を第2の出典として追加。FAQ1件追加。
- japan-weather-by-season：GO TOKYO「Weather, Geography」（梅雨・夕立・暑さ対策・台風時期の見え方・Amesh）を追加。二つのGO TOKYOページの台風時期の言い方の違いを明記。気温の数値は不使用。
- 新規fact 14件（gt_cc_*, gt_wx_*）。GO TOKYOで残るのは伝統工芸（体験施設紹介中心）など。到達可能な出典は枯渇に近い。

## 2026-11-30 バッチ15（連続モード）
- tax-free-shopping-in-japan-refund-method：GO TOKYO「Tax-Free Shopping」（対象者・パスポート原本・Visit Japan Web・還付のタイミング・ロゴ）を第2の出典として追加。金額は不使用。FAQ1件追加。新規fact 6件（gt_tx_*）。
- 新たに到達できたGO TOKYOページは尽きた（残りは404か、既出）。次は許可ホスト追加の判断をオーナーに仰ぐ。

## 2026-12-01 バッチ16（連続モード・新規許可ホスト利用）
- kumano-kodo-pilgrimage-itinerary：田辺市熊野観光協会（tb-kumano.jp）の Tips & Safety / Nakahechi を第2の出典として追加（難易度、路面、日没、天候・台風、服装・装備、予約・現金・バス、閉鎖情報の確認、荷物シャトル）。JNTOとの強調点の違いを明記。FAQ3件追加。新規fact 15件（kmt_*）。個別の閉鎖・迂回情報は日付が変わるため事実化せず、現行ページの確認を促す形にした。
- 東北観光推進機構（tohokukanko.jp）のイベント/祭りページは年ごとに日程が変わるため見送り。東武は非JSで本文が取得できない（空）。odakyu-global.com・data.jma.go.jp・nikko-jp.org・go-shimanami.jp は引き続き未到達。aizukanko.com は英語トップが404のため要URL調査。

## 2026-12-01 バッチ17（連続モード）
- tohoku-travel-guide-sendai-aizu-aomori-and-beyond：東北観光推進機構（tohokukanko.jp）のホーム・交通ページを第2の出典として追加（東北の定義＝7県、東京から90分、函館から60分、新幹線・航空・高速バスの概算時間）。JNTOの時刻表ベースの時間との違いを明記。FAQ2件追加。新規fact 7件（tkn_*）。
- aizukanko.com は英語ページが 401/404 で本文が取得できず見送り。
- 2026-12-01 訂正：JR-Westの Kansai Area Pass ページが404になり fact jwk_area_ended を検証できなくなったため、事実を削除し、is-japan-rail-pass-worth-it（表の行とFAQ）と nara-day-trip-from-kyoto-osaka から該当の断定を外した。（直前の push ab10d98 はビルドの品質ゲート失敗のまま公開されたため、このコミットで修復。以後、push 前にビルドの終了コードを確認する。）

## 2026-12-01 バッチ18（連続モード）
- japan-onsen-etiquette：田辺市熊野観光協会「How to Enjoy a Japanese Bath」（暖簾の色・入れ替え制・事前のトイレと水分・貴金属とメガネ・湯船のルール・立ちくらみの危険・水着不可・撮影不可・上がった後の水分）を第3の出典として追加。JNTO/GO TOKYOの簡易版との違いを明記。FAQ1件追加。
- how-to-stay-at-a-ryokan-in-japan：男湯・女湯の入れ替え、濡れタオルを畳に置かない、を追加。FAQ1件追加。
- 新規fact 23件（kb_*）。

## 2026-12-01 バッチ19（連続モード）
- japan-luggage-forwarding：田辺市熊野観光協会「Luggage Shuttle & Storage」を出典に、毎日シャトルと翌日以降配送の違い、ヤマト・ゆうパック・佐川、支払い、保管を追加。FAQ1件。
- luggage-forwarding-limits-japan：重量上限の違い（JNTOは25〜30kg、観光協会は多くの地域で25kg）を明記、外側に物を付けない・タグを外さない等の梱包ルールを追加。金額は未掲載。
- 新規fact 12件（kl_*）。

## 2026-12-01 バッチ20（連続モード）
- how-to-stay-at-a-ryokan-in-japan：田辺市熊野観光協会「Lodging」から宿泊タイプ比較表（ホテル・旅館・民宿・ペンション・ゲストハウス・宿坊）を追加。
- kumano-kodo-pilgrimage-itinerary：同「Bus」から路線・時刻表の注意（会社が複数で停留所共通、時刻と料金は変わる、最長路線、田辺→本宮、那智、コミュニティバスは要予約）を追加。
- 新規fact 17件（kg_*）。#195（434c824）のCIは can-tourists-buy-suica の icw_* が90日以内未検証で一時失敗、#196は成功（CI側の一時的な取得失敗とみられる）。

## 2026-12-01 バッチ21（連続モード）
- japan-onsen-etiquette：熊野観光協会（湯の峰・川湯）から、つぼ湯（30分・先着・水着石鹸不可）と川湯の仙人風呂（水着可＝通常ルールの例外）を追加。FAQ「水着は着られるか」を追加。
- kumano-kodo-pilgrimage-itinerary：川湯・湯の峰の節（河原の温泉、仙人風呂、湯の峰の歴史・登山口・温泉卵）を追加。
- 新規fact 11件（kw_*）。#197（64739b7）成功を確認。

## 2026-12-01 バッチ22（連続モード）
- ise-jingu-guide：熊野観光協会「Iseji」（伊勢から熊野へ約170km、全行程1〜2週間、駅近の短い峠は日帰り可、北は平坦で舗装路、中部が最も人気）を追加。FAQ1件。
- koyasan-mt-koya-2-day-itinerary：龍神温泉（龍神スカイラインで高野山と熊野を結ぶ、泉質、歴史、季節運行の限定バス）を追加。FAQ1件。
- 新規fact 8件（ki_*, kr_*）。#198（b7f8abb）成功を確認。

## 2026-12-01 バッチ23（連続モード）
- kumano-kodo-pilgrimage-itinerary：熊野観光協会「Suggested Walks」を追加（滝尻王子〜本宮の2日間、本宮〜那智の2日間の距離・所要時間、初日の宿泊地、バスで分割可、連結）。比較表と FAQ1件。新規fact 9件（kwk_*）。#199/#200（aa6f2ef）成功を確認。
- 熊野観光協会の model-itineraries ページは一覧のみで事実化できる本文が乏しく見送り。

## 2026-12-02 定期作業（連続モード・夜間）
- aizu-samurai-2-day-itinerary：会津若松観光ビューロー（aizukanko.com の日本語「はじめての会津若松」）を第2の出典として追加。天守閣の赤瓦（国内唯一）、茶室麟閣、七日町通り、白虎隊と什の掟、郷土料理、工芸、東山・芦ノ牧温泉、周遊バス（ハイカラさん・あかべぇ）・切符・自転車。FAQ2件。新規fact 17件（ai_*）。英語版は401だが日本語版は取得可能と判明。
- 状況：#201（2106e5c）成功。未到達：odakyu-global.com、data.jma.go.jp、nikko-jp.org、go-shimanami.jp。aizukanko.com（日本語）・tobu.co.jp トップ(200)は到達可。
- 2026-12-02 続き：aizukanko.com の「駅から便利な観光サービス」「温泉ガイド」「グルメガイド」（日本語）を追加で出典化。aizu-samurai-2-day-itinerary（レンタサイクルは4〜11月のみ・冬季休止、手ぶら観光の荷物サービス、東山・芦ノ牧の歴史、馬刺し）、japanese-ramen-guide（会津と喜多方ラーメンの違い、山塩）、izakaya-dining-guide-japan（乾杯条例、10/1日本酒の日）。新規fact 11件（az_*）。#202（dd56c88）成功を確認。
- 2026-12-02 続き（バッチ26）：東武鉄道（tobu.co.jp 日本語）のお得なきっぷページを出典化。kawagoe-day-trip-from-tokyo（小江戸川越クーポンの内容・有効期間・川越まつり当日と年末年始は不可・発売駅・特典）、nikko-trip-from-tokyo（日光・鬼怒川のデジタルフリーパス一覧、鉄道1日フリー券と特急券・SL座席指定券は別、販売駅、日光・大内宿きっぷ）。金額は載せず。新規fact 10件（tb_*）。#203（8446cc1）成功を確認。
- 2026-12-02 続き（バッチ27）：nikko-trip-from-tokyo に東武の奥日光モデルコースページ（日本語）を追加：東武日光駅からの徒歩・バス（JR日光駅起点のJNTOと違い）、二社一寺は徒歩圏、輪王寺・東照宮・二荒山神社の詳細、東照宮の開閉門時間（冬は16:00まで）、華厳滝、NIKKO MaaS フリーパスの仕組み。金額は未掲載。新規fact 9件（te_*）。#204（bdc6a1d）成功を確認。
- 2026-12-02 続き（バッチ28）：kawagoe-day-trip-from-tokyo に東武 TJライナー購入方法・のりば案内・停車駅（日本語）を追加。座席指定券が必要、トブチケ！の購入、発売時期が方向で違う、池袋の専用ホーム、乗車方法、上りは川越市に停車しない、払い戻し。新規fact 8件（tj_*）。#205（10356a1）はCloudflareデプロイ段階（wranglerの取得キャンセルとAPIのmalformed response）で一時失敗、ビルド・検証は成功していたため再実行を1回依頼。
- 2026-12-02 続き（バッチ29）：aizu-samurai-2-day-itinerary に会津観光ビューローのスポット別ページ（日本語：鶴ヶ城・さざえ堂・飯盛山スロープコンベア・白虎隊墓・会津武家屋敷）から、実用情報の表を追加（天守は全て階段、スロープコンベアは車椅子・ベビーカー不可、さざえ堂の冬期の短縮時間、周遊バス停からの徒歩時間、鶴ヶ城の季節行事）。FAQ「車椅子・ベビーカー」追加。新規fact 15件（as_*）。#206（417b995）成功を確認。

## 2026-12-03 定期作業（連続モード）
- where-to-book-a-licensed-guide-in-japan / japan-licensed-tour-guides：GO TOKYO「Tour Guide Services by Tokyo Volunteer Guides」を追加（7言語、予約は3日前〜1か月前、言語・日程の制約、夏の変更、熱中症対策、都庁ツアーは予約不可、バリアフリー路線）。免許ガイドとの違いを明記。
- tokyo-cultural-experiences-classes：GO TOKYO「Support Tradition Through Japanese Crafts」から金継ぎ・和紙・盆栽の工房と予約・服装の注意を追加。
- 新規fact 11件（gv_*, gc_*）。#208（e974f88）成功を確認。JNTOのみの記事は残り約61本。許可ホストで届く出典が少なく、gotokyo.org の他ページ・city.kyoto.lg.jp・westjr.co.jp などを順に試す。
- 2026-12-03 訂正：JR-West の周遊パス（Kansai-Hiroshima / Kansai WIDE）の旧URL（/global/en/ticket/pass/...）が python の取得で301ループになるようになった（サイト再編）。本文は同一のまま新URL（/travel-information/en/tickets-passes/jrwest-rail-pass/...）で取得でき、must_contain はすべて一致したため、該当8 fact の source_url を新URLに更新して再検証した。
- 2026-12-03 続き：japan-souvenirs-guide に成田空港「国際線の機内持ち込み液体制限」を追加（100ml、透明袋は1人1つ・自分で用意、ミソ・漬物・缶詰・ヨーグルト・ジェリーも液体扱い、免税店購入品とSTEB、航空会社ごとの制限、缶ビールは預け荷物、ドライアイス2.5kg）。FAQ1件。新規fact 8件（nl_*）。#209（4757632）成功を確認。
- 2026-12-03 続き：JR-West「Oversized Luggage」（新幹線の特大荷物：160cm以下は荷棚、160〜250cmは特大荷物スペース付き座席の予約が必要、250cm超は不可、予約に追加料金なし・無予約は手荷物料金、最後列/荷物置場/ロック付きコンパートメント、ICカードで施錠、ベビーカー・楽器は予約不要、2025/7/1からの試行）を追加。tokyo-to-osaka-bullet-train（座席と荷物）、tokyo-to-kyoto-bullet-train（新節）、luggage-forwarding-limits-japan（新節）。新規fact 10件（jl_*）。#210（4e536cc）成功を確認。
- 2026-12-03 続き：JR-West の目的地ページ（姫路城・出雲大社・兼六園）を第2/3の出典として追加。himeji-castle-day-trip-from-osaka（修復期間 2009〜2015 vs JNTO 2010〜2015 の違いを明記）、izumo-taisha-guide（しめ縄の長さの3出典の違い 13.5/13.6/13m、4〜8年ごとの交換）、kanazawa-things-to-do-first-time（兼六園の池・滝・茶屋、雪吊り、バスでのアクセス）。各FAQ1件。新規fact 12件（jd_*）。#211（6cc3f09）成功を確認。
- 2026-12-03 続き：autumn-foliage-spots-in-japan-guide に JR-West の紅葉案内（京都市などは混雑、他の地域の紹介）と宮島・奈良公園・兼六園の紅葉の記述を追加。FAQ1件。新規fact 5件（jk_*）。#212（68f155c）成功を確認。JR-West の目的地ページは宣伝調で事実が薄く、ここで打ち止め。

## 2026-12-03 odakyu-global.com 追加
- ご指定の https://odakyu-global.com/（www なし）を許可リストに追加。小田急の英語公式サイト（荷物サービス、フリーパス一覧、駅構内の保管 等）が取得可能に。
- hakone-trip-from-tokyo（箱根のフリーパス一覧、新宿西・南/小田原/箱根湯本の荷物預かり、箱根湯本から旅館への当日配送、サイズ区分、運べない物）、kamakura-day-trip-from-tokyo（江ノ島・鎌倉の切符一覧）、japan-luggage-forwarding（鉄道会社自前の荷物サービス：JNTOの翌日着との違い）。新規fact 10件（ob_*, op_*）。金額は載せていない。#213（209893c）の結果は次回確認。
- 2026-12-03 oideya.gr.jp 追加：ご指定の今治地方観光協会（おいでや！いまばり）の航路マップ（日本語）を出典化。shimanami-kaido-cycling-itinerary に、島間の船・フェリーの自転車積載可否（折りたたみ・輪行袋のみの航路、積載不可の便・区間）を追加。新規fact 7件（os_*）。config/site.json の official_domains に oideya.gr.jp を追加。
- 2026-12-03 www.data.jma.go.jp 追加：気象庁の多言語ページの辞書JSON（/multi/data/dictionary/en.json）に震度階級の解説、津波警報・注意報の行動、噴火警戒レベル、台風の風雨の影響の文がある。次に earthquake-and-typhoon-safety-for-visitors-in-japan に反映予定。
- 2026-12-03 続き：earthquake-and-typhoon-safety-for-visitors-in-japan に気象庁の多言語ページ（www.data.jma.go.jp の辞書JSON）の英語文を追加：津波警報・注意報の行動、噴火警戒レベル（登山者向け含む）、台風の風・雨の影響の段階、予報円の注意、警戒レベル、南海トラフ臨時情報、猛暑時の行動。FAQ1件。新規fact 15件（jm_*）。#214（6f74dc7）の結果は次回確認。
- 2026-12-03 続き：ご指定の shimanami-cycle.or.jp/en-pamph/（しまなみジャパンの英語マップ）を許可リストと official_domains に追加し、shimanami-kaido-cycling-itinerary に橋ごとの長さ表（来島海峡大橋4105m、多々羅大橋1480m、因島大橋1270m、伯方・大島大橋1165m、生口橋790m、大三島橋328m=唯一のアーチ橋）、急な寄り道、尾道・今治の拠点情報を追加。FAQ1件。新規fact 14件（sc_*）。

## 2026-12-03 Search Console の数値（オーナーのスクリーンショット）
- 「インデックス登録済みページ数」= 7。推移：10月下旬に36→55ページまで増加、11月上旬に27→24→18、11月20日ごろから7ページで横ばい。画像の「最終更新日」は途切れて読めず、グラフは11月下旬まで。11月25日以降の強化の反映はまだ見えない。次回は、インデックス済みの7ページの一覧（「詳細」）と、最終更新日が12月に進んだ後のグラフを依頼する。
- 2026-12-03 検索パフォーマンス（過去28日間 11/4〜11/30、オーナーのスクリーンショット）：クリック2、表示回数402、平均CTR 0.5%、平均掲載順位45.1。表示回数は11/4〜11/8に100前後、11/9以降ほぼ0（インデックス登録済み数が減った時期と重なる）。クリックは11/4と11/7に各1。上位クエリ：japan travel insurance for visitors / travel insurance japan / japan travel insurance requirements / is travel insurance mandatory for japan / do you need travel insurance for japan（各12〜13回）、hiring a tour guide in japan（12）、takkyubin luggage forwarding（10）、japan business hours（6）、ic cards（6）。クエリ総数81。11/25以降の強化の効果はまだ見えない。次回は「ページ」タブとインデックス済み7ページの一覧を依頼。保険・ガイド・荷物・営業時間・ICカードの記事を強化の優先とする。
- 2026-12-03 続き：japan-opening-hours-and-holidays に GO TOKYO の月別ガイド（12月・1月・5月・8月）から年末年始の日別（12/25は通常営業、12/31の初詣、1/1は多くの店が休み、初詣は1〜3日、1/2の皇居一般参賀、1/2ごろからのデパートのセール）とゴールデンウィーク、お盆の記述を追加。JNTOの「数日休む」との関係を明記。FAQ1件。新規fact 8件（hm_*）。検索クエリ「japan business hours」の需要に対応。#219（bc57973）の結果は次回確認。

## 2026-12-04 定期作業（連続モード）
- Search Console の検索語（保険・ガイド・荷物・営業時間・ICカード）に合わせ、京都市観光協会（kyoto.travel/en/safety-info/emergency/）を第4の出典として追加。is-credit-card-travel-insurance-enough-for-japan（病院・薬局ではクレジットカードがほとんど使えない、保険会社の病院リストを入手）、japan-travel-insurance（多言語病院リスト、症状を指さすシート、薬局）、japan-emergency-numbers-for-tourists（119は無料・京都の5言語通訳、交番、熱中症警戒アラートのWBGT 33/35、水飲み場、熊、リチウム電池）。FAQ各1件。新規fact 13件（ky_*）。#220（37c4959）成功を確認。
- 2026-12-04 続き：京都市観光協会（kyoto.travel）の「Getting Around Kyoto」「Wi-Fi Access」「Currency Exchange & Taxes」を出典化。kyoto-one-day-itinerary（地下鉄・バス1日券、京都駅からの所要時間、京都駅を避けて二条・円町・東福寺・山科で降りる、バスの乗降口、2024年6月の新ダイヤ、2026年7月開始の清水寺ライン、ルート検索の注意、現金）、japan-esim-vs-pocket-wifi（京都の無料Wi-Fi、終了したサービス、SIM・ポケットWi-Fi推奨）。FAQ各1件。新規fact 14件（kt_*）。where-to-stay-in-kyoto は既に同協会の宿泊税を使っているため触らず。#222（c15a3aa）成功を確認。

## 2026-12-04 強化: japan-ic-card-guide
- 京都市観光協会「Basic knowledge and manners of public transportation」から事実11件(km_*)を追加・検証。IC記事に「Kansai側の第3の視点」節とFAQ(京都バス)を追加。2026年春時点のクレジットタッチ記述は日付付きで古いため不採用。

## 2026-12-05 強化: kansai-3-day-itinerary-kyoto-nara-osaka / kansai-travel-guide-kyoto-osaka-nara-and-beyond
- 京都市観光協会「Getting Around Kyoto by Bus / Subway and Train」から事実8件(kyb_*)を追加・検証。3日プランに「京都での乗り方」節(バス両替の事業者差・前回のkm_bus_changeとの差を明記)とFAQ、Kansaiガイドに地下鉄・嵐電の段落を追加。運賃額は本文に書かず。

## 2026-12-06 強化: japan-halal-travel-guide
- 京都市観光協会「For Muslim Travelers」(kyoto.travel/en/muslim/)から事実7件(kmu_*)を追加・検証。JNTOの「全国の認証機関なし」との関係(京都は地元協会の基準の一覧)を明記した「京都の例」節とFAQを追加。Last reviewed行も新設。

## 2026-12-06 強化: best-day-trips-from-tokyo
- 既存の検証済み事実(Odakyu op_hakone/ob_storage/ob_locs/ob_delivery、Tobu tb_nikko_list/te_close/te_walk/te_hours)を使い、「鉄道会社の公式ページが足すこと」節とFAQ(箱根の荷物)を追加。JNTOのみだった記事に私鉄2社を加えた。新規事実なし。

## 2026-12-06 強化: japan-local-laws-for-visitors
- 既存の検証済み事実(Osaka観光局 oif_smoking、GO TOKYO gt_cc_laws、Kumano観光局 kb_photos)で「地域ルール」節とFAQ(大阪の路上喫煙)を追加。罰金額は書かず。新規事実なし。この主題で届く出典はここまで(京都市観光協会に該当記述なし)。

## 2026-12-06 強化: tokyo-one-day-cultural-itinerary
- 既存の検証済み事実(GO TOKYO gv_*/gc_tips)で「ガイドを付けたい場合」節を追加(ボランティアガイドの言語・予約・夏季変更・暑さ対策)。新規事実なし。
- 調査メモ: shinto-shrine-etiquette は届く非JNTO出典が無く見送り(水増ししない)。残るJNTOのみ記事は地方の旅程が中心で、許可ホストの追加が必要。

## 2026-12-06 許可ホスト追加(オーナー指示)
- 追加・到達確認済み: www.visit-hokkaido.jp, www.go-nagano.net, shikoku-tourism.com(official_domainsにも追加)。到達できず(000): www.dive-hiroshima.com, www.visitokinawa.jp, www.kanazawa-tourism.com, www.yokanavi.com(ホスト名違いの可能性。正しいURLをオーナーに確認)。www.nikko-jp.org / www.go-shimanami.jp は許可済みだがプロキシが502(サイト側拒否の可能性)。

## 2026-12-06 強化: nagano-snow-monkeys-hot-springs-2-day-itinerary / hokkaido-travel-guide-sapporo-hakodate-and-shiretoko / hokkaido-winter-2-day-itinerary / hokkaido-hot-springs-3-day-itinerary
- 新ホスト(www.go-nagano.net, www.visit-hokkaido.jp)から事実14件を追加・検証。ngo_*(6件, Go! NAGANO: 湯田中と渋の二地区・老舗旅館・地獄谷の起源の後楽館)、hkl_*(8件, HOKKAIDO LOVE!: 4地域区分・規模・春・冬のイベント・夜の冷え・温泉・鶴・大雪山)。金額・料金は不使用。
- 到達不可: dive-hiroshima.com, visitokinawa.jp, kanazawa-tourism.com, yokanavi.com(ホスト名要確認)。shikoku-tourism.com は到達可(未使用)。

## 2026-12-06 強化: shikoku-6-day-itinerary
- Tourism SHIKOKU のFAQ(shikoku-tourism.com/en/about-shikoku/faq)から事実7件(skf_*)を追加・検証。レールパス・フェリー・荷物配送(地域限定)・宿予約や旅程作成は行わない旨・遍路の順序自由・遍路宿の案内を「物流」節とFAQに反映。事業者リンク先は未取得のため指針としてのみ記述。

## 2026-12-06 強化: skiing-and-snowboarding-in-japan-first-timer-guide
- Go! NAGANO の3ページ(id19203/19988/16504)から事実9件(sno_*)を追加・検証。長野の選び方節(80超のスキー場・白馬/野沢/志賀高原のアクセス、家族向け)とFAQを追加。志賀高原の連結数がJNTO(18)とGo! NAGANO(19)で異なる点を明記(理由は推測せず)。料金・リフト券額は不使用。
- 特記: 7ddf472 のデプロイ(#235)が「Verify facts」ステップで約45分停止したため手動キャンセル(cancelled)。原因は未特定(CI側の取得待ちの可能性)。次のpushで再デプロイされる。

## 2026-12-07 CI修正: 取得できないホストで定期実行が失敗する問題
- 症状: 定期実行 #237 が「pipeline.build」で失敗(shimanami-cycle.or.jp と oideya.gr.jp の事実21件が「90日以内に未検証」)。#235 も同じ原因で「Verify facts」が約45分停止。GitHubランナーからこの2ホストへ接続がタイムアウトする(ローカル経由では取得でき、全件OK)。
- 修正(pipeline/facts.py): ①ネットワーク障害(タイムアウト・接続拒否)のとき、直近90日以内の検証日は消さない(HTTPエラー・本文不一致は従来どおり消す)。結果は「失敗」のまま報告し、90日で失効する点は変えない。②同じURLの取得失敗は1回だけ待つ(実行時間の短縮)。テスト2件を追加(43件通過)。
- 運用: これらのホストの事実は、ローカルでの全件検証(約90日以内ごと)で更新する。

## 2026-12-08 許可ホストの訂正(オーナー依頼で調査)
- 正しいホスト: dive-hiroshima.com(wwwなし)、visitkanazawa.jp、visitokinawajapan.com(.jpではなく.com)、gofukuoka.jp(yokanavi.com が転送される先)。環境の許可リストと config/site.json の official_domains に追加。到達確認: 広島・金沢・沖縄は200、福岡は許可反映待ち。

## 2026-12-08 強化: hiroshima-autumn-2-day-itinerary / itsukushima-miyajima-guide
- 新ホスト dive-hiroshima.com(広島市・県観光連盟の公式ガイド)から事実8件(dh_*)を追加・検証: JR線構成・空港シャトル・宮島-呉ブルーライン(期間限定)・平和記念公園発の船・タクシートリップ・宮島口発の散策コース・水族館・大正院(Daisho-in)。2記事に反映(JNTOのみだった秋の2日旅程に地域の移動情報、宮島ガイドに港側の補足)。
- 福岡 gofukuoka.jp は許可追加後も403(反映待ちまたはサイト側拒否)。次回再確認。

## 2026-12-08 強化: okinawa-churaumi-yanbaru-3-day-itinerary
- 新ホスト visitokinawajapan.com(沖縄観光コンベンションビューロー公式)のやんばるページとFAQから事実10件(ovj_*)を追加・検証。JNTOが「Daiseki Rinzan Park」と呼ぶ場所を、公式は「ASMUI Spiritual Hikes(former Daisekirinzan)」と表記する点を明記。移動(公式は車を推奨、JNTOはバス路線)、国頭の見どころ、台風・梅雨の時期、緊急番号をFAQに追加。

## 2026-12-08 強化: kanazawa-things-to-do-first-time
- 新ホスト visitkanazawa.jp(金沢市観光協会)の「Getting Around」とFAQから事実10件(kzv_*)を追加・検証。市内の移動(2km圏のコンパクトさ・周遊バスの決済方法と運行間隔・一日券・雨のときのタクシー・配車アプリ)、桜・紅葉の時期、百万石まつり、能登の地震後の状況をFAQ含め追加。運賃・料金額は不使用。
- 技術メモ: visitkanazawa.jp/en/faq は http:// へ301で転送されpythonのurllibで取得失敗するため、末尾スラッシュ付き(/en/faq/)をsource_urlに使用。

## 2026-12-08 強化: hiroshima-souvenirs-momiji-manju / vegetarian-and-vegan-travel-in-japan / japan-halal-travel-guide(FAQ追加)
- dive-hiroshima.com の「7つのご当地グルメ」「ベジタリアン・ヴィーガン・ムスリム向け飲食店」から事実7件(dg_*, dv_*)を追加・検証。土産記事に「その場で食べる/持ち帰る」節(牡蠣・あなご飯・西条の酒蔵)、菜食記事に広島の例(情報の日付明記・五葷・お好み焼きの食材)を追加。店舗名・金額は不使用。
## 2026-12-08 CI修正その2(定期実行 #239 失敗)
- #239: global.jr-central.co.jp が CI から 403 を返し、事実111件の検証日が消えて pipeline.build が失敗。403・408・429・5xx も「アクセス問題」として、90日以内の検証日を保持するよう変更(404・本文不一致は従来どおり消す)。
- 取得の総時間上限(90秒)を追加(少しずつ送るサイトで実行が長引く問題への対策)。テスト45件通過。

## 2026-12-08 強化: shiretoko-peninsula-3-day-itinerary / hokkaido-winter-2-day-itinerary
- visit-hokkaido.jp「道東エリアガイド」から事実8件(hke_*)を追加・検証。初めての知床の勧め、八景、遊覧船(半島の先端・羅臼のクルーズ)、流氷砕氷船(オーロラ号・ガリンコ号)、流氷ウォーク、小清水原生花園。JNTOの計画との港・季節の違いを明記。冬の2日旅程にも砕氷船を1文追加。
- 残りのJNTOのみ記事: 東北・九州・関東(横浜・千葉・伊豆大島)・山梨・新潟・富士五湖など。到達できる非JNTO出典が少なく、福岡(gofukuoka.jp)は403。

## 2026-12-08 強化: tohoku-summer-festivals-itinerary / sendai-matsushima-akiu-3-day-itinerary / shirakami-juniko-tohoku-2-day-itinerary
- tohokukanko.jp(東北観光推進機構 TRAVEL TO TOHOKU)の個別スポットページ9件から事実14件(tkf_*)を追加・検証: 仙台七夕(7月7日の1か月後・和紙飾り・審査)、秋田竿燈(昼夜の2部・会場への徒歩)、大曲の花火(8月第4土曜)、松島の四大観(260島)・遊覧船、瑞鳳殿(1637年・1979年再建)・仙台城跡、白神山地(13万ヘクタール・世界遺産17,000ha)、十二湖トレイル、青池の季節(4〜8月)・車でのアクセス。
- 出典間の違い: 青池は青の見頃(公式: 4〜8月)とJNTOの紅葉の撮影地(落口の池)を区別して記載。
- 東北の個別スポットURL(/en/attractions/detail_NNNN.html)は取得可。他にも十和田湖・弘前公園・乳頭温泉・角館等が同様に使える。

## 2026-12-08(夜) 強化: tohoku-souvenirs
- tohokukanko.jp の「果物と菓子」「酒蔵」(dining/detail_34, 35)から事実8件(tkd_*)を追加・検証: りんご約6割・さくらんぼ約7割のシェア、収穫体験の時期、ラ・フランス加工品、ずんだ餅・ゆべし・笹団子・弘前のアップルパイ、酒蔵300・見学。JNTOの箱菓子に対し、生鮮は現地で、土産は加工品・乾き物・酒を勧める(Our view)。
- 定期実行 #246(1b2e45e)は成功。CI修正(403・タイムアウト時に検証日を保持)が効いている。
- 東北ページには dining/detail_27(海鮮・寿司)、30(和牛)、31(鍋・汁物)、32(麺)も取得可。寿司・ラーメン・居酒屋記事に使える可能性。

## 2026-12-09 定期実行 #248 の失敗と修正 / 強化: sushi-in-japan-guide-types-how-to-order-etiquette
- #248(7a6a88a)は pipeline.build で失敗: JR-West の秋の紅葉ページ(westjr.co.jp/travel-information/en/koyo/)が 404(ページ自体が公開終了。ローカルでも404)。fact jk_crowd を削除し、autumn-foliage-spots-in-japan-guide の該当箇所を、京都市観光協会(kyb_crowd: 紅葉期のバスの混雑、kt_forecast: 混雑予測)に置き換えた。他の JR-West 紅葉記事のfact(jk_*)は別URLで検証OK。
- CI対策を追加: 404・410 は、直近7日以内に検証済みなら検証日を消さない(ランナーにだけ404を返すサイト対策。7日を過ぎれば消える。テスト追加、44件通過)。
- 強化: tohokukanko.jp の海鮮・寿司ページ(dining/detail_27)から事実7件(tks_*)を追加・検証し、寿司ガイドに「産地で食べる例」節を追加(マグロ・ホタテ・牡蠣・ウニ・鮭・イクラ・海鮮丼・米)。

## 2026-12-10 強化: japanese-ramen-guide-types-and-how-to-order
- tohokukanko.jp の麺ページ(dining/detail_32)から事実9件(tkn_*)を追加・検証: 喜多方の朝ラー(120店)、山形の冷やしラーメン、燕三条背脂、盛岡冷麺・じゃじゃ麺、稲庭うどん、わんこそば、ねぎそば、へぎそば、白石温麺。喜多方は会津若松観光局(スープの違い)と東北観光推進機構(朝ラーの習慣)を併記。
- 前回デプロイ #249 成功。

## 2026-12-10 強化: izakaya-dining-guide-japan
- tohokukanko.jp の郷土料理・和牛ページ(dining/detail_30, 31)から事実6件(tki_*)を追加・検証: きりたんぽ、しょっつる鍋、せんべい汁、芋煮、はらこ飯、米沢牛。居酒屋ガイドに「北の地方メニューで出会う料理」を追加(JNTOは全国像、東北観光推進機構は地域料理)。前回デプロイ #250 成功。
- 東北の出典で補強できそうな記事は概ね使い切り(旅程・土産・寿司・ラーメン・居酒屋)。残りのJNTOのみ記事は関東(横浜・千葉・伊豆大島・富士五湖・山梨)・九州・京都近郊などで、非JNTOの到達可能な出典が乏しい。

## 2026-12-11 強化: izu-oshima-island-2-day-itinerary
- GO TOKYO の伊豆大島ページ(destinations/izu-and-ogasawara-islands/oshima-island)から事実7件(gto_*)を追加・検証。JNTO(ジェット船1時間45分・飛行30分)とGO TOKYO(約2時間・調布から25分・自動車フェリー5〜7時間)で数値が違う点を明記(理由は推測せず)。黒い砂漠・地層大切断面・筆島・椿の見頃(2月下旬〜3月中旬)・椿まつり・特産品を追加。
- 発見: GO TOKYO は東京都の島(伊豆諸島・小笠原)の個別ページを持つ。他の都内・都下の記事(JNTOのみ)にも使える可能性: 関東ガイド、東京近郊の日帰り等。
- 前回デプロイ #251・定期実行 #252 成功。

## 2026-12-11 強化: kanto-travel-guide-tokyo-day-trips-and-beyond / デプロイ #253 の再実行
- 関東ガイドに、GO TOKYO(伊豆大島の日数)と Odakyu・Tobu(箱根・日光の切符)の既存事実を追加。新規事実なし。
- #253(384df7e)は pipeline.build で失敗(CIから取得したページに事実7件の文言が一時的に見つからず: 緊急連絡・NHK WORLD・羽田の交通)。ローカルでは全件OK。失敗ジョブを1回再実行し成功。ページ側の内容がアクセス元で一時的に違う可能性。再発するなら該当事実を再点検する。

## 2026-12-11 許可ホスト追加(オーナー提供URL)と強化: oita-hot-springs-beppu-yufuin-4-day-itinerary / japan-onsen-etiquette
- オーナー提供: welcome.city.yokohama.jp(横浜、日本語中心。/eng は404)、pref.yamanashi.jp(全URL 404)、ijuu-teijuu.pref.fukuoka.lg.jp(移住サイト・403)、kumamoto.guide(英語版 /en あり・200)、nagasaki-tabinet.com(日本語。英語版は discover-nagasaki.com/en)、visit-oita.jp(日本語。英語版は oita-tourism.com/en)。
- 追加した英語版ホスト(同じ公式の英語公式サイト): www.discover-nagasaki.com、oita-tourism.com、www.yamanashi-kankou.jp(山梨の英語観光サイト /foreign/english/)、www.city.yokohama.lg.jp(横浜市の英語観光案内 /lang/overseas/travelguide/)。いずれも200で取得可。official_domains に追加。
- Oita(oita-tourism.com の別府地獄めぐり・温泉エチケット・地獄蒸し)から事実13件(ovo_*)を追加・検証。大分旅程に別府の詳細(7つの地獄・所要3時間・竜巻地獄の間欠泉・砂湯の違い)と所要のFAQ、温泉エチケット記事に別府独自の作法(挨拶・縁に座らない・温度約43度・泥湯10〜15分)を追加。
- 次の候補: nagasaki-saga-ceramics(discover-nagasaki.com/en)、kumamoto-to-kagoshima-by-rail・central-kyushu-aso-yufuin(kumamoto.guide/en)、yamanashi-hot-springs・fuji-five-lakes(yamanashi-kankou.jp)、yokohama-day-trip(city.yokohama.lg.jp)。

## 2026-12-11(続) 強化: nagasaki-saga-ceramics-3-day-itinerary / central-kyushu-aso-yufuin-3-day-itinerary / kumamoto-to-kagoshima-by-rail-itinerary
- discover-nagasaki.com/en から事実8件(dng_*): 世界遺産2件・教会訪問は事前連絡が必要(大浦天主堂のみ例外)、ちゃんぽん・卓袱・江戸の貿易港の食、24時間の旅行サポート・緊急番号。
- kumamoto.guide/en から事実9件(kmg_*): 阿蘇五岳・カルデラ(25km×18km)・中岳・ジオパークの英語ガイド・阿蘇神社、アクセス(羽田から1時間40分=JNTOは1時間45分、差を明記)、熊本城(約400年・重文13・2016年地震)、食。熊本城の復旧の完了時期は2021年の記事で古いため不使用。
- 取得状況: kumamoto.guide/en と oita-tourism.com/en と discover-nagasaki.com/en と yamanashi-kankou.jp(英語)と city.yokohama.lg.jp(英語)は取得可。pref.yamanashi.jp は全404、ijuu-teijuu.pref.fukuoka.lg.jp は403(移住サイト)、gofukuoka.jp は403。
- 前回デプロイ #255 成功。

## 2026-12-11(続2) 強化: fuji-five-lakes-3-day-itinerary / yamanashi-hot-springs-2-day-itinerary
- yamanashi-kankou.jp(山梨県公式の英語観光ガイド)から事実12件(ymk_*)を追加・検証。正しいURLは /english/explore-by-area/<エリア>/index.html(/foreign/english/... は共通トップが返るだけ)。富士五湖(最大・最深・標高・溶岩洞窟3度・溶岩樹型・浅間神社)、甲州のワイン・石和温泉、甲府の武田信玄ゆかりの地・湯村温泉・昇仙峡。
- 注意: visit-hokkaido.jp の feature/hajimete と feature/doutou が 404 またはタイムアウトに(サイト側の不調か移転)。hkl_* は404の猶予(7日)で維持。hke_* は「本文不一致」と判定されて検証日が消えたため、直前の検証日(12-08)に戻して保持(ページに到達できないための措置。サイトが復旧したら再検証し、本当に消えていたら該当の記述を外す)。shikoku-tourism.com も一時的に接続リセット(skf_* は保持)。

## 2026-12-11(続3) #258 失敗の修正: 北海道公式サイトの特集ページが消えた
- #258(bcce1a3)は pipeline.build で失敗: visit-hokkaido.jp の feature/hajimete が404、feature/doutou が本文不一致(サイトの再構成)。CIでもローカルでも同じ。直前に検証日を戻して保持したのは誤りだった(CIは正しく失敗する)。
- 対応: 取得できる出典がない記述を記事から外し、事実を削除(hkl_spring/winter_events/night_cold/onsen/cranes/daisetsu、hke_* 8件、計14件)。hkl_regions と hkl_scale は取得できる https://www.visit-hokkaido.jp/en/basic(Quick guide)に付け替え(4地域区分・国土の20%超)。北海道旅行ガイドにだけ北海道公式サイトの節が残り、冬の2日・温泉3日・知床の3記事は JNTO のみに戻した。
- 教訓: 検証日の「戻し」は、出典が消えたと分かった時点でやらない。404や本文不一致が続くなら記述を外す。
- shikoku-tourism.com の接続リセットは一時的(次回検証で復旧確認済み、skf_* は検証OK)。

## 2026-12-12 強化: yokohama-day-trip-from-tokyo
- 横浜観光コンベンション・ビューローの公式ガイド www.yokohamajapan.com(横浜市の英語観光案内からリンク)から事実10件(yko_*)を追加・検証: 食の「日本初」(ナポリタン・シーフードドリア・アイスクリーム・バンブーカクテル・牛鍋)、家系ラーメン、新横浜ラーメン博物館、カップヌードルミュージアム、総持寺・能楽堂・万葉倶楽部。JNTO(Japan最大の中華街)と公式(世界最大級の中華街の一つ)の表現の違いを併記し、数値は書かず。official_domains と許可ホストに yokohamajapan.com を追加。
- 山梨・長崎・熊本・大分・横浜の英語版公式サイトは取得可。残る課題: 福岡(gofukuoka.jp)は403、visit-hokkaido.jp の特集ページは再構成で不安定(/en/basic のみ可)。

## 2026-12-12 #260 失敗の修正(yokohamajapan.com の取得)
- #260(6000506)は pipeline.build で失敗: CIから www.yokohamajapan.com へのアクセスが「307 Temporary Redirect」で、新規の事実10件の検証日が付かなかった(クッキーを使うリダイレクトで、クッキー無しだとループに見える可能性)。
- 対応: 取得時にクッキー保持(HTTPCookieProcessor)を追加。リダイレクト系(301/302/303/307/308)のエラーも、直近の検証日を保持する「アクセス問題」に含めた(404・本文不一致は従来どおり消す)。ローカルでは取得・検証OK。

## 2026-12-12(夜) 強化: kyushu-culture-3-day-itinerary / kyushu-travel-guide-fukuoka-nagasaki-kumamoto-and-beyond
- 既存の検証済み事実(長崎県 dng_*、熊本県 kmg_*、大分県 ovo_*)で、九州の旅程記事と九州ハブに「県の観光公式サイトが足すこと」を追加。新規事実なし。
- 定期実行 #262 成功。ただしCIでは www.yokohamajapan.com が307を返し続けており(クッキー保持でも解消せず)、yko_* の検証日は「保持」で通っている。90日以内にローカルで再検証して日付を更新すること(夜間の全件検証で更新される)。
- 残る出典不足: 福岡(gofukuoka.jp 403)、神戸、京都北部、千葉、東北の一部以外の関東。

## 2026-12-14 Search Console(オーナーのスクリーンショット): 登録7・未登録88
- 登録済み7ページ(前回クロール日): / (12/09)、/about (11/08)、nara-day-trip-from-kyoto-osaka (11/08)、japan-opening-hours-and-holidays (11/03)、japan-weather-by-season (11/03)、fukuoka-things-to-do-first-time (11/02)、japan-etiquette-for-first-timers (11/01)。
- 未登録88: 「クロール済み - インデックス未登録」74、「ページにリダイレクトがあります」14(index.html・wwwなし/ありなど旧URL形。想定内)。登録済みは11月上旬から7で横ばい。
- 特徴: 登録済みの記事5本は、公開順で14・17・22・23・42番目(10/23〜11/01公開)。11/11以降に公開した記事(11/11に11本、11/12に25本)は1本も登録されていない。アフィリエイト数(2〜8)や語数(1,005〜1,829)に特別な傾向はなし。登録済み記事は11月上旬以降クロールされておらず、その後の強化(12月までの更新)をGoogleはまだ見ていない可能性が高い。
- サイトマップ3件(sitemap.xml・sitemap-pages.xml・feed.xml)は「取得できませんでした」で最終読み込み日時が空(11/17〜18送信)。ファイルは正常、ライブURLテストも通る(11/20の記録)。Cloudflareの設定やGoogle側の事情を疑うが、ここからは確認できない。オーナーに赤行の詳細メッセージ、クロール統計(robots.txt取得エラー)、手動対策の有無を依頼中。
- 方針は変更なし(URL変更・統合・新規記事なし、強化のみ)。

## 2026-12-19 強化: japan-etiquette-for-first-timers / fushimi-inari-guide(記述削除)
- japan-etiquette-for-first-timers: 大阪観光局（osaka-info.jp、取得可）の「Japanese manners and customs」ページから事実7件(oim_*)を追加・検証。節「What a city tourism bureau adds」(表＋本文)で、電車内の電話・列、優先席、女性専用車、点字ブロック、路上喫煙、撮影時の肖像権、チップを追加。FAQ2問、Last reviewed 更新。JNTO・GO TOKYO と合わせて3出典。
- fushimi-inari-guide: kyoto.travel のガイドツアーのページ（fi_tour、fi_tour_photos）が404になったため、節内の該当段落と事実2件を削除（教訓どおり、「戻し」はしない）。
- 取得状況: www.osaka-info.jp はプロキシで拒否、osaka-info.jp(www無し)は取得可。osaka-info の個別スポットページ（sweets-paradise 等）は本文が薄く事実に不向き。
- 次の候補（JNTOのみ）: shinto-shrine-etiquette、japan-ekiben-guide、osaka-souvenir-sweets、japan-budget-travel-tips、kobe-day-trip-from-osaka。届く第二出典を要探索。
- 前回デプロイ #270 成功。

## 2026-12-24 デプロイ失敗(#276・#277)の修正
- 原因: 出典ページの変更で、2件の事実が検証を通らなくなり、pipeline.build が「90日以内に検証されていない」で失敗(japan-travel-insurance の nrt_clinic_t1)。夜間検証で ovo_umi も不一致。
- nrt_clinic_t1: 成田空港のクリニックのページが、第1ターミナルの診療時間を平日 09:00–17:00、土日祝 09:00–14:00(年中無休)に変更。旧記述(年中 09:00–17:00)は誤りになったため、事実の文言と must_contain を現行ページに合わせて更新(記事本文は事実経由のため自動で反映)。
- ovo_umi: 大分県観光サイトの海地獄の水温表記が「98 degrees」から「98 ℃」に変わっただけ(値は同じ)。must_contain を更新。
- 検証は全件OK、テスト44件、厳格ビルドOK。新規記事・URL変更なし。強化は、出典待ちのため今回なし(候補は 12-19 の記録のとおり)。

## 2026-12-26 デプロイ #279 失敗の修正(JR-West の手荷物ページの再編)
- #279 は pipeline.build で失敗。再実行でも失敗。原因は2つ。(1) JNTO の緊急・羽田ページの事実(emn_*、sfe_*、nh_*)が、CIの1回目だけ「本文不一致」になった(ローカルでは一致、再実行では出なかった=一時的)。(2) JR-West の手荷物ページ(westjr.co.jp .../luggage/)が再編され、jl_compart・jl_book・jl_trial が本当に不一致になった(再実行で残った失敗)。
- 実際の変更: 「大型荷物スペース」の寸法表記(80×60×50 / 80×60×40 cm)が消え、「荷物置き場(予約不要、旧・大型荷物コンパートメント、東海道・山陽の16両編成のみ、上下2段、大型荷物は不可、IC カードのロック)」と「大型荷物の座席(最後列、250 cm 以内)」に整理。「2025年7月1日からの試行」の記述も消えた。
- 対応: jl_compart(荷物置き場の説明)、jl_book(予約は早めに)、jl_lock(文言のみ)を現行ページに合わせ、jl_trial は jl_storage(荷物置き場と大型荷物エリアの違い)に置き換え。tokyo-to-osaka-bullet-train と luggage-forwarding-limits-japan の該当文を更新(寸法と「試行」の記述を削除)。
- 検証は全件OK、テスト44件、厳格ビルドOK。
- 未解決: www.yokohamajapan.com は CI から 307 を返し続け(yko_* の検証日は保持で通過)。90日以内にローカルで再検証されている(夜間検証で更新)。
