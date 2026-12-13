<div align="center">

# Arbitrage observer — 2026-12-11

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--11-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.53 h observed, 5,725 polls, 6,080 candidates, 0 cleared costs, 0 would have fired; 286 chases; best -0.000005 ETH on plucky-hollow-walrus Juniper→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.53 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,725 · 97,324 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,129.78 h** of 168 h (672.5%) |
| Study to date (calendar, to the last poll) | 1,135.25 h |
| Heartbeat | last poll Dec 11, 23:59 ET, block 532,573,946 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,080 | 6,064 | 0 | **0** | 80 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 18:38 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0083% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 12:03 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0287% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 10:27 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0410% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 11:45 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0405% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 08:30 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0389% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,725 | 0.3106% | 1.9108% | 2.4000% | -0.0345% | +1.3500% | 2,807 | 1,424 |
| curious-oblique-egret | 5,725 | 0.2002% | 0.5472% | 1.2543% | +0.1672% | +0.8625% | 5,643 | 1,245 |
| witty-glacial-pangolin | 5,725 | 0.2899% | 0.6706% | 1.1599% | -0.0244% | +0.8099% | 2,331 | 336 |
| sly-prismatic-newt | 5,725 | 0.2089% | 1.3457% | 1.7558% | -0.1579% | +0.7058% | 1,284 | 283 |
| wry-marbled-puffin | 5,725 | 0.7178% | 1.2586% | 1.4042% | -0.4513% | +0.2806% | 409 | 0 |
| nimble-woolly-zebra | 5,725 | 0.1171% | 0.2529% | 0.4713% | +0.0362% | +0.2765% | 4,171 | 0 |
| curious-umbral-gecko | 5,725 | 0.0623% | 0.1328% | 0.2735% | +0.0416% | +0.2535% | 5,144 | 0 |
| lucky-crystalline-narwhal | 5,725 | 0.0269% | 1.1848% | 1.3382% | -0.0561% | +0.1956% | 64 | 0 |
| steady-electric-quokka | 5,725 | 0.1173% | 0.4228% | 0.5054% | -0.1961% | +0.1554% | 672 | 0 |
| lucky-glacial-urchin | 5,725 | 0.0617% | 0.3089% | 0.4267% | -0.0589% | +0.1053% | 715 | 0 |
| plucky-hollow-walrus | 5,725 | 0.0212% | 0.0756% | 1.0638% | -0.0029% | +0.0531% | 2,332 | 0 |
| curious-lunar-otter | 5,725 | 0.0044% | 0.0147% | 0.0165% | -0.0106% | +0.0015% | 72 | 0 |
| bold-nebulous-dingo | 5,724 | 0.0650% | 0.2314% | 0.5328% | +0.0000% | +0.0000% | 5,724 | 0 |
| witty-tangerine-walrus | 5,725 | 0.0020% | 0.0108% | 0.0127% | -0.0075% | -0.0019% | 0 | 0 |
| brisk-umbral-bison | 5,725 | 0.0290% | 0.3389% | 0.4400% | -0.0835% | -0.0024% | 0 | 0 |
| sly-saffron-ocelot | 5,725 | 0.1417% | 0.2509% | 0.3027% | -0.4209% | -0.2509% | 0 | 0 |
| vivid-cobalt-marmot | 5,725 | 0.6332% | 0.8100% | 1.0275% | -0.6668% | -0.2725% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **286** opened: 71 closed by a swap, 19 by drift, 196 still open when the budget ran out. Median lifetime **217 blocks** (60.2 s), p90 60.6 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Rowan Quay→Opal Quay | 31 | 220 blocks | 97% | +0.6276% |
| curious-umbral-gecko | Juniper→Rowan Quay | 25 | 149 blocks | 32% | +0.1225% |
| curious-umbral-gecko | Rowan Quay→Juniper | 21 | 210 blocks | 62% | +0.1440% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 21 | 153 blocks | 43% | +0.1492% |
| curious-oblique-egret | Juniper→Opal Quay | 21 | 227 blocks | 95% | +0.7076% |
| curious-oblique-egret | Opal Quay→Juniper | 20 | 225 blocks | 95% | +0.7375% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 168 | 225 blocks | nothing pays | 0.5 ETH | -0.361697 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 163 | 224 blocks | nothing pays | 0.5 ETH | -0.360860 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 146 | 226 blocks | nothing pays | 0.5 ETH | -0.128105 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,705** reads across 18 cycles, 33,461 positive after fees; 537 quoted as a round trip, 0 cleared, best quoted net -0.000018 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Juniper → Opal Row | 2,870 | 2,662 | +0.8527% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 3,003 | 3,000 | +0.8486% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Juniper | 2,875 | 2,752 | +0.8160% |
| Lemur→Lemur→Zebra→Lemur | Opal Cross → Juniper → Opal Row | 3,178 | 1,394 | +0.8045% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,023 | 2,819 | +0.7937% |

## The census

The wider net: 487 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| quiet-oblique-ocelot | +0.4795% | $446,410 |
| focused-winsome-zebra | +0.2375% | $397,361 |
| steady-lunar-wombat | +0.0148% | $76,040 |
| merry-electric-gecko | -0.0127% | $128,432 |
| curious-umbral-gecko | -0.0947% | $114,805 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 28 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.57% fixed against 7.15% variable (+4.42 pts, $2,892,107 deep); Aave Lemur supplies 3.24%, borrows 4.20%; best basis carry BTC: funding 1.37% − Lemur 3.24% = -1.87 pts.
- **TON.** 49 Heron pools above $50,000 on two DEXes (51,524 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.630% with a $44,401 thin leg. Heron ≈ $0.762.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07727 to $1.08908 (+1.10%), deepest on eth at $1.07727. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:08 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 80 ms | 67 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 69 ms | 69 ms | 0 | yes |
| public | 1rpc.io | 93 ms | 346 ms | 10 | yes |
| public | arbitrum.drpc.org | 57 ms | 58 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 12, 01:14 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
