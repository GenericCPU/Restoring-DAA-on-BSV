# The Stability Inversion: Why Switching BSV's Difficulty Adjustment Algorithm Is a Speculative, Self-Inflicted Risk

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Executive Summary

Recurring proposals urge BSV to hard-fork its Difficulty Adjustment Algorithm (DAA)—swapping the battle-tested 144-block moving-average algorithm (`CW-144`, live since November 2017) for `ASERT`, `LWMA`, or a reversion to Satoshi's original 2,016-block retarget. This paper argues that **switching BSV's DAA today is a stability inversion: a net-negative, speculative consensus bet that inflicts immediate ecosystem damage while adding zero Proof-of-Work security**.

| Risk Dimension | Keep `CW-144` Locked (Current BSV) | Elective Hard Fork to New DAA (`ASERT` / `LWMA` / `2016`) |
|---|---|---|
| **Consensus & Split Risk** | Zero; ~9 years live production survival without chain halt | Full consensus hard fork across BSV Node, Teranode, pools, and libraries; single arithmetic/boundary divergence splits chain |
| **SPV & Wallet Impact** | Zero breakage; BRC-100 & SPV header validators continue operating | **Flag-day breakage** of every conforming SPV header verifier (`nBits` validation) until patched across all user devices |
| **Gaming & Cadence Risk** | Bounded 144-block echo; dampened by median-of-3 endpoints | Still exposed to exogenous >98% SHA-256d switching; new timestamp-gaming, selfish-mining, or multi-week stall (`2016`) surfaces |
| **Commercial & Institutional Trust** | Preserves "set in stone" protocol stability for enterprise investment | Breaks "set in stone" credibility; freezes exchanges; triggers punitive confirmation thresholds |
| **Majority-Hashrate Reorg Defense** | Honest PoW growth is the only defense | **Zero improvement**—no DAA formula creates SHA-256d hashpower or closes the minority-chain reorg vector |

### Core Takeaways

1. **Minority-chain block variance is a hashrate-ratio symptom, not a `CW-144` bug.** With >98% of global SHA-256d hardware residing outside BSV, exogenous profit-switching drives block cadence volatility regardless of whether the filter is `CW-144`, `ASERT`, or `LWMA`. Reverting to 2,016 blocks on a minority chain invites catastrophic multi-week chain stalls.
2. **A DAA hard fork breaks real businesses, developers, and SPV wallets.** Conforming SPV header validators verify `nBits` locally; switching the DAA forces a flag-day upgrade across every node, Teranode cluster, exchange, SDK, and wallet—while eroding BSV's foundational "set in stone" enterprise guarantee.
3. **Switching the DAA is an ideological intervention and asymmetric speculative bet.** Purist 2,016-block reversion prioritizes doctrinal aesthetics over liveness; technocratic `ASERT`/`LWMA` tinkering resigns the network to permanent minority-chain tuning while imposing certain operational costs for marginal, unverified smoothing.
4. **The majority-hashrate reorg vector only closes at the cryptographic flippening.** Bitcoin is not designed to safely sustain a fork on a shorter Proof-of-Work chain (Nakamoto Whitepaper Section 11: for `q > p`, catch-up probability is `1`). The majority-hashrate reorg vector is only fundamentally closed once **our re-org is complete—the cryptographic flippening (achieving the heaviest cumulative Proof-of-Work chain)**. Protocol stability and commercial utility are what drive fee revenue and hashpower toward that goal; speculative consensus churn actively delays it.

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
