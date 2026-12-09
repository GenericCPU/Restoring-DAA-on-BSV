# Keeping EDAA vs. Restoring Satoshi's 2,016-Block DAA Now

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Overview

This repository documents both the **original conclusion** for keeping BSV's 2017 Difficulty Adjustment Algorithm (**EDAA** / `CW-144`) and the **logical conclusion** once transaction fees are taken seriously.

1. **Original Conclusion (Subsidy View):** While BSV has `<1%` of SHA-256d hashrate and miners rely on the fixed block subsidy, removing EDAA lets external miners spike difficulty `4x`–`16x`, cut daily miner pay by 75%–94%, and stall blocks for months. Under that assumption, keep EDAA until BSV holds `>= 80%` of hashrate and overtakes BTC in cumulative Proof-of-Work (`W_BSV > W_BTC`).
2. **The Simple Fee Reality:** BSV is designed to depend on **transaction fees**, not stay subsidy-dependent forever. With unbounded blocks, slower blocks simply accumulate more transactions and pay more fees. **If businesses are operating on top of BSV and paying fees, blocks will get mined**—and external miners cannot earn extra fees just by spinning blocks faster.
3. **Logical Conclusion (Change It Now):** Every wallet, exchange, and SPV app checks block-header difficulty rules (`nBits`). Waiting until global adoption makes changing the DAA practically impossible. If BSV is built to run on business fees, the logical move is to **restore Satoshi's original 2,016-block DAA now while the network is small, so consensus never has to be changed again.**

---

## Contents

- [`PAPER.md`](./PAPER.md) — Plain-English comparison of the original conclusion and the logical conclusion.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.
