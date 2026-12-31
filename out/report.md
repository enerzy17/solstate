# Solana Ecosystem State Report

Generated **2026-12-31T17:56:52Z** in 19.6s across 17 HTTP calls.

> **Status:** No anomalies above threshold. Data completeness 92.9% (13/14 probes returned data). History depth: 77 prior runs.

## Anomalies

- [INFO] **tps** (rule) - TPS 3267 is 81% above the trailing median of 1804.

## Network performance

| Metric | Value |
| --- | --- |
| Health | ok |
| Epoch | 1,130 |
| Epoch progress | 28.87% |
| Epoch time remaining (est.) | 34h 8m |
| Absolute slot | 488,284,718 |
| Block height | 466,283,314 |
| TPS (all) | 3,267.23 |
| TPS (non-vote) | 3,267.23 |
| TPS (30-sample mean) | 2,900.08 |
| Slot time | 218.20 ms |
| Block lag vs wall clock | 0s |
| Lifetime transactions | 573,885,899,522 |

## Validators

| Metric | Value |
| --- | --- |
| Active | 637 |
| Delinquent | 56 |
| Delinquent share of stake | 0.03% |
| Total active stake | 416.53M SOL |
| Nakamoto coefficient | 18 |
| Stake in top 10 | 25.26% |
| Stake in top 20 | 36.18% |
| Stake in top 50 | 56.67% |
| Median commission | 5.00% |
| Validators at 0% commission | 206 |
| Validators at 100% commission | 64 |

### Largest validators by active stake

| # | Node | Stake (SOL) | Share | Commission |
| --- | --- | --- | --- | --- |
| 1 | `AgasPtDaFpC1...` | 17.30M | 4.15% | 7.00% |
| 2 | `HEL1USMZKAL2...` | 16.16M | 3.88% | 0.00% |
| 3 | `DRpbCBMxVnDK...` | 11.53M | 2.77% | 0.00% |
| 4 | `7jtWrBuj9k2E...` | 10.44M | 2.51% | 10.00% |
| 5 | `E1r4Psq84tHf...` | 9.89M | 2.38% | 0.00% |
| 6 | `E8fRwe9kbkZL...` | 9.21M | 2.21% | 7.00% |
| 7 | `JUPiTERkf97e...` | 8.91M | 2.14% | 5.00% |
| 8 | `EverP5wPy5vU...` | 8.20M | 1.97% | 7.00% |
| 9 | `Awes4Tr6TX8J...` | 6.96M | 1.67% | 0.00% |
| 10 | `5pPRHniefFjk...` | 6.61M | 1.59% | 5.00% |
| 11 | `5Cchr1XGEg7d...` | 6.34M | 1.52% | 10.00% |
| 12 | `9eGrDohdNTAo...` | 5.05M | 1.21% | 5.00% |
| 13 | `Fc6NNdS2j3Em...` | 4.89M | 1.18% | 5.00% |
| 14 | `9jxgosAfHgHz...` | 4.48M | 1.07% | 100.00% |
| 15 | `9rkJMARqK6VB...` | 4.43M | 1.06% | 8.00% |

### Largest delinquent validators

| Node | Stake (SOL) | Last vote |
| --- | --- | --- |
| `kyzzzgRymGpe...` | 68.46K | 487,567,327 |
| `BSGMRbK97Dcg...` | 23.34K | 487,828,588 |
| `PAD9aPiKJGcb...` | 21.96K | 475,213,698 |
| `BULKzVM41WAy...` | 5.41K | 487,295,999 |
| `DBkAJzmQRtif...` | 4.10K | 488,166,856 |
| `6XJ4aKjsKQsT...` | 3.70K | 483,415,948 |
| `Mwz8VgAEnPtf...` | 3.25K | 479,039,127 |
| `Xoir1BnQX9Tb...` | 2.19K | 487,295,999 |
| `7Nn8qBJey7vX...` | 1.80K | 480,383,999 |
| `8NpDWRcKHkBj...` | 1.44K | 484,255,508 |

## Economic indicators

| Metric | Value |
| --- | --- |
| SOL price | $59.23 |
| SOL 24h | 0.45% |
| SOL 7d | -3.66% |
| SOL 30d | -19.12% |
| Market cap | $35.36B |
| Spot volume 24h | $3.33B |
| Circulating supply | 596.91M SOL |
| Circulating share | 93.23% |
| DeFi TVL | $4.09B |
| TVL 24h | 0.38% |
| TVL 7d | 1.83% |
| Stablecoin supply | $12.14B |
| DEX volume 24h | $1.25B |
| DEX volume 7d | $7.97B |
| Chain fees 24h (REV proxy) | $6.16M |

_REV basis: DeFiLlama chain fees (24h). Proxy, not an official REV series._

## Upgrades and proposals

- **Alpenglow** - Consensus replacement (Votor + Rotor) targeting ~150ms finality, retiring the current TowerBFT vote-by-transaction design.
- **SIMD-0525** - Referenced in the brief as an upcoming change; tracked live from the solana-improvement-documents repository feed.
- **Firedancer** - Independent validator client from Jump; matters for client diversity and therefore for liveness risk.

SIMDs referenced in the last feed window: SIMD-0005, SIMD-0504, SIMD-0676, SIMD-0701, SIMD-0772, SIMD-0759, SIMD-0674, SIMD-0723, SIMD-0602, SIMD-0242, SIMD-0326, SIMD-0558, SIMD-0511

## Ecosystem news

- [Release v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1)
- [Release v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2)
- [Clarify v5 commission selection in SIMD-0676 (#790)](https://github.com/solana-foundation/solana-improvement-documents/commit/eeeeb966deb9169b19a81cb03368b981b8d1cb31)
- [SIMD 0772: Post Quantum Consensus Safety (#772)](https://github.com/solana-foundation/solana-improvement-documents/commit/22a89cbdb526db9f08ec05e5cc3f813ade5e5568)
- [SIMD-0674: Validator Location Registration (#674)](https://github.com/solana-foundation/solana-improvement-documents/commit/2a456ae23ad34c6e5855b9548a8646a3af6ea822)
- [Release v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0)
- [SIMD-0723: Remove Durable Nonces (#723)](https://github.com/solana-foundation/solana-improvement-documents/commit/5000a473311a39a67fca8f40427b2b9c5d3ef328)
- [Amend SIMD-0326: define BLS signer indices (#727)](https://github.com/solana-foundation/solana-improvement-documents/commit/a435124815635364ed9ee91cafc79663afa9c9d1)
- [Correct the SIMD-0558 leader lookup reference in SIMD-0676 (#777)](https://github.com/solana-foundation/solana-improvement-documents/commit/570f1a5888618dffec3ff32f63a70cfb4706fbc3)
- [Amend SIMD-0676 to omit historical vote and root slots (#768)](https://github.com/solana-foundation/solana-improvement-documents/commit/4197d41dd8c1b208cdcedf227f5db884e097d567)
- [amend 558: support multiple leaders (#767)](https://github.com/solana-foundation/solana-improvement-documents/commit/a00e2e24029c81a2383fc142fb374971e25886be)
- [SIMD-0759: Typed Transaction Signers (#759)](https://github.com/solana-foundation/solana-improvement-documents/commit/74c50984158b8fd7271cd4af95e274aa9b0e96e7)
- [Release v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0)
- [Amend SIMD-0701: remove epoch-keyed fields (#766)](https://github.com/solana-foundation/solana-improvement-documents/commit/57104715aeb8cccb499fe70890acb5722bf25614)
- [VoteStateV5: clarifications on when deserialization must fail (#746)](https://github.com/solana-foundation/solana-improvement-documents/commit/eff6ac985142f973b12d1e378d9e04ac52553abb)

## Not collected

Listing these explicitly is deliberate: a gap that is named is a gap a reader can reason about, and no number in this report is a guess standing in for one.

- **daily_active_addresses** - No key-free public endpoint. Available via Dune; enable with --dune-key.
- **tokenized_equity_volume** - Issuer-level breakdown (xStocks et al.) needs Dune or a vendor API.
- **mev_tips** - Jito tip data needs the Jito API; excluded to keep the run key-free.
- **ecosystem/https://solana.com/news/rss.xml** - probe failed: HTTP 429

---

Produced by solstate. Every figure above comes from a public endpoint that needs no API key. Source and freshness for each probe is in `report.json` under `collection.probes`.
