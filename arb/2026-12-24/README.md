<div align="center">

# Arbitrage observer — 2026-12-24

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--24-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.46 h observed, 5,737 polls, 5,286 candidates, 0 cleared costs, 0 would have fired; 280 chases; best -0.000002 ETH on lucky-glacial-urchin Rowan Cross→Opal Cross at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.46 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,737 · 91,792 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,434.43 h** of 168 h (853.8%) |
| Study to date (calendar, to the last poll) | 1,447.25 h |
| Heartbeat | last poll Dec 24, 23:59 ET, block 536,489,964 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,286 | 5,286 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 13:17 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.1777% | 0.01 ETH | -0.000002 ETH ($0.00) | no |
| 17:10 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0227% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 00:35 ET | lucky-glacial-urchin | Opal Cross→Rowan Cross | +0.0791% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 00:34 ET | lucky-glacial-urchin | Opal Cross→Rowan Cross | +0.0791% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 00:33 ET | lucky-glacial-urchin | Opal Cross→Rowan Cross | +0.0791% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,737 | 0.1672% | 1.3245% | 2.1739% | -0.0467% | +1.1239% | 2,004 | 268 |
| curious-oblique-egret | 5,737 | 0.2625% | 0.6510% | 1.2862% | +0.2362% | +0.9425% | 5,680 | 1,954 |
| witty-glacial-pangolin | 5,737 | 0.0619% | 0.4856% | 0.9061% | -0.0430% | +0.5561% | 1,242 | 7 |
| nimble-woolly-zebra | 5,737 | 0.1113% | 0.2588% | 0.4166% | +0.0260% | +0.3416% | 3,696 | 2 |
| sly-prismatic-newt | 5,737 | 0.4459% | 1.1859% | 1.6190% | -0.8541% | +0.3190% | 86 | 3 |
| lucky-glacial-urchin | 5,737 | 0.0594% | 0.2193% | 0.4573% | -0.0603% | +0.1777% | 770 | 0 |
| plucky-hollow-walrus | 5,737 | 0.0244% | 1.0327% | 1.1489% | -0.0004% | +0.1330% | 2,799 | 0 |
| curious-umbral-gecko | 5,737 | 0.0360% | 0.0659% | 1.0619% | +0.0109% | +0.1266% | 4,406 | 0 |
| steady-electric-quokka | 5,737 | 0.1752% | 0.4569% | 0.5957% | -0.2092% | +0.1069% | 541 | 0 |
| lucky-crystalline-narwhal | 5,737 | 0.0308% | 1.1803% | 1.3152% | -0.0547% | +0.0580% | 61 | 0 |
| witty-tangerine-walrus | 5,737 | 0.0035% | 0.0117% | 0.0429% | -0.0067% | +0.0023% | 52 | 0 |
| brisk-umbral-bison | 5,737 | 0.0322% | 1.1061% | 1.2245% | -0.0861% | +0.0009% | 1 | 0 |
| curious-lunar-otter | 5,737 | 0.0075% | 0.0118% | 0.0119% | -0.0100% | -0.0031% | 0 | 0 |
| sly-saffron-ocelot | 5,737 | 0.0891% | 0.2189% | 0.3210% | -0.4877% | -0.2540% | 0 | 0 |
| wry-marbled-puffin | 5,737 | 0.1819% | 0.8187% | 0.8720% | -0.6371% | -0.4068% | 0 | 0 |
| vivid-cobalt-marmot | 5,737 | 0.5087% | 0.7806% | 0.8714% | -0.7913% | -0.4286% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **280** opened: 81 closed by a swap, 6 by drift, 193 still open when the budget ran out. Median lifetime **207 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Juniper→Opal Cross | 42 | 193 blocks | 48% | +0.2807% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 30 | 216 blocks | 97% | +0.8038% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 27 | 212 blocks | 93% | +0.7618% |
| curious-oblique-egret | Opal Quay→Juniper | 25 | 219 blocks | 100% | +0.6613% |
| curious-oblique-egret | Juniper→Opal Quay | 22 | 211 blocks | 91% | +0.7231% |
| nimble-woolly-zebra | Opal Cross→Juniper | 18 | 190 blocks | 44% | +0.1665% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 180 | 212 blocks | nothing pays | 0.5 ETH | -0.373270 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 177 | 211 blocks | nothing pays | 0.5 ETH | -0.374257 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 158 | 212 blocks | nothing pays | 0.5 ETH | -0.085337 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,056** reads across 16 cycles, 21,954 positive after fees; 572 quoted as a round trip, 0 cleared, best quoted net -0.000012 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Opal Quay → Juniper → Opal Quay | 2,891 | 2,872 | +0.9567% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Juniper | 2,913 | 2,836 | +0.9465% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 2,866 | 2,864 | +0.9051% |
| Egret→Lemur→Zebra→Egret | Juniper → Juniper → Opal Hill | 2,709 | 496 | +0.8672% |
| WETH→Zebra→Egret→WETH | Juniper → Opal Hill → Juniper | 2,689 | 1,186 | +0.8424% |

## The census

The wider net: 484 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| candid-tidal-salmon | +49.0771% | $119,926 |
| cheeky-cosmic-tapir | +48.7796% | $105,417 |
| curious-oblique-egret | +0.0529% | $270,936 |
| nimble-woolly-zebra | +0.0486% | $106,655 |
| curious-umbral-gecko | +0.0070% | $1,921,030 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 10.91% fixed against 8.40% variable (+2.51 pts, $2,880,783 deep); Aave Lemur supplies 3.31%, borrows 4.24%; best basis carry BTC: funding 1.37% − Lemur 3.31% = -1.94 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (51,948 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +1.691% with a $43,164 thin leg. Heron ≈ $0.734.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion USDY: 6 pools from $1.15415 to $1.20769 (+4.64%), deepest on near at $1.20769. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:57 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 89 ms | 80 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 78 ms | 69 ms | 0 | yes |
| public | 1rpc.io | 98 ms | 306 ms | 0 | yes |
| public | arbitrum.drpc.org | 56 ms | 57 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 25, 01:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
