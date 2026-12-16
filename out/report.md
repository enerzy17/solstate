# Solana Ecosystem State Report

Generated **2026-12-16T18:58:53Z** in 18.8s across 17 HTTP calls.

> **Status:** 6 warning-level anomalies. Data completeness 92.9% (13/14 probes returned data). History depth: 64 prior runs.

## Anomalies

- [WARNING] **slot_time_ms** (statistical) - slot_time_ms is 4.2 robust deviations from its 64-point median of 214.7, a 5.4% move.
- [WARNING] **sol_ath_change_pct** (statistical) - sol_ath_change_pct is 3.9 robust deviations from its 64-point median of -76.11, a 7.2% move.
- [WARNING] **sol_fdv_usd** (statistical) - sol_fdv_usd is 3.8 robust deviations from its 64-point median of 4.469e+10, a 22.8% move.
- [WARNING] **sol_market_cap_usd** (statistical) - sol_market_cap_usd is 3.8 robust deviations from its 64-point median of 4.147e+10, a 22.5% move.
- [WARNING] **sol_price_usd** (statistical) - sol_price_usd is 3.9 robust deviations from its 64-point median of 70.06, a 23.0% move.
- [WARNING] **tvl_usd** (statistical) - tvl_usd is 3.8 robust deviations from its 64-point median of 4.554e+09, a 16.8% move.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,116 |
| Epoch progress | 46.38% |
| Epoch time remaining (est.) | 25h 44m |
| Absolute slot | 482,312,358 |
| Block height | 460,314,752 |
| TPS (all) | 1,795.10 |
| TPS (non-vote) | 1,795.10 |
| TPS (30-sample mean) | 2,147.89 |
| Slot time | 226.40 ms |
| Block lag vs wall clock | 1s |
| Lifetime transactions | 571,496,242,402 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 636 |
| Delinquent | 46 |
| Delinquent share of stake | 0.03% |
| Total active stake | 415.90M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 24.95% |
| Stake in top 20 | 35.58% |
| Stake in top 50 | 56.39% |
| Median commission | 5.00% |
| Validators at 0% commission | 204 |
| Validators at 100% commission | 63 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `AgasPtDaFpC1...` | 16.50M | 3.97% | 7.00% |
| 2 | `HEL1USMZKAL2...` | 16.38M | 3.94% | 0.00% |
| 3 | `DRpbCBMxVnDK...` | 11.06M | 2.66% | 0.00% |
| 4 | `7jtWrBuj9k2E...` | 10.35M | 2.49% | 10.00% |
| 5 | `E1r4Psq84tHf...` | 9.98M | 2.40% | 0.00% |
| 6 | `E8fRwe9kbkZL...` | 9.15M | 2.20% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.90M | 2.14% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 8.06M | 1.94% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.92M | 1.66% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.47M | 1.56% | 5.00% |
| 11 | `5Cchr1XGEg7d...` | 6.17M | 1.48% | 10.00% |
| 12 | `Fc6NNdS2j3Em...` | 4.55M | 1.09% | 5.00% |
| 13 | `9jxgosAfHgHz...` | 4.48M | 1.08% | 100.00% |
| 14 | `9rkJMARqK6VB...` | 4.36M | 1.05% | 8.00% |
| 15 | `GnC339vkyXRm...` | 4.22M | 1.02% | 7.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `AWZhUiQjrjtx...` | 88.86K | 481,679,999 |
| `PAD9aPiKJGcb...` | 22.12K | 475,213,698 |
| `7pR7t5axFfkg...` | 12.56K | 481,068,629 |
| `BULKzVM41WAy...` | 5.25K | 479,290,266 |
| `Mwz8VgAEnPtf...` | 3.28K | 479,039,127 |
| `7Nn8qBJey7vX...` | 2.85K | 480,383,999 |
| `GZ4U21pYmFkC...` | 2.47K | 473,903,999 |
| `nodeEgRVkbYL...` | 1.53K | 477,545,723 |
| `FsEq1UFSucxy...` | 1.52K | 478,655,999 |
| `ADSwEkycEaUa...` | 905.03 | 315,605,349 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $53.93 |
| SOL 24h | -3.18% |
| SOL 7d | -12.90% |
| SOL 30d | -24.23% |
| Market cap | $32.12B |
| Spot volume 24h | $2.16B |
| Circulating supply | 595.60M SOL |
| Circulating share | 93.15% |
| DeFi TVL | $3.79B |
| TVL 24h | -2.87% |
| TVL 7d | -8.64% |
| Stablecoin supply | $12.68B |
| DEX volume 24h | $1.07B |
| DEX volume 7d | $6.92B |
| Chain fees 24h (REV proxy) | $5.86M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0701, SIMD-0676, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506

## Ecosystem news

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
- [SIMD-0579: Keccak-p1600 syscall (#579)](https://github.com/solana-foundation/solana-improvement-documents/commit/7a56bc9241056930caa2312bf0c8790a6799bccf)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
