<div align="center">

# Arbitrage observer — 2026-12-30

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--30-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.40 h observed, 5,759 polls, 5,347 candidates, 0 cleared costs, 0 would have fired; 284 chases; best -0.000001 ETH on plucky-hollow-walrus Rowan Cross→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.40 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,759 · 92,144 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,576.27 h** of 168 h (938.3%) |
| Study to date (calendar, to the last poll) | 1,591.25 h |
| Heartbeat | last poll Dec 30, 23:59 ET, block 538,260,895 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,347 | 5,347 | 0 | **0** | 0 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 17:14 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0197% | 0.05 ETH | -0.000001 ETH ($0.00) | no |
| 17:21 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0089% | 0.05 ETH | -0.000003 ETH (-$0.01) | no |
| 07:14 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0164% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 18:51 ET | lucky-glacial-urchin | Opal Cross→Juniper | +0.0495% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 10:10 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0278% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,759 | 0.8026% | 1.9324% | 2.4155% | -0.0315% | +1.3655% | 2,345 | 1,130 |
| curious-oblique-egret | 5,759 | 0.2256% | 0.6380% | 1.2597% | +0.2021% | +1.2368% | 5,633 | 1,617 |
| steady-electric-quokka | 5,759 | 0.1364% | 0.3266% | 1.2402% | -0.2136% | +0.8902% | 414 | 1 |
| sly-prismatic-newt | 5,759 | 0.6164% | 1.3548% | 1.7019% | -0.6836% | +0.4019% | 333 | 33 |
| nimble-woolly-zebra | 5,759 | 0.1232% | 0.2773% | 0.4410% | +0.0410% | +0.3663% | 4,103 | 4 |
| lucky-crystalline-narwhal | 5,759 | 0.0453% | 1.1241% | 1.3370% | -0.0418% | +0.1528% | 515 | 0 |
| curious-umbral-gecko | 5,759 | 22.4950% | 242.2004% | 297.6154% | +0.0123% | +0.1469% | 4,485 | 0 |
| witty-glacial-pangolin | 5,759 | 0.0475% | 0.3230% | 0.4888% | -0.0565% | +0.1388% | 329 | 0 |
| lucky-glacial-urchin | 5,759 | 0.0631% | 0.2965% | 0.4616% | -0.0577% | +0.1000% | 631 | 0 |
| plucky-hollow-walrus | 5,759 | 0.0246% | 0.0737% | 1.0360% | +0.0001% | +0.0778% | 2,907 | 0 |
| brisk-umbral-bison | 5,759 | 0.0292% | 0.2662% | 0.3648% | -0.0891% | +0.0148% | 1 | 0 |
| sly-saffron-ocelot | 5,759 | 0.0975% | 0.2578% | 0.6047% | -0.5185% | +0.0056% | 6 | 0 |
| curious-lunar-otter | 5,759 | 0.0043% | 0.0100% | 0.0148% | -0.0107% | -0.0002% | 0 | 0 |
| witty-tangerine-walrus | 5,759 | 0.0027% | 0.0114% | 0.0202% | -0.0067% | -0.0006% | 0 | 0 |
| wry-marbled-puffin | 5,759 | 0.2150% | 0.9076% | 1.0947% | -0.5882% | -0.1777% | 0 | 0 |
| vivid-cobalt-marmot | 5,759 | 0.4257% | 0.7499% | 0.8451% | -0.8743% | -0.4549% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **284** opened: 56 closed by a swap, 11 by drift, 217 still open when the budget ran out. Median lifetime **214 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 25 | 221 blocks | 96% | +0.7901% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 24 | 217 blocks | 96% | +0.4915% |
| nimble-woolly-zebra | Juniper→Opal Cross | 24 | 217 blocks | 63% | +0.2361% |
| curious-oblique-egret | Opal Quay→Juniper | 24 | 214 blocks | 96% | +0.7810% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 24 | 217 blocks | 96% | +0.6579% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 24 | 216 blocks | 75% | +1.3491% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:59 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 188 | 210 blocks | nothing pays | 0.5 ETH | -0.374674 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 180 | 209 blocks | nothing pays | 0.5 ETH | -0.374694 ETH | — |
| curious-oblique-egret | Juniper→Opal Quay | 155 | 211 blocks | nothing pays | 0.5 ETH | -0.069320 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,072** reads across 16 cycles, 21,855 positive after fees; 560 quoted as a round trip, 0 cleared, best quoted net -0.000011 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Opal Quay → Rowan Quay → Opal Quay | 2,829 | 2,826 | +1.2552% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Rowan Cross | 2,898 | 2,757 | +1.1774% |
| WETH→Zebra→Egret→WETH | Rowan Quay → Opal Hill → Juniper | 3,158 | 1,679 | +0.9925% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 2,930 | 2,929 | +0.8901% |
| Lemur→WETH→Zebra→Lemur | Juniper → Rowan Quay → Opal Row | 2,861 | 2,716 | +0.8867% |

## The census

The wider net: 481 pools on the chain read from a public listing at 23:50 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| cheeky-cosmic-tapir | +64.0279% | $108,406 |
| candid-tidal-salmon | +31.1512% | $111,190 |
| steady-peculiar-capybara | +8.2023% | $125,513 |
| frisky-nebulous-jackal | +4.8284% | $306,208 |
| jolly-glacial-urchin | +1.0228% | $142,611 |

## The frontier

Four scouts read public sources only (last run 23:14 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 0–9 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.56% fixed against 6.44% variable (+3.12 pts, $2,984,253 deep); Aave Lemur supplies 3.31%, borrows 4.24%; best basis carry BTC: funding 1.37% − Lemur 3.31% = -1.95 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (52,086 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 1 apart after fees — best vivid-cobalt-tapir +3.020% with a $43,101 thin leg. Heron ≈ $0.705.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07805 to $1.11125 (+3.08%), deepest on eth at $1.07805. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:08 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 64 ms | 71 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 67 ms | 68 ms | 0 | yes |
| public | 1rpc.io | 240 ms | 569 ms | 5 | yes |
| public | arbitrum.drpc.org | 52 ms | 51 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Jan 1, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
