<div align="center">

# Arbitrage observer — 2026-12-08

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--12--08-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 24.33 h observed, 5,755 polls, 6,195 candidates, 0 cleared costs, 0 would have fired; 287 chases; best -0.000007 ETH on plucky-hollow-walrus Juniper→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **24.33 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 24.00 h |
| Polls · pair samples | 5,755 · 97,835 |
| Pairs watched · pools priced | 17 · 81 |
| Study to date (observed) | **1,056.17 h** of 168 h (628.7%) |
| Study to date (calendar, to the last poll) | 1,063.25 h |
| Heartbeat | last poll Dec 8, 23:59 ET, block 531,627,233 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 6,195 | 6,195 | 0 | **0** | 3 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 15:21 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0419% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 09:02 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0414% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 00:47 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0414% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 08:42 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0411% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |
| 00:49 ET | plucky-hollow-walrus | Rowan Quay→Juniper | +0.0402% | 0.05 ETH | -0.000007 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| witty-glacial-pangolin | 5,755 | 0.3314% | 1.1790% | 1.8083% | +0.0333% | +1.4583% | 3,453 | 1,278 |
| steady-lunar-wombat | 5,755 | 0.7587% | 2.0344% | 2.3548% | +0.0508% | +1.3048% | 3,552 | 1,868 |
| curious-oblique-egret | 5,755 | 0.2237% | 0.5597% | 1.3374% | +0.1856% | +0.7654% | 5,668 | 1,558 |
| sly-prismatic-newt | 5,755 | 0.1831% | 1.2375% | 1.7102% | -0.1790% | +0.6602% | 705 | 126 |
| nimble-woolly-zebra | 5,755 | 0.1002% | 0.2238% | 0.3363% | +0.0168% | +0.2643% | 3,641 | 0 |
| curious-umbral-gecko | 5,755 | 0.0588% | 0.1305% | 1.0528% | +0.0376% | +0.2480% | 5,218 | 0 |
| wry-marbled-puffin | 5,755 | 0.4447% | 1.1158% | 1.4600% | -0.5449% | +0.1624% | 143 | 0 |
| plucky-hollow-walrus | 5,755 | 0.0249% | 0.0858% | 1.0602% | -0.0012% | +0.1323% | 2,689 | 0 |
| lucky-glacial-urchin | 5,755 | 0.0585% | 0.3106% | 0.4466% | -0.0607% | +0.0573% | 388 | 0 |
| lucky-crystalline-narwhal | 5,755 | 0.0269% | 1.1307% | 1.3237% | -0.0485% | +0.0488% | 107 | 0 |
| steady-electric-quokka | 5,755 | 0.1096% | 0.2601% | 0.3658% | -0.2386% | +0.0158% | 664 | 0 |
| brisk-umbral-bison | 5,755 | 0.0281% | 0.3538% | 0.4446% | -0.0823% | +0.0019% | 4 | 0 |
| bold-nebulous-dingo | 5,755 | 0.0717% | 0.2861% | 0.6531% | +0.0000% | +0.0000% | 5,755 | 0 |
| witty-tangerine-walrus | 5,755 | 0.0019% | 0.0105% | 0.0202% | -0.0086% | -0.0012% | 0 | 0 |
| curious-lunar-otter | 5,755 | 0.0043% | 0.0073% | 0.0082% | -0.0107% | -0.0068% | 0 | 0 |
| sly-saffron-ocelot | 5,755 | 0.1178% | 0.2892% | 0.5721% | -0.4738% | -0.0179% | 0 | 0 |
| vivid-cobalt-marmot | 5,755 | 0.5651% | 0.7735% | 0.8526% | -0.7349% | -0.4474% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **287** opened: 28 closed by a swap, 59 by drift, 200 still open when the budget ran out. Median lifetime **206 blocks** (60.1 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 28 | 212 blocks | 100% | +0.7912% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 28 | 218 blocks | 96% | +1.0835% |
| curious-umbral-gecko | Juniper→Rowan Quay | 26 | 182 blocks | 54% | +1.7841% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 21 | 216 blocks | 95% | +0.6180% |
| curious-umbral-gecko | Rowan Quay→Opal Quay | 19 | 112 blocks | 37% | +0.1465% |
| curious-umbral-gecko | Rowan Quay→Juniper | 19 | 154 blocks | 37% | +0.1786% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (144 runs this day; the last at 23:50 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Juniper | 174 | 231 blocks | nothing pays | 0.5 ETH | -0.359643 ETH | — |
| curious-oblique-egret | Opal Quay→Rowan Quay | 169 | 228 blocks | nothing pays | 0.5 ETH | -0.360668 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 143 | 234 blocks | nothing pays | 0.5 ETH | -0.326799 ETH | — |

## Triangles

Three-pair cycles priced each poll: **51,795** reads across 18 cycles, 33,976 positive after fees; 539 quoted as a round trip, 0 cleared, best quoted net -0.000016 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| Lemur→WETH→Zebra→Lemur | Rowan Quay → Juniper → Opal Row | 3,003 | 2,889 | +1.4959% |
| Lemur→Lemur→Zebra→Lemur | Opal Cross → Juniper → Opal Row | 2,593 | 1,433 | +1.4651% |
| Lemur→Zebra→WETH→Lemur | Opal Row → Juniper → Rowan Quay | 2,752 | 2,666 | +1.3259% |
| Lemur→Zebra→Lemur→Lemur | Opal Row → Opal Quay → Opal Cross | 3,162 | 2,031 | +1.2813% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Rowan Quay | 3,508 | 3,499 | +0.7691% |

## The census

The wider net: 486 pools on the chain read from a public listing at 23:41 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| steady-peculiar-capybara | +49.2257% | $77,949 |
| sly-lunar-tapir | +29.9902% | $377,041 |
| frisky-nebulous-jackal | +16.2949% | $195,460 |
| cheeky-tangerine-urchin | +14.5400% | $198,508 |
| jolly-glacial-urchin | +14.5400% | $88,135 |

## The frontier

Four scouts read public sources only (last run 23:05 ET):

- **Intents.** Across pays a filler +0.010% to +0.092% per fill on the five corridors, settling in 1–900 s; OpalX has 6 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 11.92% fixed against 7.23% variable (+4.69 pts, $2,871,526 deep); Aave Lemur supplies 3.30%, borrows 4.23%; best basis carry Falcon: funding 1.37% − Lemur 3.30% = -1.93 pts.
- **TON.** 48 Heron pools above $50,000 on two DEXes (51,428 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +4.616% with a $43,424 thin leg. Heron ≈ $0.748.
- **Tokenised treasuries.** 4 of 8 tokenised treasuries have pools above $25,000; widest dispersion wUSDM: 2 pools from $1.05836 to $1.07953 (+2.00%), deepest on eth at $1.07953. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

No wire probe ran this day (it runs nightly at 23:55 ET).

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 10, 01:06 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
