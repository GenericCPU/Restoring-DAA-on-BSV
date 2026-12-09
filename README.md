# Retiring EDAA Now: Restoring Satoshi's 2,016-Block DAA Before Global Scale

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Overview

This repository presents the engineering case for retiring BSV's post-2017 Difficulty Adjustment Algorithm—**EDAA (`CW-144`)**—and restoring Satoshi Nakamoto's original 2,016-block retarget **now, while the ecosystem is small**, so block-header consensus is locked permanently and never has to be reopened at global scale.

| Dimension | Retire EDAA Now (Pre-Scale) | Defer Until Post-Scale (`s >= 80%`, `W_BSV > W_BTC`) |
|---|---|---|
| **SPV `nBits` Blast Radius** | **Bounded:** finite set of wallets/SDKs upgraded over a 12–18 month lead window | **Intractable:** millions of deployed BRC-100 SPV wallets and hardware signers break on flag day |
| **“Set in Stone” Credibility** | **One final lock:** closes the last temporary 2017 patch permanently | **Perpetual overhang** (or breaking “set in stone” at maximum commercial scale) |
| **Economic DAA Risks** | **Temporary subsidy-era bridge** that collapses automatically once `F_day >> S_day` | Zero at cutover, but deferring makes the fork practically impossible |

### Core Thesis

1. **Deferring a header hard fork makes it impossible:** Conforming SPV wallets validate `nBits` locally. Coordinating a flag-day header change across BSV Node, Teranode, ARC, Pulse, exchanges, and `@bsv/sdk` is tractable today with a 12–18 month lead window—and operationally impossible once millions of SPV devices and enterprise contracts are deployed.
2. **All four economic DAA risks are block-subsidy artifacts:** Under unbounded-block fee dominance (`F_day >> S_day`), small-margin profit-switching swarms (`F_day / H_total` dilutes immediately), `0.25x` boom-bust cycling (zero discount), difficulty-driven miner revenue collapse (`(1/M) × M = 1`), and break-even `4x` traps (75%–94% pure net loss on Epoch 1) all disappear automatically with zero further protocol changes.
3. **Bridge the subsidy era deliberately:** While subsidies still dominate today (`S_day >> F_day`, `s < 1%`), operators must openly manage interim `4x`/`16x` liveness exposure through long-lead client upgrades, committed baseline hashpower that does not capitulate in a 56-day trough, and rapid fee-volume growth via Teranode—paying a bounded one-time transition cost now so consensus never changes again.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full analysis of the irreversibility asymmetry, subsidy-vs-fee DAA mechanics, bridge risk accounting, and transition playbook.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026retiringedaa,
  author = {Brandon Cryderman},
  title  = {Retiring EDAA Now: Restoring Satoshi's 2,016-Block DAA Before Global Scale},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-switching-daa}
}
```
