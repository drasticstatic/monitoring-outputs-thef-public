<div align="center">

# Arbitrage observer — 2026-11-30

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--11--30-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.33 h observed, 5,740 polls, 4,923 candidates, 0 cleared costs, 0 would have fired; 280 chases; best -0.000005 ETH on plucky-hollow-walrus Rowan Quay→Juniper at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.33 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,740 · 64,862 |
| Pairs watched · pools priced | 17 · 85 |
| Study to date (observed) | **853.63 h** of 168 h (508.1%) |
| Study to date (calendar, to the last poll) | 871.25 h |
| Heartbeat | last poll Nov 30, 23:59 ET, block 529,052,685 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,923 | 4,923 | 0 | **0** | 1 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 14:41 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0195% | 0.05 ETH | -0.000005 ETH (-$0.01) | no |
| 11:08 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0415% | 0.05 ETH | -0.000006 ETH (-$0.01) | no |
| 23:31 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0390% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 13:23 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0280% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 22:59 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0174% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,740 | 0.8451% | 1.7045% | 2.1398% | +0.0403% | +1.0898% | 3,294 | 1,147 |
| curious-oblique-egret | 5,740 | 0.0908% | 0.4242% | 1.2908% | +0.0690% | +1.0140% | 5,388 | 480 |
| nimble-woolly-zebra | 5,740 | 0.1006% | 0.2472% | 0.3645% | +0.0213% | +0.2659% | 3,655 | 0 |
| sly-prismatic-newt | 287 | 0.2134% | 1.1337% | 1.2129% | -0.1384% | +0.1629% | 32 | 0 |
| curious-umbral-gecko | 5,740 | 0.0306% | 0.0644% | 1.0298% | +0.0100% | +0.1548% | 4,283 | 0 |
| plucky-hollow-walrus | 5,740 | 0.0234% | 0.0832% | 1.1207% | -0.0007% | +0.1107% | 2,737 | 0 |
| lucky-glacial-urchin | 5,740 | 0.0544% | 0.3283% | 0.4009% | -0.0636% | +0.0826% | 284 | 0 |
| lucky-crystalline-narwhal | 5,740 | 0.0246% | 1.1531% | 1.3714% | -0.0576% | +0.0368% | 33 | 0 |
| steady-electric-quokka | 287 | 0.1024% | 0.3081% | 0.3081% | -0.1794% | +0.0000% | 53 | 0 |
| bold-nebulous-dingo | 287 | 0.0195% | 0.0426% | 0.0803% | +0.0000% | +0.0000% | 287 | 0 |
| witty-tangerine-walrus | 5,740 | 0.0018% | 0.0096% | 0.0144% | -0.0085% | -0.0038% | 0 | 0 |
| brisk-umbral-bison | 5,740 | 0.0204% | 0.2839% | 0.3837% | -0.0885% | -0.0052% | 0 | 0 |
| curious-lunar-otter | 5,740 | 0.0046% | 0.0072% | 0.0074% | -0.0105% | -0.0078% | 0 | 0 |
| witty-glacial-pangolin | 287 | 0.0268% | 0.0590% | 0.0845% | -0.0732% | -0.0155% | 0 | 0 |
| wry-marbled-puffin | 5,740 | 0.4917% | 0.9507% | 1.0119% | -0.5852% | -0.2881% | 0 | 0 |
| sly-saffron-ocelot | 287 | 0.0441% | 0.1331% | 0.1331% | -0.5391% | -0.4501% | 0 | 0 |
| vivid-cobalt-marmot | 287 | 0.7071% | 0.7475% | 0.7581% | -0.5929% | -0.5419% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **280** opened: 90 closed by a swap, 37 by drift, 153 still open when the budget ran out. Median lifetime **199 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 32 | 210 blocks | 84% | +0.8427% |
| nimble-woolly-zebra | Opal Cross→Juniper | 31 | 192 blocks | 52% | +0.2114% |
| nimble-woolly-zebra | Juniper→Opal Cross | 31 | 189 blocks | 42% | +0.2160% |
| curious-oblique-egret | Opal Quay→Juniper | 30 | 206 blocks | 73% | +0.3437% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 26 | 198 blocks | 54% | +0.5851% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 23 | 212 blocks | 78% | +0.9991% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (143 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 164 | 203 blocks | nothing pays | 0.5 ETH | -0.332551 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 160 | 196 blocks | nothing pays | 0.5 ETH | -0.317635 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 172 | 187 blocks | nothing pays | 0.5 ETH | -0.317785 ETH | — |

## Triangles

Three-pair cycles priced each poll: **24,395** reads across 18 cycles, 12,816 positive after fees; 651 quoted as a round trip, 0 cleared, best quoted net -0.000012 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 2,772 | 2,745 | +0.9699% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 2,968 | 2,936 | +0.6189% |
| WETH→Lemur→Egret→WETH | Opal Quay → Opal Cross → Juniper | 3,181 | 2,633 | +0.3208% |
| WETH→Egret→Lemur→WETH | Juniper → Opal Cross → Opal Quay | 2,559 | 2,048 | +0.3079% |
| Egret→Lemur→Zebra→Egret | Opal Cross → Rowan Quay → Opal Hill | 231 | 178 | +0.2953% |

## The census

The wider net: 497 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +25.3526% | $299,641 |
| cheeky-cosmic-tapir | +11.1618% | $214,655 |
| curious-umbral-gecko | +0.2083% | $146,417 |
| curious-oblique-egret | +0.1401% | $263,018 |
| curious-umbral-gecko | +0.0924% | $361,245 |

## The frontier

Four scouts read public sources only (last run 23:55 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–27 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.75% fixed against 6.71% variable (+3.04 pts, $3,169,178 deep); Aave Lemur supplies 4.51%, borrows 5.40%; best basis carry BTC: funding 1.37% − Lemur 4.51% = -3.14 pts.
- **TON.** 54 Heron pools above $50,000 on two DEXes (51,103 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.399% with a $57,552 thin leg. Heron ≈ $0.989.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 5 pools from $0.99265 to $1.00964 (+1.71%), deepest on cardano at $1.00964. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:55 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.81 blocks/s (median block 302 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 52 ms | 55 ms | 0 | yes |
| public | arb1.arbitrum.io | 72 ms | 77 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 66 ms | 70 ms | 0 | yes |
| public | 1rpc.io | 835 ms | 543 ms | 2 | yes |
| public | arbitrum.drpc.org | 73 ms | 80 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 2, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
