# Trader DNA

Upload a broker tradebook and find your **trading character**. Trader DNA reads your trades, scores them against 14 trader archetypes, and returns your character with the psychology behind it, your strengths and weaknesses, and what to fix.

**Everything runs in your browser. Your trades are never uploaded or sent anywhere.**

Live demo: https://claude.ai/artifact/29s4V5S2j8ySTfFoRgZZrn

## What it does

- Reads a CSV or Excel tradebook from most Indian brokers (Zerodha, Angel One, Fyers, Groww, Upstox and others). If a layout is not recognised, a manual column mapper lets you match the columns yourself.
- Matches you to one of **14 characters**, such as Momentum Chaser, Stage 2 Trend Rider, Pyramid Builder (average-up buyer) and Dip Averager (average-down buyer). You get a match score, a runner-up and a confidence level.
- Shows trade psychology, strengths and weaknesses, and a list of specific fixes.
- Shows where the money went (top 5 stocks, with load more), when you trade, payoff vs win rate, a trade log and your score on all 14 characters.
- Has a demo with made-up trades, so you can try it without a file.
- Comes with a dark and a light theme (it follows your system setting, and there is a toggle in the header).

All 14 characters are described in [docs/characters.md](docs/characters.md).

## How it decides

It is rule-based. No AI runs when you use it.

1. Fills are grouped into orders, then each stock is tracked on an average-cost basis to find when positions open and close.
2. From that it computes win rate, average win and loss, payoff ratio, hold time of winners vs losers, how often you add above or below your average cost, how concentrated your money is, orders per day, how many trades are in low-priced or thin stocks, and how often you re-enter right after a loss.
3. Each character gets a score from 0 to 100 from a weighted mix of those numbers. The highest score is your character and the second is your runner-up.
4. All the text (psychology, strengths, fixes) is pre-written.

The thresholds are judgment calls checked on synthetic trader profiles. They are not calibrated on a large sample of real traders, so treat the result as a mirror, not a verdict.

## Limits

- Equity trades only. F&O, currency and commodity rows are skipped.
- Works best with 6 months or more of data.
- Characters are inferred from fills only (no price charts), so "Stage 2" means you behave like a Stage 2 trader.
- Profit and loss is matched only for sells that have a matching buy inside the file.
- Only the Zerodha layout has been tested against a real file. Other layouts were built from published field names, so use the column mapper if one fails. Please open an issue with the header row (no trades) if a file does not load.

## Run it

It is a static page with no build step, in `public/tools/trader-dna/`: `index.html` (layout and styles), `sample.js` (the made-up demo trades) and `app.js` (the importer and the scoring rules). Keep the three files together.

```
open public/tools/trader-dna/index.html
```

You can also host it on any static host. For GitHub Pages: Settings, Pages, deploy from branch `main` and folder `/ (root)`.

## Privacy

The page makes no network requests with your data. The only external resource is the SheetJS Excel reader, loaded from cdnjs, and it never receives your file. To work fully offline, download `xlsx.full.min.js` (SheetJS 0.18.5), put it next to `public/tools/trader-dna/index.html` and change the script tag in the `<head>` to point to it.

## Disclaimer

This is a behavioural tool for learning about your own habits. It is not investment advice.

## Hosting

The site is a Cloudflare Worker with static assets, built from this repo on every push to `main`. It is served at `debojitbanik.com/tools/trader-dna/`. The deploy command is `npx wrangler deploy --assets=./public --name trader-dna`.
