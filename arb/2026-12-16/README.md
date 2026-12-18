<div align="center">

# Arbitrage observer — 2026-12-16

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--16-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.58 h observed, 5,733 polls, 5,841 candidates, 1 cleared costs, 0 would have fired; 288 chases; best +0.000000 ETH on plucky-hollow-walrus Rowan Cross→Rowan Quay at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.58 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.91 h |
| Polls · pair samples | 5,733 · 91,728 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,252.26 h** of 168 h (745.4%) |
| Study to date (calendar, to the last poll) | 1,255.25 h |
| Heartbeat | last poll Dec 16, 23:59 ET, block 534,055,555 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,841 | 5,841 | 1 | **0** | 2 | +0.000000 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 09:18 ET | plucky-hollow-walrus | Rowan Cross→Rowan Quay | +0.0110% | 0.1 ETH | +0.000000 ETH | yes |
| 09:28 ET | curious-oblique-egret | Juniper→Opal Cross | +0.3231% | 0.01 ETH | -0.000003 ETH | no |
| 09:22 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0490% | 0.05 ETH | -0.000005 ETH | no |
| 02:31 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1063% | 0.01 ETH | -0.000007 ETH | no |
| 08:39 ET | lucky-glacial-urchin | Rowan Cross→Juniper | +0.1042% | 0.01 ETH | -0.000007 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,733 | 0.9804% | 2.1776% | 2.5210% | -0.0173% | +1.4710% | 2,850 | 1,648 |
| curious-oblique-egret | 5,733 | 0.2406% | 0.6615% | 1.4144% | +0.2151% | +0.7865% | 5,725 | 1,875 |
| witty-glacial-pangolin | 5,733 | 0.0816% | 0.6849% | 0.9923% | -0.0371% | +0.6423% | 1,816 | 396 |
| sly-prismatic-newt | 5,733 | 0.5053% | 1.1459% | 1.6704% | -0.7947% | +0.3704% | 147 | 2 |
| nimble-woolly-zebra | 5,733 | 0.1039% | 0.2430% | 0.4736% | +0.0291% | +0.2830% | 3,864 | 0 |
| curious-umbral-gecko | 5,733 | 0.0807% | 0.1901% | 1.0855% | +0.0595% | +0.2752% | 5,306 | 0 |
| wry-marbled-puffin | 5,733 | 0.3732% | 0.9497% | 1.4663% | -0.5681% | +0.1663% | 59 | 0 |
| steady-electric-quokka | 5,733 | 0.1428% | 0.3256% | 0.5072% | -0.2036% | +0.1572% | 631 | 0 |
| plucky-hollow-walrus | 5,733 | 0.0266% | 0.3789% | 1.1336% | +0.0002% | +0.1563% | 2,919 | 0 |
| lucky-glacial-urchin | 5,733 | 0.0795% | 0.3213% | 0.4366% | -0.0538% | +0.1063% | 796 | 0 |
| lucky-crystalline-narwhal | 5,733 | 0.0296% | 1.1290% | 1.4888% | -0.0550% | +0.0289% | 73 | 0 |
| brisk-umbral-bison | 5,733 | 0.0284% | 0.0743% | 0.3319% | -0.0828% | +0.0054% | 2 | 0 |
| witty-tangerine-walrus | 5,733 | 0.0019% | 0.0122% | 0.0193% | -0.0078% | +0.0004% | 4 | 0 |
| curious-lunar-otter | 5,733 | 0.0016% | 0.0080% | 0.0089% | -0.0134% | -0.0089% | 0 | 0 |
| sly-saffron-ocelot | 5,733 | 0.0926% | 0.2486% | 0.3475% | -0.5002% | -0.2461% | 0 | 0 |
| vivid-cobalt-marmot | 5,733 | 0.5901% | 0.7599% | 0.8504% | -0.7099% | -0.4496% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **288** opened: 73 closed by a swap, 6 by drift, 209 still open when the budget ran out. Median lifetime **209 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 31 | 213 blocks | 97% | +0.6415% |
| curious-umbral-gecko | Juniper→Rowan Quay | 30 | 198 blocks | 50% | +0.6321% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 29 | 212 blocks | 97% | +0.7318% |
| curious-umbral-gecko | Opal Quay→Rowan Quay | 29 | 208 blocks | 55% | +0.7731% |
| steady-lunar-wombat | Opal Hill→Opal Cross | 27 | 214 blocks | 93% | +1.3978% |
| curious-umbral-gecko | Rowan Quay→Juniper | 24 | 208 blocks | 67% | +0.1996% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 181 | 211 blocks | nothing pays | 0.5 ETH | -0.368182 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 177 | 211 blocks | nothing pays | 0.5 ETH | -0.367307 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 143 | 212 blocks | nothing pays | 0.5 ETH | -0.319569 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,032** reads across 16 cycles, 25,945 positive after fees; 559 quoted as a round trip, 0 cleared, best quoted net -0.000015 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Zebra→Egret→WETH | Opal Quay → Opal Hill → Juniper | 3,279 | 1,595 | +1.0213% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Row | 3,424 | 3,316 | +0.8835% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,371 | 3,371 | +0.8269% |
| Egret→Lemur→Zebra→Egret | Juniper → Juniper → Opal Hill | 2,955 | 667 | +0.7919% |
| WETH→Lemur→Zebra→WETH | Opal Quay → Juniper → Opal Quay | 2,383 | 2,383 | +0.7726% |

## The census

The wider net: 486 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +2.7897% | $142,617 |
| curious-umbral-gecko | +0.0164% | $125,390 |
| merry-electric-gecko | -0.0036% | $122,000 |
| brisk-umbral-bison | -0.0303% | $165,712 |
| curious-oblique-egret | -0.1125% | $228,836 |

## The frontier

Four scouts read public sources only (last run 23:17 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.52% fixed against 7.11% variable (+4.42 pts, $2,733,162 deep); Aave Lemur supplies 3.27%, borrows 4.21%; best basis carry BTC: funding 1.37% − Lemur 3.27% = -1.90 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,699 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.664% with a $43,072 thin leg. Heron ≈ $0.742.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 6 pools from $0.92216 to $1.16396 (+26.22%), deepest on near at $0.92216. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:51 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 72 ms | 76 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 64 ms | 66 ms | 0 | yes |
| public | 1rpc.io | 73 ms | 312 ms | 4 | yes |
| public | arbitrum.drpc.org | 59 ms | 56 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 17, 01:11 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
