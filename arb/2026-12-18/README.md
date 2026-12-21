<div align="center">

# Arbitrage observer — 2026-12-18

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--18-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.29 h observed, 5,746 polls, 5,205 candidates, 3 cleared costs, 0 would have fired; 286 chases; best +0.000105 ETH on brisk-umbral-bison Opal Cross→Opal Row at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.29 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.95 h |
| Polls · pair samples | 5,746 · 91,936 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,301.16 h** of 168 h (774.5%) |
| Study to date (calendar, to the last poll) | 1,303.20 h |
| Heartbeat | last poll Dec 18, 23:57 ET, block 534,677,341 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 5,205 | 5,205 | 3 | **0** | 1 | +0.000126 ETH | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 20:29 ET | brisk-umbral-bison | Opal Cross→Opal Row | +0.0136% | 0.1 ETH | +0.000105 ETH | yes |
| 19:34 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.2729% | 0.01 ETH | +0.000020 ETH | yes |
| 11:27 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0272% | 0.05 ETH | +0.000000 ETH | yes |
| 02:00 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0192% | 0.05 ETH | -0.000002 ETH | no |
| 19:34 ET | lucky-crystalline-narwhal | Juniper→Opal Row | +0.0317% | 0.01 ETH | -0.000006 ETH | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,746 | 0.3284% | 1.5050% | 2.7027% | -0.1819% | +1.6527% | 819 | 317 |
| curious-oblique-egret | 5,746 | 0.2423% | 0.5405% | 1.6909% | +0.2212% | +1.6309% | 5,656 | 1,906 |
| plucky-hollow-walrus | 5,746 | 0.0344% | 0.3736% | 2.2097% | +0.0018% | +1.1997% | 3,125 | 2 |
| witty-glacial-pangolin | 5,746 | 0.0640% | 0.6774% | 1.3794% | -0.0420% | +1.0294% | 1,907 | 343 |
| curious-umbral-gecko | 5,746 | 0.0502% | 0.1370% | 1.0744% | +0.0282% | +0.9566% | 4,970 | 2 |
| nimble-woolly-zebra | 5,746 | 0.1100% | 0.2393% | 0.3953% | +0.0263% | +0.2992% | 3,834 | 0 |
| lucky-glacial-urchin | 5,746 | 0.0764% | 0.3408% | 0.4613% | -0.0431% | +0.2729% | 812 | 0 |
| steady-electric-quokka | 5,746 | 0.1757% | 0.3232% | 0.5988% | -0.1703% | +0.2488% | 572 | 0 |
| wry-marbled-puffin | 5,746 | 0.3428% | 0.8101% | 1.5465% | -0.6344% | +0.2465% | 1 | 0 |
| sly-prismatic-newt | 5,746 | 0.6965% | 1.2209% | 1.5132% | -0.6035% | +0.2132% | 96 | 0 |
| lucky-crystalline-narwhal | 5,746 | 0.0260% | 1.1176% | 1.4965% | -0.0564% | +0.0752% | 41 | 0 |
| brisk-umbral-bison | 5,746 | 0.0229% | 0.0634% | 0.3167% | -0.0887% | +0.0136% | 1 | 0 |
| witty-tangerine-walrus | 5,746 | 0.0024% | 0.0123% | 0.0520% | -0.0068% | +0.0009% | 13 | 0 |
| curious-lunar-otter | 5,746 | 0.0030% | 0.0055% | 0.0083% | -0.0123% | -0.0093% | 0 | 0 |
| sly-saffron-ocelot | 5,746 | 0.1680% | 0.4581% | 0.5336% | -0.4236% | -0.0564% | 0 | 0 |
| vivid-cobalt-marmot | 5,746 | 0.3820% | 0.7483% | 0.8708% | -0.9180% | -0.4292% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **286** opened: 82 closed by a swap, 15 by drift, 189 still open when the budget ran out. Median lifetime **207 blocks** (60.2 s), p90 60.4 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 43 | 210 blocks | 91% | +0.6086% |
| curious-oblique-egret | Opal Quay→Juniper | 36 | 215 blocks | 100% | +0.7166% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 21 | 218 blocks | 91% | +0.7007% |
| nimble-woolly-zebra | Opal Cross→Juniper | 21 | 203 blocks | 62% | +0.1843% |
| nimble-woolly-zebra | Juniper→Opal Cross | 18 | 203 blocks | 50% | +0.2975% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 16 | 195 blocks | 50% | +0.1769% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:52 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 206 | 212 blocks | nothing pays | 0.5 ETH | -0.372448 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 195 | 210 blocks | nothing pays | 0.5 ETH | -0.372948 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 122 | 212 blocks | nothing pays | 0.5 ETH | -0.086702 ETH | — |

## Triangles

Three-pair cycles priced each poll: **45,968** reads across 16 cycles, 25,260 positive after fees; 543 quoted as a round trip, 0 cleared, best quoted net -0.000016 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Opal Cross → Juniper → Opal Quay | 1,821 | 1,814 | +1.8655% |
| Lemur→Zebra→WETH→Lemur | Opal Cross → Opal Quay → Rowan Quay | 2,271 | 2,188 | +1.5343% |
| Lemur→WETH→Zebra→Lemur | Opal Hill → Opal Cross → Opal Row | 3,475 | 3,397 | +1.5302% |
| Lemur→WETH→Lemur→Lemur | Opal Hill → Opal Cross → Opal Row | 2,947 | 1,412 | +1.5287% |
| WETH→Lemur→Copper→WETH | Opal Cross → Opal Hill → Opal Hill | 3,071 | 52 | +1.3779% |

## The census

The wider net: 483 pools on the chain read from a public listing at 23:53 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| curious-oblique-egret | +0.0455% | $253,879 |
| curious-umbral-gecko | +0.0059% | $1,964,879 |
| merry-electric-gecko | -0.0105% | $163,059 |
| curious-umbral-gecko | -0.0107% | $348,274 |
| plucky-hollow-walrus | -0.1401% | $581,192 |

## The frontier

Four scouts read public sources only (last run 23:17 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 2–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.56% fixed against 7.16% variable (+4.39 pts, $2,734,463 deep); Aave Lemur supplies 3.40%, borrows 4.30%; best basis carry BTC: funding 1.37% − Lemur 3.40% = -2.03 pts.
- **TON.** 50 Heron pools above $50,000 on two DEXes (51,772 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.664% with a $44,139 thin leg. Heron ≈ $0.762.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.07776 to $1.10678 (+2.69%), deepest on eth at $1.07776. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 01:05 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 57 ms | 64 ms | 3 | yes |
| public | arbitrum-one.publicnode.com | 48 ms | 56 ms | 0 | yes |
| public | 1rpc.io | 64 ms | 327 ms | 11 | yes |
| public | arbitrum.drpc.org | 53 ms | 56 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 20, 01:14 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
