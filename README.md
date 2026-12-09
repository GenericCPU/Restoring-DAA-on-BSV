# The Stability Inversion: Why Reverting BSV to Satoshi's 2,016-Block DAA Is a Bad Bet

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Executive Summary

Proposals regularly urge BSV to hard-fork away from `CW-144` (live since November 2017) and revert to Satoshi Nakamoto's original 2,016-block Difficulty Adjustment Algorithm (DAA). Alternative reactive filters such as `ASERT` or `LWMA` do not warrant serious debate here: even where a filter like `ASERT` trims `CW-144`'s 144-block echo (as seen on BCH since November 2020), they import altcoin hard-fork churn to tune a minority chain, break every SPV client, and add zero Proof-of-Work. **Reverting to Satoshi's 2,016-block retarget on a minority SHA-256d chain is a stability inversion**—trading nine years of proven liveness for multi-week stall risk, flag-day SPV breakage, and lost “set in stone” credibility with zero Proof-of-Work gain.

| Dimension | Keep `CW-144` Locked | Hard-Fork to 2,016-Block Retarget |
|---|---|---|
| **Consensus Risk** | Zero (~9 years live, no halts) | Hard fork across BSV Node, Teranode, pools, and libs; seam bugs split the chain |
| **SPV & Wallets** | Zero breakage | **Flag-day breakage** of every local SPV header (`nBits`) validator |
| **Minority-Chain Liveness** | Recovers within hours (~24h window) | **Multi-week stall hazard** after a 4x external hashrate spike; violent boom-bust cycles |
| **Enterprise Trust** | Keeps “set in stone” intact | Breaks “set in stone”; triggers exchange freezes and sticky confirmation hikes |
| **Reorg Security** | Honest PoW growth only | **Zero gain**—no formula creates hashpower |

### Core Takeaways

1. **Satoshi's 2,016-block retarget assumes a dominant chain.** With >98% of SHA-256d ASICs outside BSV, a brief 4x influx across a retarget locks difficulty 4x higher for 2,016 blocks—stretching honest baseline blocks to ~40 minutes for nearly two months.
2. **A DAA hard fork breaks production infrastructure.** Conforming SPV wallets verify `nBits` locally. Changing the DAA forces a flag-day upgrade across nodes, Teranode, exchanges, SDKs, and wallets—and breaks BSV's “set in stone” guarantee.
3. **Reverting to 2,016 blocks is originalist ideology, not engineering.** It pays certain operational, SPV, and stall risks for doctrinal nostalgia while adding zero hashpower.
4. **Hashpower closes the threat, not retarget windows.** Bitcoin cannot safely sustain a shorter PoW fork (`q_z = 1` when `p <= q`). Live 51% reorg risk closes operationally once sustained instantaneous SHA-256d hashrate exceeds 50%. The competing chain's structural ASIC and chainwork overhang ends only at **the cryptographic flippening** (`W_BSV > W_BTC`)—overtaking cumulative Proof-of-Work across shared `SHA-256d` (not literally reorging incompatible BTC nodes). Stability and real fee volume drive that outcome; consensus churn delays it.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full technical, economic, operational, and Nakamoto-consensus analysis.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026switchingdaa,
  author = {Brandon Cryderman},
  title  = {The Stability Inversion: Why Reverting BSV to Satoshi's 2,016-Block DAA Is a Bad Bet},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
