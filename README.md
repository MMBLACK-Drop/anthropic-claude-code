# BetEdge

A single-file mobile web app that compares bookmaker odds for upcoming games and flags prices that beat the market's fair odds. It leads with Australian competitions (AFL, NRL, BBL, NBL, A-League, AFLW/NRLW, Origin) and Australian bookies, and works for UK/US/EU books too.

## Getting started

1. Get a free API key from [The Odds API](https://the-odds-api.com). The free plan has 500 credits a month. One refresh of one sport and one market in one region costs 1 credit. The list of in-season sports is free.
2. Open `index.html` on your phone (see below), tap through the 18+ notice, paste the key, and pick a competition.
3. No key yet? Tap **Try it with demo data first** to see how it works with made-up prices.

The key is kept only in the phone's browser storage. Odds are cached for 5 minutes per sport/market so switching tabs doesn't burn credits.

## Viewing it on a phone

- **Quickest:** open this link on your phone (renders the file straight from GitHub):
  `https://htmlpreview.github.io/?https://github.com/MMBLACK-Drop/anthropic-claude-code/blob/claude/sports-betting-odds-app-7L3rw/index.html`
- **Proper URL:** in the repo, go to Settings > Pages, choose "Deploy from a branch", pick `claude/sports-betting-odds-app-7L3rw` and `/ (root)`. After a minute it's live at `https://mmblack-drop.github.io/anthropic-claude-code/`.
- Then add it to your home screen (Safari: Share > Add to Home Screen; Chrome: menu > Add to Home screen) and it opens full-screen like an app.

## How "value" is worked out

For each game the app removes each bookie's margin to get no-margin probabilities. The fair line is Betfair Exchange when it's quoting, otherwise the median across bookies (at least 3 needed). A price is flagged when `fair chance × best bookie price − 1` is at least your minimum edge (default 2%, changeable in Settings). Gaps of 8%+ are flagged red as "check this price", because they're usually stale prices, late team news or data errors.

This is a price-comparison tool, not a prediction model. See the in-app Info tab for the caveats.

## Responsible gambling

18+ only. Free, confidential 24/7 support: Gambling Help 1800 858 858 or gamblinghelponline.org.au. Self-exclude from every licensed Australian online bookie at once with [BetStop](https://www.betstop.gov.au).
