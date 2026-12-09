# Risk Profile: Reverting BSV from `CW-144` to Satoshi's 2,016-Block DAA

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Risk Profile:** [Read `PAPER.md`](./PAPER.md)

---

## Overview

This repository documents the technical, economic, operational, and consensus risk profile of hard-forking BSV from its current 144-block Difficulty Adjustment Algorithm (`CW-144`, live since November 2017) back to Satoshi Nakamoto's original 2,016-block retarget while BSV holds `<1%` of global SHA-256d hashpower.

| Risk Category | Severity Today (`<1%` SHA-256d) | Key Mechanism |
|---|---|---|
| **SPV Header Validation** | **Certain (Flag-Day)** | Local `nBits` checks in conforming SPV wallets and SDKs reject post-fork headers until updated |
| **Natural Profit-Switching Stalls** | **High** | A 4x external surge across an epoch locks 40-min blocks for ~56 days (112+ days if half of honest miners unplug) |
| **Boom-and-Bust Cycling** | **High** | Low-difficulty (`0.25x`) epochs drain in days under switchers, snapping difficulty back up 4x |
| **Exchange & Settlement Friction** | **High** | Pre-fork freezes, sticky 100+ confirmation limits, and ~2.8-day settlement during 40-min droughts |
| **Consensus & Split Exposure** | **High (Transition)** | Multi-client hard fork across BSV Node, Teranode, ARC, pools, and SPV libs |
| **Protocol-Stability Credibility** | **High (Structural)** | Reopening a consensus rule locked since 2017/2020 weakens enterprise “set in stone” certainty |
| **Adversarial Difficulty-Trap DoS** | **Moderate–High (Conditional)** | 1-epoch (`4x`) trap is near break-even (56–112+ day slowdown); 2-epoch (`16x`) freeze costs `~18,900 BSV` net and can stall blocks for 7.5+ months |
| **Majority-Hashrate Reorg Risk** | **Unchanged (Critical)** | Adds zero hashpower; live 51% risk closes only above 50% sustained SHA-256d share |

### Key Findings

1. **Satoshi's 2,016-block retarget assumes a dominant chain.** With >98% of SHA-256d ASICs external to BSV, natural profit-switching can lock in 4x difficulty for 2,016 blocks (~56 days at 40-minute average blocks, extending to 112+ days if -75% revenue forces honest miners offline).
2. **Adversarial difficulty-trap risk is real but conditional.** A 1-epoch (`4x`) trap is near break-even (~21h at `16x` baseline) and survivable; a 2-epoch (`16x`) freeze costs `~18,900 BSV` net (`3` epochs) with no direct on-chain profit, but can lock 160-minute blocks for 7.5+ months (2+ years under miner capitulation).
3. **SPV breakage is certain on flag day.** Conforming SPV wallets verify `nBits` locally. Changing the DAA breaks every un-upgraded wallet, SDK, and header service and weakens BSV's “set in stone” enterprise posture.
4. **Consensus risk closes via hashpower, not retarget windows.** Live 51% reorg risk closes operationally once sustained instantaneous SHA-256d hashpower exceeds 50%. The competing chain's structural ASIC and chainwork overhang ends at **the cryptographic flippening** (`W_BSV > W_BTC`)—overtaking cumulative Proof-of-Work across shared `SHA-256d` (not literally reorging incompatible BTC nodes).

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full technical, economic, operational, and Nakamoto-consensus risk profile.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026switchingdaa,
  author = {Brandon Cryderman},
  title  = {Risk Profile: Reverting BSV from CW-144 to Satoshi's 2,016-Block DAA},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
