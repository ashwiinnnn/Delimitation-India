# The Map Is Being Redrawn
Static site: HTML, CSS, vanilla JS. No build step, no API keys.
## Run / deploy
Open `index.html`, or push the folder to GitHub and enable Pages (Settings > Pages > main, root).
## Update without code
1. Make a Google Sheet with tabs LIVE_UPDATES, FLOOR, VOICES, PARTIES, RIBBON (headers in `sheets-templates/`).
2. File > Share > Publish to web > pick the tab > CSV. Paste each URL into `config.js`.
3. RIBBON status values: Done, Failed, Planned, Open, Not scheduled. Mark Done only when a source confirms it. Today's steps show "in play" automatically by IST date.
4. PARTIES stance values: For, Against, Out, Not confirmed.
## Data notes
- `data/states.js`: seats = current 543 allocation; population = approximate Census 2011 (verify). The +50% and population-based views are illustrations, not official allocations.
- `data/content.js`: numbered sources (the yellow numbers on the page), built-in party strengths (sansad.in 14 Nov record via a secondary listing), tracker stages, feed.
- Source labels: OFFICIAL DOCUMENT, REPORTED, EDITORIAL ANALYSIS.

## Live tab
The Live tab shows a floor board (FLOOR sheet), a countdown to the reported vote time, and a timestamped floor log, and "Who said what" cards (VOICES sheet: datetime, name, role, side For/Against/Mixed, gist, where, source, link; paraphrase, keep quotes short) (LIVE_UPDATES, datetime as `YYYY-MM-DD HH:MM` in IST; category: Floor / Politics / Numbers / Schedule). With sheet URLs set it refreshes every 30 seconds.
Sansad TV embed: official streams may refuse framing. If you have a verified embeddable URL, set `EMBED_URL` in `config.js`; otherwise the tab links to sansadtv.nic.in.
