# The Stability Inversion: Why Switching BSV's Difficulty Adjustment Algorithm Is a Speculative, Self-Inflicted Risk

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Executive Summary

Recurring proposals urge BSV to hard-fork its Difficulty Adjustment Algorithm (DAA)—swapping the battle-tested 144-block moving-average algorithm (`CW-144`, live since November 2017) for `ASERT`, `LWMA`, or a reversion to Satoshi's original 2,016-block retarget. While acknowledging fairly that `ASERT` delivers a genuine, measurable mathematical improvement over `CW-144` by eliminating its 144-block boxcar oscillation echo (as observed on BCH since November 2020), this paper argues that **switching BSV's DAA today is a stability inversion: a net-negative, asymmetric consensus bet whose hard-fork, SPV, and institutional-trust blast radius far outweighs a narrow cadence refinement that still leaves exogenous profit-switching dominant and adds zero Proof-of-Work security**.

| Risk Dimension | Keep `CW-144` Locked (Current BSV) | Elective Hard Fork to New DAA (`ASERT` / `LWMA` / `2016`) |
|---|---|---|
| **Consensus & Split Risk** | Zero; ~9 years live production survival without chain halt | Full consensus hard fork across BSV Node, Teranode, pools, and libraries; single arithmetic/boundary divergence splits chain |
| **SPV & Wallet Impact** | Zero breakage; BRC-100 & SPV header validators continue operating | **Flag-day breakage** of every conforming SPV header verifier (`nBits` validation) until patched across all user devices |
| **Gaming & Cadence Risk** | Bounded 144-block echo; dampened by median-of-3 endpoints | Still exposed to exogenous >98% SHA-256d switching; new timestamp-gaming, selfish-mining, or multi-week stall (`2016`) surfaces |
| **Commercial & Institutional Trust** | Preserves "set in stone" protocol stability for enterprise investment | Breaks "set in stone" credibility; freezes exchanges; triggers punitive confirmation thresholds |
| **Majority-Hashrate Reorg Defense** | Honest PoW growth is the only defense | **Zero improvement**—no DAA formula creates SHA-256d hashpower or closes the minority-chain reorg vector |

### Core Takeaways

1. **Exogenous profit-switching—not `CW-144`—dominates minority-chain variance.** `ASERT` genuinely eliminates `CW-144`'s 144-block boxcar oscillation echo (as seen on BCH since Nov 2020), yet with >98% of global SHA-256d hardware residing outside BSV, external profit-switching still drives block cadence volatility regardless of filter. Reverting to 2,016 blocks on a minority chain invites catastrophic multi-week chain stalls.
2. **A DAA hard fork breaks real businesses, developers, and SPV wallets.** Conforming SPV header validators verify `nBits` locally; switching the DAA forces a flag-day upgrade across every node, Teranode cluster, exchange, SDK, and wallet—while eroding BSV's foundational "set in stone" enterprise guarantee.
3. **Switching the DAA is an ideological intervention and asymmetric net-negative bet.** Purist 2,016-block reversion prioritizes doctrinal aesthetics over liveness; technocratic `ASERT`/`LWMA` tinkering resigns the network to permanent minority-chain tuning while imposing certain hard-fork, SPV, and trust costs for a narrow local smoothing gain with zero PoW security benefit.
4. **Hashrate majority closes live 51% risk; the cryptographic flippening ends the structural overhang.** Bitcoin is not designed to safely sustain a fork on a shorter Proof-of-Work chain (Nakamoto Whitepaper Section 11: for `q > p`, catch-up probability is `1`). The live 51% reorg threat operationally closes once sustained instantaneous SHA-256d hashpower exceeds 50%, while **the cryptographic flippening (heaviest cumulative Proof-of-Work)** is the terminal threshold that ends the competing chain's structural ASIC/chainwork overhang across shared SHA-256d (not literally reorging incompatible BTC nodes, whose consensus rules diverge). Protocol stability and commercial utility drive fee revenue toward that goal; speculative consensus churn actively delays it.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full technical, economic, operational, and Nakamoto-consensus investigation with comparative tables and references.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026switchingdaa,
  author = {Brandon Cryderman},
  title  = {The Stability Inversion: Why Switching BSV's Difficulty Adjustment Algorithm Is a Speculative, Self-Inflicted Risk},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
