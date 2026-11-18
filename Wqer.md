# Meme Mimic audit: all changes (2026-11-18)

Nothing here is committed, pushed or deployed. No AdSense settings were changed.
`*.md` files are excluded from the published site by `_config.yml`, so this file is not published.

## Modified files

### `js/game.js`
- `continueAfterReveal()`: sets `this.lastTake = null`. The take is now discarded when you leave the score screen.
- `cancelTurn()`: sets `this.lastTake = null`.
- Why: the privacy page says recordings are kept in memory only so they can be replayed. Before, a take stayed in memory until the next turn started, including after the final turn.

### `js/ui.js`
- Handoff screen (solo): "Copy the sound and chase your best score." is now "Copy the sound and see how high you can score." No best score is tracked anywhere.
- Handoff screen (first turn): "Everyone else, get ready to judge." is now "...get ready to cheer." The game scores, not the players.
- How to play sheet: "Score & pass" now says the game scores out of 100, everyone copies the same sound each round, and the highest total after the last round wins.
- How to play sheet: the footnote now covers the Demo take (marked as a demo) and the never-uploaded statement.
- How to play sheet: new "Full guide, scoring and microphone help" link to `#about`. It closes the sheet and scrolls to the guide.
- Settings, Microphone note: "listens only while you record a take" is now "only opens the microphone when you press record". The mic opens before the 3-2-1 count-in, so the old wording was imprecise.
- Settings, More: added "Help & contact" (`support/`) and "Terms & sound credits" (`terms/`) next to "Privacy policy".

### `index.html`
- CSS cache-bust: `app.css?v=2` is now `?v=3`.
- JSON-LD: `gamePlatform` is now `["Web browser"]` (it listed iPhone and iPad, but the app isn't published). `operatingSystem` is now "Any (runs in a web browser)". The FAQ answer "beat your best score" now says "see how high you can score".
- How to play step 5: the game scores the echo, then pass the phone.
- New section **How turns and rounds work**:
  - one device passed around, and the "I'm … Let's go!" button
  - same sound for everyone in a round, a new sound each round, and a rotating starting player
  - rounds add up, the highest total wins, ties share the win, and Rematch
  - quitting early does not keep scores
- Sounds: added a note that some clips have strong language, that packs can be switched off, that clips are third-party meme excerpts, and a link to `terms/`.
- Scoring section renamed to "How scoring works, and what the number means". Added the verdict bands (90+, 78–89, 62–77, 45–61, under 45), a note that it is not a singing test, that the character cheers at 62+, what DEMO SCORE means, and that the match total is the sum of the round scores.
- New section **If the microphone doesn't work** (`#mic-help`): allow when asked, unblock on desktop, Android and iPhone Safari, retry and reload, other apps using the mic, "Didn't catch that", and the Demo take.
- FAQ: solo wording fixed. The recordings answer now reads "kept in memory only so you can replay it on the score screen". "Why can't the game hear me?" now links to `#mic-help`.
- Footer: Play · Support & contact · Privacy · Terms.

### `privacy/index.html`
- Rewritten to match what was verified in code and in the browser (last updated November 18, 2026).
- Removed the whole "Meme Mimic for iPhone and iPad" section: Google Mobile Ads, tracking permission, consent choices. The app is not on the App Store.
- Microphone: it opens when you press record (the browser indicator is on during the count-in), audio is captured only after the count-in, and it is released when the take stops.
- Recordings: held in memory for replay, discarded when you move on, never uploaded, never shared with the ad service. The code makes no request that carries audio.
- Saved data: lists exactly what is in localStorage (names up to 14 characters, character, colour, rounds, packs, sound and vibration). Scores are not saved. Meme Mimic sets no cookies.
- Advertising: AdSense contacts Google on page load. Covers ad cookies, invalid-traffic detection and personalization, with links to Google's Ad Settings and partner-sites page. The "consent where the law requires it" claim is replaced by a statement that the site has no consent banner of its own and any consent message comes from Google's tools. States that names, scores and recordings are not passed to Google.
- Other services: Google Fonts, GitHub Pages server logs, and the Share button. No accounts, analytics or other third-party scripts.
- Children: reworded so it doesn't claim that nobody collects data. Ads are served by Google.
- Contact now points to `support/#contact`. Footer updated. Meta description updated. CSS bumped to `?v=3`.

### `support/index.html`
- Title is now "Support and Contact"; the meta description is updated.
- Removed the "iPhone and iPad app / contact us through the App Store page" section.
- Mic help: allow, retry, reload, other apps, quiet takes (you keep your listens), and the Demo take.
- Sounds: added "Couldn't load this sound".
- Crew: notes that scores are never saved.
- Scoring links to the guide.
- New **Contact** section (`#contact`). It links to GitHub Issues (`https://github.com/Alyoub/mememimic/issues`) as a stopgap until a public email is chosen.
- Footer updated. CSS bumped to `?v=3`.

### `robots.txt`
- Fixed the stale comment (Jekyll already excludes the internal files).
- Added `Allow: /sites/meme-mimic/dist/` before `Disallow: /sites/`, so crawlers can fetch the old-URL redirect page and see it redirect.

### `sitemap.xml`
- Added `/terms/`, refreshed `lastmod` to 2026-11-18, and ordered the URLs.

### `sites/meme-mimic/dist/index.html`
- Removed `noindex`, which conflicted with the canonical and was hidden from crawlers anyway.
- Added a JS `location.replace` fallback alongside `<meta http-equiv="refresh">`, and absolute URLs.

### `sw.js`
- `VERSION` is now `meme-mimic-v4`.
- The core cache list now uses `css/app.css?v=3`.
- Why: returning visitors get the new files.

### `css/app.css`
- `.more-help`: link style used in the How to play sheet.
- `.info .bands` and `.info .note`: styles for the score-band list and the callout note.

## New files

### `terms/index.html`
- Terms: free, personal use, provided as-is, and strong-language notice.
- Points to the privacy policy for data handling.
- Sound clips: third-party excerpts owned by their creators, and a removal-request route via `support/#contact`.
- Credits: Quaternius (CC0), three.js (MIT), Preact (MIT), htm (Apache 2.0), Nunito (SIL OFL).
- Has the AdSense tag, canonical and footer like the other pages.

### `Wqer.md`
- This file.

## Not changed on purpose
- `ads.txt` and the AdSense publisher ID (`pub-5520293609467248`).
- The meme sound clips and the pack names (per your instruction to use real content).
- `_config.yml`, `CNAME`, and everything in the iOS project.
- AdSense account settings.

## Test results (local, Jekyll 3.9.5 build)
- 64/64 browser checks passed at desktop (1440×900) and iPhone 14 size (390×844):
  - full round and replay
  - turn changes, recap, podium and rematch
  - reload and quit
  - mic denied, retry after allowing, and the Demo take
  - no horizontal overflow
  - no console errors
  - no broken links or assets
- All four pages return 200, the sitemap URLs return 200, and the old-path stub redirects to `https://mememimic.com/`.
- Mic input was simulated (Chrome fake device fed from a WAV file). A real iPhone Safari test is still needed.
- `git diff --check` is clean.

## Open items for you
1. Public contact email (currently GitHub Issues).
2. Licensing or replacement of the third-party meme clips (AdSense copyright risk).
3. AdSense: consent and messaging setup, Auto ads formats, and the child-directed setting.
4. Real iPhone Safari test (mic prompt, the `aA` → Website Settings path, audio output).
5. Confirm the Pages source in repo settings (branch `main`, root) and that Enforce HTTPS is on.
6. Optionally request removal of the old `/sites/meme-mimic/dist/` URL in Search Console.
