<div align="center">

# Arbitrage observer — 2026-12-03

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--03-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 28.39 h observed, 5,676 polls, 6,778 candidates, 3 cleared costs, 0 would have fired; 287 chases; best +0.000008 ETH on curious-umbral-gecko Rowan Quay→Juniper at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **28.39 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,676 · 96,399 |
| Pairs watched · pools priced | 17 · 83 |
| Study to date (observed) | **930.06 h** of 168 h (553.6%) |
| Study to date (calendar, to the last poll) | 943.25 h |
| Heartbeat | last poll Dec 3, 23:59 ET, block 529,999,452 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,778 | 6,770 | 3 | **0** | 55 | +0.000009 ETH | 0.00001204 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 05:16 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.1355% | 0.01 ETH | +0.000008 ETH ($0.01) | yes |
| 18:22 ET | witty-glacial-pangolin | Opal Row→Opal Cross | +0.1254% | 0.01 ETH | +0.000001 ETH ($0.00) | yes |
| 08:41 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0128% | 0.05 ETH | +0.000000 ETH ($0.00) | yes |
| 05:15 ET | witty-glacial-pangolin | Rowan Cross→Opal Cross | +0.2170% | 0.01 ETH | +0.000000 ETH ($0.00) | no |
| 07:18 ET | brisk-umbral-bison | Rowan Cross→Opal Cross | +0.0408% | 0.01 ETH | -0.000003 ETH ($0.00) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,676 | 1.3793% | 1.9746% | 2.5175% | +0.2105% | +1.4675% | 4,656 | 2,689 |
| curious-oblique-egret | 5,673 | 0.2705% | 0.7283% | 1.4346% | +0.2433% | +1.1114% | 5,627 | 2,335 |
| curious-umbral-gecko | 5,673 | 0.0396% | 0.1074% | 1.0717% | +0.0185% | +0.9772% | 4,699 | 16 |
| sly-prismatic-newt | 5,676 | 0.2403% | 1.3803% | 1.8001% | -0.1385% | +0.7501% | 1,227 | 342 |
| brisk-umbral-bison | 5,676 | 0.0375% | 0.3081% | 0.5942% | -0.0842% | +0.4942% | 44 | 1 |
| nimble-woolly-zebra | 5,676 | 0.1121% | 0.2621% | 0.4969% | +0.0319% | +0.4219% | 3,928 | 19 |
| witty-glacial-pangolin | 5,676 | 0.0739% | 0.4009% | 0.5802% | -0.0369% | +0.3090% | 1,491 | 1 |
| steady-electric-quokka | 5,673 | 0.1396% | 0.3141% | 0.5510% | -0.2104% | +0.2010% | 689 | 0 |
| plucky-hollow-walrus | 5,673 | 0.0298% | 0.1042% | 1.2074% | -0.0011% | +0.1773% | 2,642 | 0 |
| lucky-glacial-urchin | 5,675 | 0.0566% | 0.3191% | 0.4828% | -0.0573% | +0.1400% | 587 | 0 |
| lucky-crystalline-narwhal | 5,672 | 0.0294% | 1.1688% | 1.3634% | -0.0530% | +0.1156% | 172 | 0 |
| witty-tangerine-walrus | 5,675 | 0.0030% | 0.0149% | 0.1008% | -0.0072% | +0.0883% | 127 | 0 |
| curious-lunar-otter | 5,674 | 0.0051% | 0.0084% | 0.0185% | -0.0101% | +0.0035% | 36 | 0 |
| sly-saffron-ocelot | 5,673 | 0.1615% | 0.3059% | 0.4597% | -0.4229% | +0.0000% | 10 | 0 |
| bold-nebulous-dingo | 5,611 | 0.0500% | 0.1572% | 0.3763% | +0.0000% | +0.0000% | 5,611 | 0 |
| vivid-cobalt-marmot | 5,672 | 0.4962% | 0.7300% | 0.8137% | -0.8035% | +0.0000% | 3 | 0 |
| wry-marbled-puffin | 5,675 | 0.4528% | 0.9507% | 1.2891% | -0.5874% | -0.0109% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **287** opened: 9 closed by a swap, 105 by drift, 173 still open when the budget ran out. Median lifetime **230 blocks** (60.1 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 42 | 236 blocks | 91% | +1.0262% |
| curious-oblique-egret | Opal Quay→Juniper | 37 | 239 blocks | 92% | +0.7439% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 21 | 231 blocks | 67% | +0.7682% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 20 | 239 blocks | 95% | +0.6204% |
| curious-oblique-egret | Juniper→Opal Quay | 18 | 241 blocks | 83% | +0.9389% |
| nimble-woolly-zebra | Opal Cross→Juniper | 17 | 126 blocks | 12% | +0.3258% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 190 | 204 blocks | nothing pays | 0.5 ETH | -0.364646 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 184 | 199 blocks | nothing pays | 0.5 ETH | -0.364478 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 149 | 206 blocks | nothing pays | 0.5 ETH | -0.134549 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,264** reads across 18 cycles, 29,824 positive after fees; 885 quoted as a round trip, 1 cleared, best quoted net +0.000008 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Opal Cross → Opal Hill → Opal Cross | 2,484 | 2,269 | +1.5613% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Juniper → Juniper | 3,150 | 2,260 | +1.4892% |
| Lemur→Zebra→WETH→Lemur | Rowan Cross → Opal Quay → Juniper | 2,253 | 2,184 | +1.1568% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Opal Quay | 3,480 | 3,476 | +1.1224% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 2,216 | 2,215 | +1.0858% |

## The census

The wider net: 495 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| witty-verdant-salmon | +198.6965% | $841,499 |
| jolly-glacial-urchin | +39.3680% | $240,955 |
| frisky-electric-gecko | +0.5997% | $58,932 |
| curious-umbral-gecko | +0.0549% | $124,203 |
| merry-electric-gecko | -0.0111% | $180,285 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 10.35% fixed against 6.93% variable (+3.41 pts, $3,290,259 deep); Aave Lemur supplies 6.27%, borrows 7.39%; best basis carry BTC: funding 1.37% − Lemur 6.27% = -4.90 pts.
- **TON.** 51 Heron pools above $50,000 on two DEXes (51,261 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.746% with a $48,721 thin leg. Heron ≈ $0.839.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 4 pools from $1.15037 to $1.18763 (+3.24%), deepest on solana at $1.15103. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.81 blocks/s (median block 302 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 48 ms | 55 ms | 0 | yes |
| public | arb1.arbitrum.io | 64 ms | 68 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 65 ms | 68 ms | 0 | yes |
| public | 1rpc.io | 157 ms | 4,121 ms | 5 | yes |
| public | arbitrum.drpc.org | 74 ms | 83 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 4, 00:04 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
