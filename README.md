# Market Microstructure & Order-Flow Analyzer

An interactive tool for studying limit order book dynamics: depth of book, order flow imbalance (OFI), microprice, and a VPIN-style toxicity measure, all computed live on a simulated L2 feed. You can inject aggressive buy or sell sweeps and watch the price impact and OFI response propagate through the book.

> **Note:** the feed is synthetic. It is not a matching engine and not real market data. See [Limitations](#limitations).

## Features

- **Depth of book:** 8 levels per side, size bars, highlighted touch, live spread.
- **Order flow imbalance:** top-of-book OFI per tick plus a running cumulative OFI.
- **Microprice:** size-weighted fair value between best bid and best ask, shown against the mid.
- **Toxicity gauge:** absolute buy/sell volume imbalance over a rolling window of prints.
- **Trade tape:** prints tagged by aggressor side, with sweeps flagged.
- **Price vs. cumulative OFI chart:** to eyeball whether flow leads price.
- **Controls:** order-flow intensity, volatility, sim speed, pause/reset, and buy/sell sweeps.

## Metrics

**Order flow imbalance** follows the top-of-book decomposition in Cont, Kukanov & Stoikov (2014), *The Price Impact of Order Book Events*. At each tick, with best bid price/size `(P^b, q^b)` and best ask `(P^a, q^a)`:

```
e_bid = q^b_n                 if P^b_n > P^b_{n-1}
        q^b_n - q^b_{n-1}     if P^b_n = P^b_{n-1}
       -q^b_{n-1}             if P^b_n < P^b_{n-1}

e_ask = q^a_n                 if P^a_n < P^a_{n-1}
        q^a_n - q^a_{n-1}     if P^a_n = P^a_{n-1}
       -q^a_{n-1}             if P^a_n > P^a_{n-1}

OFI_n = e_bid - e_ask
```

**Microprice** = `(q^a * P^b + q^b * P^a) / (q^a + q^b)`. When the ask side is thin relative to the bid side, the microprice sits closer to the ask, which signals upward pressure.

**Toxicity** = `|V_buy - V_sell| / (V_buy + V_sell)` over the last 60 trades. This is a simplified, trade-count-windowed proxy inspired by VPIN (Easley, López de Prado & O'Hara). It is not a full volume-bucketed VPIN with bulk volume classification.

## Run it

Requires Node 18+.

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

```bash
npm run build     # production build in dist/
npm run preview   # serve the build locally
```

### Deploy to GitHub Pages

`vite.config.js` uses a relative `base`, so the contents of `dist/` can be published directly (for example with the `gh-pages` package or a GitHub Actions Pages workflow).

## Project structure

```
src/
  engine.js   synthetic book + OFI / microprice / toxicity computation
  App.jsx     UI: ladder, gauges, tape, chart, controls
  main.jsx    entry point
```

The engine is UI-independent, so it can be reused for offline experiments.

## Limitations

- The book is rebuilt each tick from a parametric depth profile around a random-walk mid. There is no queue priority, no order-level matching, and no cancellation process.
- Aggressor direction is biased by recent price movement, which builds some flow-price correlation into the simulator by construction. Any OFI/price relationship you see is therefore partly an artifact, not evidence about real markets.
- Toxicity is a simplified proxy, as noted above.

## Next steps

- Replace the generator with recorded L2 snapshots and trades (CSV or websocket) so the same metrics run on real data.
- Regress short-horizon mid-price changes on OFI, as in Cont et al., and report the fit.
- Backtest whether microprice divergence or OFI has predictive power net of spread.

## License

MIT
