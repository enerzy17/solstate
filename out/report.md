# Solana Ecosystem State Report

Generated **2026-12-17T16:40:10Z** in 17.0s across 17 HTTP calls.

> **Status:** No anomalies above threshold. Data completeness 92.9% (13/14 probes returned data). History depth: 65 prior runs.

## Anomalies

- [INFO] **tps** (rule) - TPS 3015 is 84% above the trailing median of 1635.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,117 |
| Epoch progress | 30.52% |
| Epoch time remaining (est.) | 33h 21m |
| Absolute slot | 482,675,845 |
| Block height | 460,677,784 |
| TPS (all) | 3,015.42 |
| TPS (non-vote) | 3,015.42 |
| TPS (30-sample mean) | 2,576.57 |
| Slot time | 214.30 ms |
| Block lag vs wall clock | 0s |
| Lifetime transactions | 571,636,129,692 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 639 |
| Delinquent | 44 |
| Delinquent share of stake | 0.01% |
| Total active stake | 413.13M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 25.14% |
| Stake in top 20 | 35.81% |
| Stake in top 50 | 56.29% |
| Median commission | 5.00% |
| Validators at 0% commission | 206 |
| Validators at 100% commission | 63 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `AgasPtDaFpC1...` | 16.52M | 4.00% | 7.00% |
| 2 | `HEL1USMZKAL2...` | 16.38M | 3.96% | 0.00% |
| 3 | `DRpbCBMxVnDK...` | 11.06M | 2.68% | 0.00% |
| 4 | `7jtWrBuj9k2E...` | 10.37M | 2.51% | 10.00% |
| 5 | `E1r4Psq84tHf...` | 9.98M | 2.42% | 0.00% |
| 6 | `E8fRwe9kbkZL...` | 9.15M | 2.22% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.91M | 2.16% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 8.07M | 1.95% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.93M | 1.68% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.50M | 1.57% | 5.00% |
| 11 | `5Cchr1XGEg7d...` | 6.18M | 1.50% | 10.00% |
| 12 | `Fc6NNdS2j3Em...` | 4.62M | 1.12% | 5.00% |
| 13 | `9jxgosAfHgHz...` | 4.48M | 1.08% | 100.00% |
| 14 | `9rkJMARqK6VB...` | 4.37M | 1.06% | 8.00% |
| 15 | `GnC339vkyXRm...` | 4.22M | 1.02% | 7.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `PAD9aPiKJGcb...` | 22.12K | 475,213,698 |
| `7pR7t5axFfkg...` | 12.56K | 481,068,629 |
| `Mwz8VgAEnPtf...` | 3.28K | 479,039,127 |
| `GZ4U21pYmFkC...` | 2.47K | 473,903,999 |
| `7Nn8qBJey7vX...` | 2.33K | 480,383,999 |
| `nodeEgRVkbYL...` | 1.53K | 477,545,723 |
| `FsEq1UFSucxy...` | 1.52K | 478,655,999 |
| `ADSwEkycEaUa...` | 905.03 | 315,605,349 |
| `4W3jdXyqhLCj...` | 663.70 | 476,055,053 |
| `2Df1aLCRYi3J...` | 525.52 | 478,653,331 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $57.35 |
| SOL 24h | 7.44% |
| SOL 7d | -2.87% |
| SOL 30d | -20.80% |
| Market cap | $34.15B |
| Spot volume 24h | $2.22B |
| Circulating supply | 595.65M SOL |
| Circulating share | 93.15% |
| DeFi TVL | $3.99B |
| TVL 24h | 3.38% |
| TVL 7d | -6.18% |
| Stablecoin supply | $12.74B |
| DEX volume 24h | $1.14B |
| DEX volume 7d | $6.74B |
| Chain fees 24h (REV proxy) | $6.02M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0759, SIMD-0701, SIMD-0676, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506

## Ecosystem news

- [SIMD-0759: Typed Transaction Signers (#759)](https://github.com/solana-foundation/solana-improvement-documents/commit/74c50984158b8fd7271cd4af95e274aa9b0e96e7)
- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1)
- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0)
- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614)
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb)
- [Release v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2)
- [SIMD-0676: On-Chain Epoch Stakes (#676)](https://github.com/solana-foundation/solana-improvement-documents/commit/1974773ff2279699b534e41934248c40a1413bfa)
- [rewards: Use live block commission collector (#700)](https://github.com/solana-foundation/solana-improvement-documents/commit/84d9b495da43121f6b140e7663e90006f0f15abb)
- [VoteStateV5: updates to break dependency on SIMD-0674 (#740)](https://github.com/solana-foundation/solana-improvement-documents/commit/9aff56d713f8599714ac091b660cd7c818872105)
- [SIMD-0741: Remove Transaction V0 (#741)](https://github.com/solana-foundation/solana-improvement-documents/commit/7ce5ed14a177a1473cb64e897404b98fd4081c4b)
- [SIMD-0645: SVM JIT intrinsics sol_multi3 (#645)](https://github.com/solana-foundation/solana-improvement-documents/commit/8ffed2dd3805c2e2f4809c499105bbdf93efbdcb)
- [SIMD-0743: Increase TxV1 Account Lock Limit to 128 (#743)](https://github.com/solana-foundation/solana-improvement-documents/commit/22864419d5cd57ba9bea0a004cc0aeda91cec489)
- [SIMD-0742: Increase TxV1 Size Limit to 8192 Bytes (#742)](https://github.com/solana-foundation/solana-improvement-documents/commit/40a236e2d6027d4ed2d9eadb44db47303671b708)
- [Release v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1)
- [Release v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
