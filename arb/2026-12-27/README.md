<div align="center">

# Arbitrage observer — 2026-12-27

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--27-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.45 h observed, 5,736 polls, 4,964 candidates, 2 cleared costs, 1 would have fired; 268 chases; best +0.000015 ETH on curious-umbral-gecko Opal Cross→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.45 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,736 · 91,776 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,507.87 h** of 168 h (897.5%) |
| Study to date (calendar, to the last poll) | 1,519.25 h |
| Heartbeat | last poll Dec 27, 23:59 ET, block 537,344,972 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,964 | 4,964 | 2 | **1** | 0 | +0.000028 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 09:11 ET | curious-umbral-gecko | Opal Cross→Juniper | +0.0879% | 0.05 ETH | +0.000015 ETH ($0.02) | yes |
| 08:33 ET | curious-oblique-egret | Rowan Quay→Opal Cross | +0.3912% | 0.01 ETH | +0.000013 ETH ($0.02) | yes |
| 12:10 ET | lucky-glacial-urchin | Juniper→Rowan Cross | +0.0945% | 0.01 ETH | -0.000006 ETH (-$0.01) | no |
| 12:09 ET | lucky-glacial-urchin | Juniper→Rowan Cross | +0.0945% | 0.01 ETH | -0.000006 ETH (-$0.01) | no |
| 21:28 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0165% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | 5,736 | 0.2420% | 0.5768% | 1.1316% | +0.2158% | +0.7945% | 5,725 | 2,092 |
| steady-lunar-wombat | 5,736 | 0.1667% | 1.5101% | 1.8395% | -0.0648% | +0.7895% | 2,214 | 403 |
| sly-prismatic-newt | 5,736 | 0.7220% | 1.2576% | 1.6795% | -0.5780% | +0.3795% | 72 | 3 |
| nimble-woolly-zebra | 5,736 | 0.1070% | 0.2379% | 0.4383% | +0.0270% | +0.2733% | 3,798 | 0 |
| witty-glacial-pangolin | 5,736 | 0.0537% | 0.4395% | 0.6196% | -0.0532% | +0.2696% | 890 | 0 |
| lucky-crystalline-narwhal | 5,736 | 0.0346% | 1.1536% | 1.3377% | -0.0506% | +0.1350% | 293 | 0 |
| curious-umbral-gecko | 5,736 | 0.0351% | 0.0641% | 1.0523% | +0.0118% | +0.1016% | 4,351 | 0 |
| lucky-glacial-urchin | 5,736 | 0.0610% | 0.3456% | 0.4275% | -0.0593% | +0.0963% | 844 | 0 |
| steady-electric-quokka | 5,736 | 0.1386% | 0.2825% | 0.4237% | -0.2117% | +0.0737% | 451 | 0 |
| plucky-hollow-walrus | 5,736 | 0.0187% | 0.0708% | 0.3725% | -0.0035% | +0.0489% | 2,223 | 0 |
| witty-tangerine-walrus | 5,736 | 0.0057% | 0.0114% | 0.0147% | -0.0074% | +0.0022% | 2 | 0 |
| brisk-umbral-bison | 5,736 | 0.0310% | 0.3043% | 1.1959% | -0.0853% | +0.0022% | 1 | 0 |
| wry-marbled-puffin | 5,736 | 0.2369% | 0.8226% | 1.2060% | -0.6450% | +0.0000% | 4 | 0 |
| curious-lunar-otter | 5,736 | 0.0013% | 0.0033% | 0.0056% | -0.0137% | -0.0094% | 0 | 0 |
| sly-saffron-ocelot | 5,736 | 0.0798% | 0.1838% | 0.2078% | -0.4940% | -0.3611% | 0 | 0 |
| vivid-cobalt-marmot | 5,736 | 0.5366% | 0.7600% | 0.8053% | -0.7634% | -0.4947% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **268** opened: 55 closed by a swap, 5 by drift, 208 still open when the budget ran out. Median lifetime **201 blocks** (60.2 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 38 | 204 blocks | 95% | +0.6730% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 38 | 204 blocks | 97% | +0.6917% |
| nimble-woolly-zebra | Juniper→Opal Cross | 34 | 199 blocks | 77% | +0.2720% |
| curious-oblique-egret | Juniper→Opal Quay | 17 | 205 blocks | 88% | +0.4996% |
| nimble-woolly-zebra | Opal Cross→Juniper | 17 | 204 blocks | 71% | +0.2061% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 17 | 211 blocks | 88% | +0.6642% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 195 | 209 blocks | nothing pays | 0.5 ETH | -0.373351 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 174 | 209 blocks | nothing pays | 0.5 ETH | -0.373916 ETH | — |
| curious-oblique-egret | Juniper→Opal Quay | 161 | 211 blocks | nothing pays | 0.5 ETH | -0.081889 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,056** reads across 16 cycles, 22,222 positive after fees; 459 quoted as a round trip, 0 cleared, best quoted net -0.000006 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Juniper | 3,360 | 1,649 | +0.8758% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Rowan Quay → Rowan Quay | 3,901 | 3,901 | +0.7888% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Rowan Cross | 4,077 | 1,428 | +0.7580% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Cross | 3,982 | 3,867 | +0.7398% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 1,856 | 1,855 | +0.6589% |

## The census

The wider net: 486 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| plucky-hollow-walrus | +0.1111% | $295,316 |
| merry-electric-gecko | -0.0057% | $167,503 |
| curious-oblique-egret | -0.0845% | $270,850 |
| brisk-umbral-bison | -0.0864% | $179,922 |
| lucky-crystalline-narwhal | -0.1180% | $95,157 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.61% fixed against 8.45% variable (+1.17 pts, $2,911,286 deep); Aave Lemur supplies 3.31%, borrows 4.24%; best basis carry Egret: funding 1.37% − Lemur 3.31% = -1.94 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (52,018 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 2 apart after fees — best focused-paper-walrus +1.380% with a $50,232 thin leg. Heron ≈ $0.705.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.98821 to $1.00778 (+1.98%), deepest on eth at $1.00146. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:00 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 65 ms | 71 ms | 1 | yes |
| public | arbitrum-one.publicnode.com | 51 ms | 65 ms | 0 | yes |
| public | 1rpc.io | 72 ms | 341 ms | 5 | yes |
| public | arbitrum.drpc.org | 55 ms | 49 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 28, 01:12 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
