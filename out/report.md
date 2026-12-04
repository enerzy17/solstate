# Solana Ecosystem State Report

Generated **2026-12-04T06:51:19Z** in 16.4s across 17 HTTP calls.

> **Status:** 3 warning-level anomalies. Data completeness 92.9% (13/14 probes returned data). History depth: 85 prior runs.

## Anomalies

- [WARNING] **dex_protocols_tracked** (statistical) - dex_protocols_tracked is 5.4 robust deviations from its 85-point median of 142, a 5.6% move.
- [WARNING] **dex_volume_change_24h_pct** (statistical) - dex_volume_change_24h_pct is 4.1 robust deviations from its 85-point median of 1.41, a 4310.6% move.
- [WARNING] **sol_volume_24h_usd** (statistical) - sol_volume_24h_usd is 8.3 robust deviations from its 85-point median of 2.554e+09, a 258.8% move.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,104 |
| Epoch progress | 81.34% |
| Epoch time remaining (est.) | 8h 57m |
| Absolute slot | 477,279,404 |
| Block height | 455,290,106 |
| TPS (all) | 1,850.18 |
| TPS (non-vote) | 1,850.18 |
| TPS (30-sample mean) | 1,595.03 |
| Slot time | 214.30 ms |
| Block lag vs wall clock | 0s |
| Lifetime transactions | 569,617,931,731 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 639 |
| Delinquent | 34 |
| Delinquent share of stake | 0.09% |
| Total active stake | 422.59M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 24.93% |
| Stake in top 20 | 36.14% |
| Stake in top 50 | 56.69% |
| Median commission | 5.00% |
| Validators at 0% commission | 212 |
| Validators at 100% commission | 62 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `HEL1USMZKAL2...` | 16.79M | 3.97% | 0.00% |
| 2 | `Fd7btgySsrju...` | 16.32M | 3.86% | 7.00% |
| 3 | `DRpbCBMxVnDK...` | 11.61M | 2.75% | 0.00% |
| 4 | `E1r4Psq84tHf...` | 10.15M | 2.40% | 0.00% |
| 5 | `7jtWrBuj9k2E...` | 9.94M | 2.35% | 10.00% |
| 6 | `JUPiTERkf97e...` | 9.62M | 2.28% | 5.00% |
| 7 | `C8Bey3LKVJHV...` | 9.13M | 2.16% | 7.00% |
| 8 | `EvnRmnMrd69k...` | 8.08M | 1.91% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.95M | 1.64% | 0.00% |
| 10 | `9eGrDohdNTAo...` | 6.75M | 1.60% | 5.00% |
| 11 | `5pPRHniefFjk...` | 6.29M | 1.49% | 5.00% |
| 12 | `5Cchr1XGEg7d...` | 5.98M | 1.42% | 10.00% |
| 13 | `GnC339vkyXRm...` | 4.85M | 1.15% | 7.00% |
| 14 | `9rkJMARqK6VB...` | 4.71M | 1.12% | 8.00% |
| 15 | `9jxgosAfHgHz...` | 4.48M | 1.06% | 100.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `FGiEdzde7Fco...` | 129.23K | 476,394,437 |
| `6aZKWEQ4SQtT...` | 88.81K | 0 |
| `BbCQMWnfxo4e...` | 35.47K | 474,335,999 |
| `ssx2rHZNVy6J...` | 34.68K | 475,199,999 |
| `2bpfa8JbFfZU...` | 30.08K | 477,082,431 |
| `PAD9aPiKJGcb...` | 24.47K | 475,213,698 |
| `5P35CJVKU15R...` | 24.00K | 477,077,995 |
| `GZ4U21pYmFkC...` | 3.09K | 473,903,999 |
| `4W3jdXyqhLCj...` | 664.45 | 476,055,053 |
| `CVgwMrWo9chK...` | 490.77 | 477,001,832 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $67.83 |
| SOL 24h | 0.11% |
| SOL 7d | -7.12% |
| SOL 30d | -26.79% |
| Market cap | $40.26B |
| Spot volume 24h | $9.16B |
| Circulating supply | 592.95M SOL |
| Circulating share | 92.84% |
| DeFi TVL | $4.40B |
| TVL 24h | -4.68% |
| TVL 7d | -4.88% |
| Stablecoin supply | $11.62B |
| DEX volume 24h | $1.89B |
| DEX volume 7d | $7.85B |
| Chain fees 24h (REV proxy) | $10.56M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0676, SIMD-0511, SIMD-0674, SIMD-0741, SIMD-0645, SIMD-0743, SIMD-0742, SIMD-0579, SIMD-0506, SIMD-0706

## Ecosystem news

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
- [Release v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0)
- [Release v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0)
- [Withdraw SIMD-0506 (#738)](https://github.com/solana-foundation/solana-improvement-documents/commit/1536c3eceda1779de191453246f939e53d8d7c94)
- [100M CUs Pt2 (#698)](https://github.com/solana-foundation/solana-improvement-documents/commit/e4d2b0e1c035385a65a96b3875e5b92af5df868e)
- [SIMD-0706: Reject unknown syscalls and `sol_alloc_free_` (#706)](https://github.com/solana-foundation/solana-improvement-documents/commit/44a4406237de1597ce56c1d106161dda950cbc68)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
