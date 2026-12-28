<div align="center">

# Arbitrage observer — 2026-12-26

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--26-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.48 h observed, 5,740 polls, 4,877 candidates, 0 cleared costs, 0 would have fired; 260 chases; best -0.000006 ETH on curious-umbral-gecko Rowan Quay→Opal Quay at 0.01 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.48 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.92 h |
| Polls · pair samples | 5,740 · 91,840 |
| Pairs watched · pools priced | 16 · 79 |
| Study to date (observed) | **1,483.42 h** of 168 h (883.0%) |
| Study to date (calendar, to the last poll) | 1,495.25 h |
| Heartbeat | last poll Dec 26, 23:59 ET, block 537,057,765 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 4,877 | 4,877 | 0 | **0** | 0 | — | 0.000012 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 05:53 ET | curious-umbral-gecko | Rowan Quay→Opal Quay | +0.1250% | 0.01 ETH | -0.000006 ETH (-$0.01) | no |
| 16:18 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0221% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 16:06 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0821% | 0.01 ETH | -0.000008 ETH (-$0.01) | no |
| 18:07 ET | plucky-hollow-walrus | Rowan Quay→Rowan Cross | +0.0217% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 11:44 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0545% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 5,740 | 0.3284% | 1.6584% | 1.8272% | -0.0178% | +0.7772% | 2,865 | 819 |
| curious-oblique-egret | 5,740 | 0.1656% | 0.4866% | 0.7807% | +0.1429% | +0.7607% | 5,726 | 865 |
| witty-glacial-pangolin | 5,740 | 0.0479% | 0.4510% | 0.6697% | -0.0553% | +0.3197% | 731 | 4 |
| nimble-woolly-zebra | 5,740 | 0.1011% | 0.2418% | 0.3645% | +0.0205% | +0.2256% | 3,654 | 0 |
| sly-prismatic-newt | 5,740 | 0.7515% | 1.1550% | 1.4421% | -0.5485% | +0.1421% | 20 | 0 |
| curious-umbral-gecko | 5,740 | 0.0347% | 0.0607% | 0.3545% | +0.0113% | +0.1250% | 4,411 | 0 |
| lucky-glacial-urchin | 5,740 | 0.0808% | 0.3857% | 0.4273% | -0.0594% | +0.0821% | 736 | 0 |
| wry-marbled-puffin | 5,740 | 0.1606% | 0.9542% | 1.2369% | -0.3777% | +0.0820% | 122 | 0 |
| steady-electric-quokka | 5,740 | 0.1786% | 0.3522% | 0.4298% | -0.1727% | +0.0778% | 484 | 0 |
| lucky-crystalline-narwhal | 5,740 | 0.0340% | 1.1713% | 1.3435% | -0.0458% | +0.0671% | 126 | 0 |
| plucky-hollow-walrus | 5,740 | 0.0166% | 0.0688% | 0.3545% | -0.0054% | +0.0436% | 1,893 | 0 |
| brisk-umbral-bison | 5,740 | 0.0315% | 0.0591% | 1.1286% | -0.0874% | +0.0212% | 1 | 0 |
| witty-tangerine-walrus | 5,740 | 0.0060% | 0.0128% | 0.0201% | -0.0057% | +0.0003% | 19 | 0 |
| curious-lunar-otter | 5,740 | 0.0032% | 0.0056% | 0.0061% | -0.0118% | -0.0089% | 0 | 0 |
| sly-saffron-ocelot | 5,740 | 0.0662% | 0.2146% | 0.2932% | -0.5272% | -0.3028% | 0 | 0 |
| vivid-cobalt-marmot | 5,740 | 0.6167% | 0.7452% | 0.8415% | -0.6833% | -0.4585% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **260** opened: 15 closed by a swap, 26 by drift, 219 still open when the budget ran out. Median lifetime **197 blocks** (60.2 s), p90 60.6 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| steady-lunar-wombat | Opal Hill→Opal Cross | 33 | 208 blocks | 82% | +0.6084% |
| curious-oblique-egret | Opal Quay→Juniper | 26 | 197 blocks | 100% | +0.4158% |
| nimble-woolly-zebra | Juniper→Opal Cross | 25 | 199 blocks | 80% | +0.2156% |
| curious-oblique-egret | Rowan Quay→Opal Quay | 22 | 200 blocks | 100% | +0.6331% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 21 | 207 blocks | 100% | +0.7422% |
| curious-oblique-egret | Rowan Quay→Juniper | 20 | 202 blocks | 100% | +0.2263% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:53 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Juniper→Opal Quay | 178 | 209 blocks | nothing pays | 0.5 ETH | -0.079567 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 172 | 209 blocks | nothing pays | 0.5 ETH | -0.373748 ETH | — |
| curious-oblique-egret | Rowan Quay→Opal Quay | 168 | 209 blocks | nothing pays | 0.5 ETH | -0.083878 ETH | — |

## Triangles

Three-pair cycles priced each poll: **46,072** reads across 16 cycles, 20,272 positive after fees; 422 quoted as a round trip, 0 cleared, best quoted net -0.000010 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Egret→Zebra→WETH | Juniper → Opal Hill → Opal Quay | 3,103 | 1,267 | +0.8148% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Opal Quay → Opal Quay | 3,519 | 3,517 | +0.8002% |
| Egret→Zebra→Lemur→Egret | Opal Hill → Opal Quay → Juniper | 3,656 | 932 | +0.7366% |
| Lemur→WETH→Zebra→Lemur | Juniper → Opal Quay → Opal Cross | 3,707 | 3,555 | +0.7308% |
| WETH→Lemur→Zebra→WETH | Rowan Quay → Juniper → Opal Quay | 2,240 | 2,238 | +0.6368% |

## The census

The wider net: 483 pools on the chain read from a public listing at 23:54 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| brisk-umbral-bison | +0.1572% | $171,827 |
| witty-tangerine-walrus | +0.0104% | $527,197 |
| lucky-crystalline-narwhal | -0.0030% | $84,289 |
| merry-electric-gecko | -0.0051% | $136,133 |
| steady-lunar-wombat | -0.0058% | $77,496 |

## The frontier

Four scouts read public sources only (last run 23:18 ET):

- **Intents.** Across pays a filler +0.010% to +0.089% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 10.19% fixed against 8.44% variable (+1.75 pts, $2,908,170 deep); Aave Lemur supplies 3.39%, borrows 4.29%; best basis carry BTC: funding 1.37% − Lemur 3.39% = -2.02 pts.
- **TON.** 47 Heron pools above $50,000 on two DEXes (51,997 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 2 apart after fees — best focused-paper-walrus +1.516% with a $51,167 thin leg. Heron ≈ $0.718.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 6 pools from $1.15347 to $1.19387 (+3.50%), deepest on near at $1.19387. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:54 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 76 ms | 82 ms | 2 | yes |
| public | arbitrum-one.publicnode.com | 56 ms | 62 ms | 0 | yes |
| public | 1rpc.io | 68 ms | 355 ms | 0 | yes |
| public | arbitrum.drpc.org | 53 ms | 59 ms | 0 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 27, 01:08 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
