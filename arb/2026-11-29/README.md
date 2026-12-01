<div align="center">

# Arbitrage observer — 2026-11-29

*The monitor-only DEX edge study on Arbitrum, one day read from its own logs, in costume.*

![Lane](https://img.shields.io/badge/Lane-arbitrage-d9a441?style=flat-square) ![Date](https://img.shields.io/badge/Date-2026--11--29-8a6a2a?style=flat-square) ![Mode](https://img.shields.io/badge/Mode-monitor%20only-334155?style=flat-square) ![Copy](https://img.shields.io/badge/Copy-public%2C%20costumed-64748b?style=flat-square)

</div>

> **The day in one line.** 18.52 h observed, 4,252 polls, 3,659 candidates, 0 cleared costs, 0 would have fired; 205 chases; best -0.000008 ETH on plucky-hollow-walrus Juniper→Rowan Quay at 0.05 ETH.

The study is monitor-only: it prices venues, quotes round trips with static calls and writes down what it saw. It holds no wallet and sends no transaction. Funding is decided by Christopher after the observed week, not by this page.

## Coverage and heartbeat

| Reading | Value |
|---|---|
| Observed today | **18.52 h** (distinct poll stamps; a gap over 2 h is not observed time) |
| First to last poll | 23.99 h |
| Polls · pair samples | 4,252 · 46,772 |
| Pairs watched · pools priced | 11 · 81 |
| Study to date (observed) | **829.30 h** of 168 h (493.6%) |
| Study to date (calendar, to the last poll) | 847.25 h |
| Heartbeat | last poll Nov 29, 23:59 ET, block 528,752,846 |

## Candidates

A candidate is a poll whose executable spread after pool fees reached the floor (0%); each is quoted as a round trip across the size ladder with gas at the live price. "Cleared" means a rung paid after gas; "would fire" means it also met the bot's threshold (0.3%).

| Candidates | Simulated | Cleared costs | Would have fired | Quote errors | Cleared net total | Gas, median |
|---:|---:|---:|---:|---:|---:|---:|
| 3,659 | 3,659 | 0 | **0** | 1 | — | 0.00001201 ETH |

**Best routes of the day** (the five highest net results):

| Time | Pair | Route | Net spread | Size | Net | Cleared |
|---|---|---|---:|---:|---:|:---:|
| 13:16 ET | plucky-hollow-walrus | Juniper→Rowan Quay | +0.0375% | 0.05 ETH | -0.000008 ETH (-$0.01) | no |
| 09:41 ET | curious-umbral-gecko | Rowan Quay→Juniper | +0.0623% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 17:55 ET | plucky-hollow-walrus | Rowan Cross→Juniper | +0.0498% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 00:07 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0808% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |
| 00:06 ET | lucky-glacial-urchin | Rowan Cross→Opal Cross | +0.0808% | 0.01 ETH | -0.000009 ETH (-$0.01) | no |

## Pairs

Spreads are gross between the cheapest and dearest venue each poll; "net" subtracts both pools' fees. Sorted by the widest net spread.

| Pair | Samples | Median | p95 | Max | Median net | Max net | ≥ floor | ≥ threshold |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| steady-lunar-wombat | 4,252 | 0.2882% | 1.8625% | 2.1490% | +0.0412% | +1.0990% | 2,212 | 941 |
| curious-oblique-egret | 4,252 | 0.0851% | 0.3192% | 1.2524% | +0.0615% | +0.6874% | 4,034 | 46 |
| nimble-woolly-zebra | 4,252 | 0.0934% | 0.2312% | 0.3774% | +0.0130% | +0.3027% | 2,470 | 4 |
| wry-marbled-puffin | 4,252 | 0.1926% | 1.0803% | 1.2990% | -0.2464% | +0.1990% | 146 | 0 |
| curious-umbral-gecko | 4,252 | 0.0314% | 0.0650% | 1.0292% | +0.0109% | +0.0998% | 3,204 | 0 |
| lucky-glacial-urchin | 4,252 | 0.0548% | 0.2875% | 0.4852% | -0.0615% | +0.0808% | 547 | 0 |
| plucky-hollow-walrus | 4,252 | 0.0225% | 0.0799% | 0.3020% | -0.0025% | +0.0524% | 1,878 | 0 |
| lucky-crystalline-narwhal | 4,252 | 0.0229% | 1.1579% | 1.3244% | -0.0397% | +0.0298% | 191 | 0 |
| witty-tangerine-walrus | 4,252 | 0.0021% | 0.0101% | 0.0133% | -0.0059% | -0.0011% | 0 | 0 |
| curious-lunar-otter | 4,252 | 0.0023% | 0.0056% | 0.0056% | -0.0127% | -0.0094% | 0 | 0 |
| brisk-umbral-bison | 4,252 | 0.0194% | 0.3092% | 0.4081% | -0.0880% | -0.0251% | 0 | 0 |

## Chases and lifetimes

A chase follows a dislocation block by block until a swap closes it, the prices drift back, or the 60-second budget runs out. **205** opened: 65 closed by a swap, 4 by drift, 136 still open when the budget ran out. Median lifetime **194 blocks** (60.2 s), p90 60.3 s; a lifetime that hits the budget is a lower bound.

| Pair | Route | Chases | Median life | Still open | Max net |
|---|---|---:|---:|---:|---:|
| nimble-woolly-zebra | Opal Cross→Juniper | 31 | 199 blocks | 74% | +0.2547% |
| nimble-woolly-zebra | Juniper→Opal Cross | 24 | 202 blocks | 58% | +0.2261% |
| curious-oblique-egret | Juniper→Opal Quay | 22 | 196 blocks | 68% | +0.3440% |
| steady-lunar-wombat | Opal Cross→Opal Hill | 21 | 202 blocks | 100% | +0.9236% |
| curious-oblique-egret | Opal Quay→Juniper | 17 | 204 blocks | 77% | +0.3334% |
| curious-oblique-egret | Opal Quay→Rowan Quay | 17 | 189 blocks | 71% | +0.6874% |

## Persistent routes

The routes that stay open longest, quoted at 0.5 to 10 ETH every ten minutes (109 runs this day; the last at 23:58 ET).

| Pair | Route | Chases | Median life | Pays to | Best size | Net at best | Zero crossing |
|---|---|---:|---:|---:|---:|---:|---:|
| curious-oblique-egret | Opal Quay→Rowan Quay | 173 | 188 blocks | nothing pays | 0.5 ETH | -0.343975 ETH | — |
| steady-lunar-wombat | Opal Hill→Opal Cross | 141 | 201 blocks | nothing pays | 0.5 ETH | -0.330926 ETH | — |
| curious-oblique-egret | Opal Quay→Juniper | 146 | 194 blocks | nothing pays | 0.5 ETH | -0.343982 ETH | — |

## Triangles

Three-pair cycles priced each poll: **17,008** reads across 8 cycles, 8,957 positive after fees; 495 quoted as a round trip, 0 cleared, best quoted net -0.000013 ETH.

| Cycle | Venues at its best read | Reads | Positive | Best net |
|---|---|---:|---:|---:|
| WETH→Lemur→Zebra→WETH | Juniper → Juniper → Opal Quay | 2,136 | 2,130 | +0.6364% |
| WETH→Zebra→Lemur→WETH | Opal Quay → Juniper → Juniper | 2,116 | 2,108 | +0.5100% |
| WETH→Lemur→Egret→WETH | Juniper → Opal Cross → Juniper | 2,021 | 1,737 | +0.3171% |
| WETH→Egret→Lemur→WETH | Juniper → Opal Cross → Juniper | 2,231 | 1,982 | +0.3093% |
| WETH→Lemur→Falcon→WETH | Opal Quay → Opal Row → Rowan Cross | 1,816 | 45 | +0.1767% |

## The census

The wider net: 500 pools on the chain read from a public listing at 23:09 ET; the pairs priced on two or more venues, best after fees first. Depth is the thinner leg.

| Pair | Net after fees | Thinner leg |
|---|---:|---:|
| curious-umbral-gecko | +0.2060% | $2,234,732 |
| curious-umbral-gecko | +0.1264% | $196,474 |
| witty-tangerine-walrus | +0.1130% | $857,597 |
| witty-glacial-pangolin | +0.0852% | $86,052 |
| merry-electric-gecko | -0.0044% | $464,690 |

## The frontier

Four scouts read public sources only (last run 23:33 ET):

- **Intents.** Across pays a filler +0.010% to +0.091% per fill on the five corridors, settling in 1–900 s; OpalX has 0 open orders on Arbitrum right now. A filler's edge is capital turned over quickly at a thin fee, not a spread.
- **Rates.** Pendle sUSDai 2027-02-25 pays 9.13% fixed against 6.87% variable (+2.26 pts, $3,621,022 deep); Aave Lemur supplies 4.41%, borrows 5.29%; best basis carry BTC: funding 1.37% − Lemur 4.41% = -3.04 pts.
- **TON.** 54 Heron pools above $50,000 on two DEXes (51,069 Slate and 52,340 Umber listed), 3 pairs priced on two or more venues, 3 apart after fees — best vivid-cobalt-tapir +2.445% with a $57,237 thin leg. Heron ≈ $0.973.
- **Tokenised treasuries.** 3 of 8 tokenised treasuries have pools above $25,000; widest dispersion Manatee: 3 pools from $1.14957 to $1.15999 (+0.91%), deepest on solana at $1.15999. Issuer NAV feeds are the next adapter; until then the deepest pool is the reference.

## The wire

Round trips from this machine at 00:55 ET; head lag in blocks against the freshest head seen. Hostnames only.

| Endpoint | Host | Round trip | Call | Head lag | OK |
|---|---|---:|---:|---:|:---:|
| configured | arb-mainnet.g.alchemy.com | — ms | — ms | — | no (exceeded maximum retry limit) |
| public | arb1.arbitrum.io | 76 ms | 71 ms | 4 | yes |
| public | arbitrum-one.publicnode.com | 68 ms | 78 ms | 2 | yes |
| public | 1rpc.io | 122 ms | 388 ms | 0 | yes |
| public | arbitrum.drpc.org | 73 ms | 91 ms | 2 | yes |

---

<sub>Costume: pairs and venues wear stage names (a house per exchange, a ward per fee tier); depths are scaled by a secret factor per pair. Counts, spreads, gas, hours and outcomes are the real study. Written Dec 1, 00:03 ET by the arbitrage lane's nightly report; the PDF beside it is rendered by this repository's workflow. Index: [https://drasticstatic.github.io/monitoring-outputs-thef-public/](https://drasticstatic.github.io/monitoring-outputs-thef-public/) · live dashboard: [https://drasticstatic.github.io/trading-bot-arbitrage-public/](https://drasticstatic.github.io/trading-bot-arbitrage-public/).</sub>
