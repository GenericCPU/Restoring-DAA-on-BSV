# The Function of EDAA and Its Completion Conditions

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Overview

This repository defines the exact consensus function of BSV's Difficulty Adjustment Algorithm—commonly referred to as **EDAA** (the post-2017 minority-survival regime initiated by `EDA` and stabilized at block `504,031` as `CW-144`)—and derives the exact thermodynamic conditions under which that function is complete.

Under Satoshi's original 2,016-block retarget, external SHA-256d hashpower can perturb difficulty up to **`1 / s`** times baseline (clamped at `4x` per epoch, compounding up to `1 / s` across consecutive epochs), where `s = H_BSV / (H_BSV + H_ext)` is BSV's share of global SHA-256d hashpower.

| Regime | Observable PoW State | Max External Shock (`1 / s`) | EDAA Function Status |
|---|---|---|---|
| **Stage 0: Minority Survival (Today)** | `s <= 25%` (`<1%` today); `W_BSV < W_BTC` | `4x` / epoch; `16x+` multi-epoch traps feasible | **Mandatory** — prevents 56-day to multi-year stalls |
| **Stage 1: Sub-Majority** | `25% < s <= 50%`; `W_BSV < W_BTC` | `2x–4x` (28–56 day slowdowns); 51% risk open | **Active** — external majority still drives multi-week stalls |
| **Stage 2: Operational Majority** | `50% < s < 80%` and/or `W_BSV < W_BTC` | `1.25x–2x` (17.5–28 days); live 51% risk closed | **Tapering (Incomplete)** — switching drag and chainwork overhang remain |
| **Stage 3: Single-Chain Dominance** | **`s >= 80%` sustained AND `W_BSV > W_BTC`** | **`<= 1.25x`** (`<= 1.11x` at `s >= 90%`) | **Complete** — minority-survival role ended; removal remains optional |

### Core Conclusions

1. **What EDAA does:** Preserves block-production liveness under `<50%` SHA-256d hashpower by recovering from external volatility in ~24 hours (vs. 56–224+ days), stripping the persistence multiplier from difficulty-trap attacks, and keeping confirmation cadence stable for exchanges, zero-conf merchants, Teranode, and SPV wallets.
2. **What EDAA does not do:** It adds zero hashpower and does not close 51% reorg risk (`q > p => q_z = 1`).
3. **Why removal is premature today (`s < 1%`):** Natural profit-switching (`4x` -> 56–112+ days) or a 2-epoch adversarial freeze (`16x`, `~18,900 BSV` net -> 224 days to 2.5–6 years under miner exodus) forces an emergency hard fork—without forcing coin price up—while immediately breaking local `nBits` validation in conforming SPV wallets.
4. **When EDAA's function is precisely complete:** Only when **both** sustained SHA-256d dominance (`s >= 80%`, capping worst-case external difficulty shock at `<= 1.25x`) **and** the **cryptographic flippening** (`W_BSV > W_BTC`, ending the competing chain's cumulative PoW overhang) hold durably. Even then, completion is a precondition for considering retirement, not a mandate to break SPV.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full analysis of EDAA's consensus function, minority-chain mechanics, and exact completion criteria.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026edaacompletion,
  author = {Brandon Cryderman},
  title  = {The Function of EDAA and Its Completion Conditions},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
