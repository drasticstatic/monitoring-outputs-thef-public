<div align="center">

# Arbitrage observer — 2026-12-05

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--05-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.83 h observed, 5,755 polls, 7,213 candidates, 5 cleared costs, 1 would have fired; 288 chases; best +0.000597 ETH on curious-umbral-gecko Juniper→Rowan Cross at 0.1 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.83 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 5,755 · 97,820 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **978.90 h** of 168 h (582.7%) |
| Study to date (calendar, to the last poll) | 991.25 h |
| Heartbeat | last poll Dec 5, 23:59 ET, block 530,674,718 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 7,213 | 6,979 | 5 | **1** | 1,170 | +0.000638 ETH | 0.00001205 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 07:49 ET | curious-umbral-gecko | Juniper→Rowan Cross | +1.3604% | 0.1 ETH | +0.000597 ETH ($0.79) | yes |
| 08:15 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0176% | 0.1 ETH | +0.000016 ETH ($0.02) | yes |
| 09:10 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0086% | 0.05 ETH | +0.000012 ETH ($0.02) | yes |
| 08:22 ET | brisk-umbral-bison | Opal Cross→Rowan Cross | +0.0524% | 0.1 ETH | +0.000007 ETH ($0.01) | yes |
| 08:20 ET | lucky-glacial-urchin | Juniper→Opal Cross | +0.0879% | 0.05 ETH | +0.000005 ETH ($0.01) | yes |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| witty-glacial-pangolin | 5,755 | 0.1918% | 1.3890% | 5.2198% | +0.0111% | +4.8698% | 3,152 | 1,263 |
| curious-oblique-egret | 5,755 | 0.2622% | 0.6709% | 2.3100% | +0.2232% | +2.2500% | 5,711 | 2,088 |
| steady-lunar-wombat | 5,755 | 0.2911% | 1.7725% | 2.6549% | +0.0441% | +1.6049% | 2,923 | 829 |
| curious-umbral-gecko | 5,755 | 0.0712% | 0.1454% | 3.6927% | +0.0457% | +1.3604% | 5,282 | 28 |
| sly-prismatic-newt | 5,755 | 0.2957% | 1.3773% | 2.0398% | -0.1169% | +0.8652% | 1,653 | 360 |
| nimble-woolly-zebra | 5,755 | 0.1138% | 0.2582% | 0.7103% | +0.0084% | +0.6103% | 3,146 | 37 |
| brisk-umbral-bison | 5,755 | 0.0421% | 0.3742% | 1.8628% | -0.0836% | +0.5869% | 49 | 2 |
| plucky-hollow-walrus | 5,755 | 0.0304% | 1.0148% | 1.3045% | +0.0006% | +0.2945% | 2,986 | 0 |
| sly-saffron-ocelot | 5,755 | 0.1529% | 0.5064% | 0.9368% | -0.4818% | +0.2497% | 41 | 0 |
| lucky-glacial-urchin | 5,755 | 0.0734% | 0.3746% | 0.5014% | -0.0450% | +0.2136% | 942 | 0 |
| steady-electric-quokka | 5,754 | 0.1446% | 0.3555% | 0.5013% | -0.2030% | +0.1513% | 533 | 0 |
| lucky-crystalline-narwhal | 5,755 | 0.0329% | 1.1893% | 1.4441% | -0.0541% | +0.1069% | 124 | 0 |
| curious-lunar-otter | 5,755 | 0.0064% | 0.0639% | 0.1391% | -0.0099% | +0.1003% | 1,033 | 0 |
| wry-marbled-puffin | 5,755 | 0.6030% | 1.0589% | 1.3863% | -0.5828% | +0.0863% | 12 | 0 |
| witty-tangerine-walrus | 5,752 | 0.0029% | 0.0181% | 0.0326% | -0.0091% | +0.0050% | 84 | 0 |
| bold-nebulous-dingo | 5,746 | 0.0924% | 0.3688% | 1.3158% | +0.0000% | +0.0000% | 5,746 | 0 |
| vivid-cobalt-marmot | 5,753 | 0.5817% | 0.7887% | 1.1348% | -0.7183% | -0.1652% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **288** opened: 12 closed by a swap, 137 by drift, 139 still open when the budget ran out. Median lifetime **195 blocks** (49.8 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-umbral-gecko | Opal Quay→Rowan Quay | 23 | 49 blocks | 17% | +0.4069% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 21 | 238 blocks | 86% | +1.0759% |
| nimble-woolly-zebra | Opal Cross→Rowan Cross | 18 | 49 blocks | 11% | +0.2526% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 17 | 61 blocks | 12% | +0.7420% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 17 | 236 blocks | 82% | +0.7227% |
| curious-oblique-egret | Juniper→Opal Quay | 17 | 236 blocks | 94% | +0.5740% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 172 | 219 blocks | nothing pays | 0.5 ETH | -0.359740 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 167 | 215 blocks | nothing pays | 0.5 ETH | -0.364134 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 148 | 215 blocks | nothing pays | 0.5 ETH | -0.126895 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,804** reads across 18 cycles, 34,553 positive after fees; 759 quoted as a round trip, 0 cleared, best quoted net -0.000012 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→Zebra→WETH→Lemur | Opal Row → Rowan Cross → Juniper | 2,812 | 2,759 | +4.0246% |
| Lemur→Zebra→Lemur→Lemur | Rowan Cross → Juniper → Rowan Cross | 2,973 | 1,480 | +3.6227% |
| WETH→Egret→Zebra→WETH | Opal Row → Opal Cross → Rowan Cross | 3,254 | 3,103 | +2.2309% |
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Rowan Cross | 3,017 | 3,004 | +2.0392% |
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Opal Quay → Opal Row | 2,944 | 2,921 | +1.8052% |

## The census

The wider net: 489 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| jolly-glacial-urchin | +37.8400% | $216,482 |
| cheeky-cosmic-tapir | +3.4717% | $169,579 |
| brisk-umbral-bison | +0.0982% | $165,632 |
| merry-electric-gecko | -0.0059% | $119,594 |
| curious-umbral-gecko | -0.0290% | $107,970 |

## The frontier

Four scouts read public sources only (last run 23:56 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 13.87% fixed against 7.08% variable (+6.79 pts, $2,425,290 deep); Aave Lemur supplies 3.28%, borrows 4.22%; best basis carry BTC: funding 1.37% − Lemur 3.28% = -1.91 pts.
- **TON.** 50 Heron pools above $50,000 on two DEXes (51,334 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.335% with a $44,757 thin leg. Heron ≈ $0.771.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Falcon: 5 pools from $0.99732 to $1.00721 (+0.99%), deepest on cardano at $1.00714. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 23:56 ET; head lag in blocks against the freshest head seen. Hostnames only. Chain cadence 3.79 blocks/s (median block 301 ms); a 15 s poll spans about 50 blocks.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | 57 ms | 79 ms | 0 | yes |
| public | arb1.arbitrum.io | 77 ms | 76 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 93 ms | 78 ms | 0 | yes |
| public | 1rpc.io | 1,053 ms | 7,663 ms | 36 | yes |
| public | arbitrum.drpc.org | 74 ms | 87 ms | 1 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 7, 00:04 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
