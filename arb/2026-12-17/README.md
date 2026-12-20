<div align="center">

# Arbitrage observer — 2026-12-17

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--17-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.60 h observed, 5,731 polls, 5,785 candidates, 0 cleared costs, 0 would have fired; 287 chases; best -0.000001 ETH on lucky-glacial-urchin Rowan Cross→Opal Cross at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.60 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.92 h |
| Polls · pair samples | 5,731 · 91,696 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,276.87 h** of 168 h (760.0%) |
| Study to date (calendar, to the last poll) | 1,279.25 h |
| Heartbeat | last poll Dec 17, 23:59 ET, block 534,370,493 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,785 | 5,785 | 0 | **0** | 7 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 12:05 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.1161% | 0.01 ETH | -0.000001 ETH | no |
| 17:53 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0418% | 0.05 ETH | -0.000007 ETH | no |
| 17:37 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0428% | 0.05 ETH | -0.000007 ETH | no |
| 17:38 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0428% | 0.05 ETH | -0.000007 ETH | no |
| 07:31 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0421% | 0.05 ETH | -0.000008 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | 5,731 | 0.2234% | 0.7026% | 1.5957% | +0.1934% | +1.3340% | 5,620 | 1,485 |
| steady-lunar-wombat | 5,731 | 0.4902% | 1.8242% | 2.3769% | -0.0264% | +1.3269% | 2,415 | 1,142 |
| witty-glacial-pangolin | 5,731 | 0.3373% | 0.7758% | 1.0330% | -0.0040% | +0.6830% | 2,806 | 756 |
| plucky-hollow-walrus | 5,731 | 0.0270% | 1.0322% | 1.6892% | +0.0003% | +0.6792% | 2,928 | 1 |
| sly-prismatic-newt | 5,731 | 0.7112% | 1.2090% | 1.7512% | -0.5888% | +0.4512% | 146 | 4 |
| curious-umbral-gecko | 5,731 | 0.0788% | 0.1972% | 1.0924% | +0.0567% | +0.4430% | 5,367 | 1 |
| wry-marbled-puffin | 5,731 | 0.3445% | 0.8586% | 1.3796% | -0.5436% | +0.2708% | 20 | 0 |
| sly-saffron-ocelot | 5,731 | 0.0781% | 0.2297% | 0.8503% | -0.5119% | +0.2634% | 1 | 0 |
| nimble-woolly-zebra | 5,731 | 0.1061% | 0.2323% | 0.5065% | +0.0228% | +0.2565% | 3,702 | 0 |
| steady-electric-quokka | 5,731 | 0.1438% | 0.3550% | 0.5674% | -0.1724% | +0.2174% | 807 | 0 |
| lucky-glacial-urchin | 5,731 | 0.0587% | 0.3664% | 0.4823% | -0.0609% | +0.1931% | 580 | 0 |
| lucky-crystalline-narwhal | 5,731 | 0.0259% | 1.1489% | 1.5508% | -0.0579% | +0.0412% | 36 | 0 |
| brisk-umbral-bison | 5,731 | 0.0225% | 0.0684% | 0.3365% | -0.0873% | +0.0138% | 1 | 0 |
| curious-lunar-otter | 5,731 | 0.0048% | 0.0094% | 0.0150% | -0.0103% | +0.0000% | 0 | 0 |
| witty-tangerine-walrus | 5,731 | 0.0019% | 0.0118% | 0.0171% | -0.0076% | -0.0003% | 0 | 0 |
| vivid-cobalt-marmot | 5,731 | 0.6102% | 0.8655% | 0.9252% | -0.6898% | -0.3748% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **287** opened: 66 closed by a swap, 9 by drift, 212 still open when the budget ran out. Median lifetime **216 blocks** (60.2 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 34 | 224 blocks | 94% | +0.7676% |
| curious-umbral-gecko | Juniper→Rowan Quay | 26 | 214 blocks | 62% | +0.1949% |
| curious-umbral-gecko | Rowan Quay→Juniper | 23 | 171 blocks | 39% | +0.2414% |
| curious-umbral-gecko | Opal Quay→Rowan Quay | 23 | 179 blocks | 48% | +0.2356% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 21 | 212 blocks | 91% | +1.1671% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 19 | 217 blocks | 79% | +0.7481% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 189 | 213 blocks | nothing pays | 0.5 ETH | -0.367779 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 170 | 211 blocks | nothing pays | 0.5 ETH | -0.368616 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 132 | 215 blocks | nothing pays | 0.5 ETH | -0.157428 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,000** reads across 16 cycles, 27,095 positive after fees; 545 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Opal Quay → Rowan Quay → Opal Quay | 2,266 | 2,266 | +1.3873% |
| Lemur→Zebra→WETH→Lemur | Rowan Cross → Opal Quay → Juniper | 2,363 | 2,261 | +1.2950% |
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 3,531 | 1,961 | +1.1991% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Row | 3,387 | 3,290 | +1.0129% |
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Rowan Quay | 2,219 | 634 | +0.8442% |

## The census

The wider net: 484 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| curious-umbral-gecko | +0.0226% | $205,383 |
| merry-electric-gecko | -0.0075% | $155,044 |
| curious-oblique-egret | -0.0292% | $232,582 |
| plucky-hollow-walrus | -0.1407% | $539,613 |
| witty-tangerine-walrus | -0.2691% | $97,470 |

## The frontier

Four scouts read public sources only (last run 23:17 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.56% fixed against 7.11% variable (+4.45 pts, $2,732,969 deep); Aave Lemur supplies 3.39%, borrows 4.29%; best basis carry BTC: funding 1.37% − Lemur 3.39% = -2.02 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,729 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.664% with a $43,741 thin leg. Heron ≈ $0.754.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 6 pools from $0.99316 to $1.01704 (+2.40%), deepest on eth at $1.01704. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:03 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 68 ms | 73 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 57 ms | 65 ms | 1 | yes |
| public | 1rpc.io | 85 ms | 219 ms | 6 | yes |
| public | arbitrum.drpc.org | 59 ms | 57 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 18, 01:13 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
