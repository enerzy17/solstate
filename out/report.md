# Solana Ecosystem State Report

Generated **2026-12-05T01:02:15Z** in 19.2s across 17 HTTP calls.

> **Status:** 6 warning-level anomalies. Data completeness 92.9% (13/14 probes returned data). History depth: 83 prior runs.

## Anomalies

- [WARNING] **commission_zero_count** (statistical) - commission_zero_count is 3.7 robust deviations from its 83-point median of 220, a 5.0% move.
- [WARNING] **dex_protocols_tracked** (statistical) - dex_protocols_tracked is 5.4 robust deviations from its 83-point median of 142, a 5.6% move.
- [WARNING] **sol_change_24h_pct** (rule) - SOL price moved -18.6% in 24h, beyond the 12% band.
- [WARNING] **sol_volume_24h_usd** (statistical) - sol_volume_24h_usd is 6.0 robust deviations from its 83-point median of 2.668e+09, a 204.6% move.
- [WARNING] **tvl_change_24h_pct** (statistical) - tvl_change_24h_pct is 7.5 robust deviations from its 83-point median of -0.77, a 1809.1% move.
- [WARNING] **tvl_change_30d_pct** (statistical) - tvl_change_30d_pct is 4.4 robust deviations from its 83-point median of -18.85, a 42.6% move.
- [INFO] **tps** (rule) - TPS 3311 is 98% above the trailing median of 1676.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,105 |
| Epoch progress | 51.97% |
| Epoch time remaining (est.) | 23h 3m |
| Absolute slot | 477,584,490 |
| Block height | 455,594,806 |
| TPS (all) | 3,310.95 |
| TPS (non-vote) | 3,310.95 |
| TPS (30-sample mean) | 3,019.02 |
| Slot time | 217.40 ms |
| Block lag vs wall clock | 1s |
| Lifetime transactions | 569,763,816,404 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 639 |
| Delinquent | 34 |
| Delinquent share of stake | 0.07% |
| Total active stake | 420.38M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 24.68% |
| Stake in top 20 | 35.80% |
| Stake in top 50 | 56.46% |
| Median commission | 5.00% |
| Validators at 0% commission | 209 |
| Validators at 100% commission | 63 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `HEL1USMZKAL2...` | 16.53M | 3.93% | 0.00% |
| 2 | `Fd7btgySsrju...` | 15.96M | 3.80% | 7.00% |
| 3 | `DRpbCBMxVnDK...` | 11.62M | 2.76% | 0.00% |
| 4 | `E1r4Psq84tHf...` | 10.15M | 2.41% | 0.00% |
| 5 | `7jtWrBuj9k2E...` | 9.96M | 2.37% | 10.00% |
| 6 | `C8Bey3LKVJHV...` | 9.12M | 2.17% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.88M | 2.11% | 5.00% |
| 8 | `EvnRmnMrd69k...` | 8.08M | 1.92% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.95M | 1.65% | 0.00% |
| 10 | `9eGrDohdNTAo...` | 6.47M | 1.54% | 5.00% |
| 11 | `5pPRHniefFjk...` | 6.32M | 1.50% | 5.00% |
| 12 | `5Cchr1XGEg7d...` | 6.02M | 1.43% | 10.00% |
| 13 | `9rkJMARqK6VB...` | 4.72M | 1.12% | 8.00% |
| 14 | `9jxgosAfHgHz...` | 4.48M | 1.07% | 100.00% |
| 15 | `GnC339vkyXRm...` | 4.37M | 1.04% | 7.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `FGiEdzde7Fco...` | 129.23K | 476,394,437 |
| `nodeEgRVkbYL...` | 83.21K | 477,545,723 |
| `ssx2rHZNVy6J...` | 34.59K | 475,199,999 |
| `PAD9aPiKJGcb...` | 24.44K | 475,213,698 |
| `GZ4U21pYmFkC...` | 3.09K | 473,903,999 |
| `4W3jdXyqhLCj...` | 665.45 | 476,055,053 |
| `DBzsY3TC3PKr...` | 513.81 | 476,927,999 |
| `CVgwMrWo9chK...` | 490.77 | 477,001,832 |
| `EimgziyPcdpP...` | 305.37 | 475,793,801 |
| `MicoB9cA9R6j...` | 248.23 | 475,735,457 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $56.29 |
| SOL 24h | -18.58% |
| SOL 7d | -21.45% |
| SOL 30d | -41.19% |
| Market cap | $33.38B |
| Spot volume 24h | $8.13B |
| Circulating supply | 593.00M SOL |
| Circulating share | 92.84% |
| DeFi TVL | $3.94B |
| TVL 24h | -14.70% |
| TVL 7d | -14.89% |
| Stablecoin supply | $12.07B |
| DEX volume 24h | $2.20B |
| DEX volume 7d | $8.81B |
| Chain fees 24h (REV proxy) | $8.87M |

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
