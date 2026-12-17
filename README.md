# SubnetPulse — Bittensor Subnet Health Monitor

Live health monitoring for every Bittensor subnet: emission share and trend, alpha
price, active miners, miner burn, holder concentration, deregistration risk and
validator liveness — combined into a transparent health score with anomaly flags.

**Live demo:** https://xadro23.github.io/subnetpulse/

Built for the **2026 Bittensor Global Hackathon, Track 2 — Developer Tools &
Infrastructure** (monitoring and analytics: "real-time visibility into subnet
health, emissions, rankings, and consensus anomalies").

## Why

Subnet operators, validators and delegators currently have to stitch together
explorer pages to answer a simple question: *is this subnet healthy right now,
and what changed?* SubnetPulse answers it on one screen for all ~140 subnets,
and drills into any subnet for its 90-day emission history and validator table
(including stale validators that have not updated weights for >1000 blocks).

## Features

- **All subnets, one grid** — emission share, alpha price (τ), 24h/1d changes,
  active miners, miner burn, market cap, holders.
- **Health score (0–100)** computed in the browser from public fields, with the
  exact anomaly flags that produced it (no black box).
- **Anomaly flags** — emission disabled or collapsing, miner burn >50%/>80%,
  zero/few active miners, price crashes, deregistration/prune risk, holder
  concentration, thin holder base.
- **Search, sort, filter** — by name/netuid; sort by emission, health (best or
  weakest), price change, burn, miners, market cap; filter to alerts/healthy.
- **Subnet detail** — 90-day emission-share chart plus validator table with
  stake weight, APY, take, vTrust and blocks-since-last-weight-update, with
  stale validators highlighted.
- **Live refresh** every 60 seconds; graceful fallback to clearly-labeled
  sample data if the API is unreachable.

## Data source (free, no key)

[Taoswap public Bittensor API](https://api.taoswap.org/llms.txt) — plain HTTPS
GET, JSON, no API key or account, CORS-open (`access-control-allow-origin: *`),
so the page calls it directly from the browser:

- `GET /v2/subnets/` — every subnet: price, market cap, emission, burn,
  active miners, holders, concentration, deregistration context.
- `GET /v2/subnets/{netuid}/history/` — daily emission/price/holder history.
- `GET /v2/subnets/{netuid}/validators/` — validator yield, stake, vTrust,
  last weight update.
- `GET /price-history/?limit=1` — TAO/USD.

## Run it

No build step, no dependencies. Open `index.html` in a browser, or serve the
folder with any static host (GitHub Pages in production):

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Architecture

Single static page (HTML/CSS/vanilla JS, ~17 KB). The browser fetches the
public API, computes health scores and flags client-side, renders cards, and
draws the detail chart on a canvas. Nothing to deploy, nothing to pay for,
nothing to leak: no keys, no backend, no tracking.

## Health-score methodology

Starts at 100; deductions: emission disabled −45; emission share <0.05% −25;
emission drop >20%/1d −15 (>5% −7); miner burn >80% −20 (>50% −10); zero
active miners −25 (<5 −12); price crash >25%/24h −10 (>10% −5); high
deregistration risk −20 (prune rank ≤10 −12); top-10 holders >85% −8;
holders <50 −6. Every deduction is shown as a flag on the card.

## Roadmap

- Alert subscriptions (Telegram/webhook) on flag changes.
- Validator-set diffing between epochs (consensus anomaly detection).
- Compare view for two subnets; CSV export for operators.

## License

MIT. Data belongs to its respective providers; SubnetPulse is a read-only
monitoring tool and gives no financial advice.
