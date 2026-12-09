# The Stability Inversion: Why Switching BSV's Difficulty Adjustment Algorithm Is a Bad Bet

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Executive Summary

Proposals regularly urge BSV to hard-fork its Difficulty Adjustment Algorithm (DAA)—replacing `CW-144` (live since November 2017) with `ASERT`, `LWMA`, or Satoshi's original 2,016-block retarget. `ASERT` does deliver one real mathematical gain: it eliminates `CW-144`'s 144-block boxcar echo, as seen on BCH since November 2020. Even so, **switching BSV's DAA today is a stability inversion**: a net-negative bet whose hard-fork, SPV, and trust costs far outweigh a narrow cadence tweak that leaves external profit-switching dominant and adds zero Proof-of-Work.

| Dimension | Keep `CW-144` Locked | Hard-Fork to New DAA (`ASERT` / `LWMA` / `2016`) |
|---|---|---|
| **Consensus Risk** | Zero (~9 years live, no halts) | Hard fork across BSV Node, Teranode, pools, and libs; one math bug splits the chain |
| **SPV & Wallets** | Zero breakage | **Flag-day breakage** of every local SPV header (`nBits`) validator |
| **Cadence & Gaming** | Bounded 144-block echo | `ASERT` removes the 144-block echo, but external >98% SHA-256d switching still dominates; `2016` risks multi-week stalls |
| **Enterprise Trust** | Keeps “set in stone” intact | Breaks “set in stone”; triggers exchange freezes and sticky confirmation hikes |
| **Reorg Security** | Honest PoW growth only | **Zero gain**—no formula creates hashpower |

### Core Takeaways

1. **External profit-switching dominates variance, not `CW-144`.** `ASERT` removes `CW-144`'s 144-block echo, but with >98% of SHA-256d hardware outside BSV, external switching still drives block-time swings. Reverting to 2,016 blocks on a minority chain invites multi-week stalls.
2. **A DAA hard fork breaks production infrastructure.** Conforming SPV wallets verify `nBits` locally. Changing the DAA forces a flag-day upgrade across nodes, Teranode, exchanges, SDKs, and wallets—and undermines BSV's “set in stone” guarantee.
3. **The payoff is sharply asymmetric.** Purist 2,016-block reversion risks chain stalls for nostalgia; technocratic `ASERT`/`LWMA` tuning pays certain consensus and trust costs for a narrow cadence tweak with zero PoW gain.
4. **Hashpower closes the threat, not formulas.** Bitcoin cannot safely sustain a shorter PoW fork (`q_z = 1` when `p <= q`). Live 51% reorg risk closes operationally once sustained instantaneous SHA-256d hashrate exceeds 50%. The competing chain's structural ASIC and chainwork overhang ends only at **the cryptographic flippening** (`W_BSV > W_BTC`)—overtaking cumulative Proof-of-Work across shared `SHA-256d` (not literally reorging incompatible BTC nodes). Stability and real fee volume drive that outcome; consensus churn delays it.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full technical, economic, operational, and Nakamoto-consensus analysis.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026switchingdaa,
  author = {Brandon Cryderman},
  title  = {The Stability Inversion: Why Switching BSV's Difficulty Adjustment Algorithm Is a Bad Bet},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
