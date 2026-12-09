# Retiring EDAA Now: Restoring Satoshi's 2,016-Block DAA Before Global Scale

**Author:** Brandon Cryderman (`@GenericCPU`)  
**Date:** December 2026  
**License:** CC BY 4.0 International  
**Repository:** https://github.com/GenericCPU/case-against-switching-daa  
**Scope:** The Engineering Case for Reinstating Satoshi Nakamoto's Original 2,016-Block Retarget While the Ecosystem Is Small—So Header Consensus Never Has to Change Again

---

## Summary

BSV's post-2017 Difficulty Adjustment Algorithm—commonly referred to as **EDAA** (the minority-chain survival regime initiated by the August 2017 `EDA` and stabilized at block `504,031` as `CW-144`)—was built as a temporary bridge for a subsidy-dependent minority fork. The conventional wisdom is to keep EDAA until BSV dominates global SHA-256d hashpower and only then consider returning to Satoshi Nakamoto's original 2,016-block retarget.

That sequencing gets the hardest constraint backward. **The cost of changing block-header validation (`nBits`) grows monotonically with adoption.** Every wallet, SDK, hardware signer, exchange, and enterprise integration added to BSV increases the flag-day blast radius of a future DAA hard fork—until deferring the change turns a tractable pre-scale upgrade into an operationally impossible fork at global scale. At the same time, **all four economic minority-chain risks used to argue for waiting**—small-margin profit-switching swarms, `0.25x` boom-bust cycling, difficulty-driven miner revenue collapse, and break-even `4x` traps—**exist only while miners depend on per-block subsidies rather than unbounded-block transaction fees (`F_day >> S_day`)**.

If Satoshi's 2,016-block retarget is the permanent end-state of a truly “set in stone” Bitcoin protocol, the lowest-cost window to execute that final restoration is **now, while the ecosystem is small and coordination is still possible**, pairing a planned long-lead activation with committed baseline hashpower and fee-volume growth so header consensus never has to be reopened again.

| Dimension | Retire EDAA Now (Pre-Scale) | Defer Until Post-Scale (`s >= 80%`, `W_BSV > W_BTC`) |
|---|---|---|
| **SPV Header-Validation Blast Radius** | **Bounded & reachable:** finite set of wallets, SDKs, and services can upgrade over a 12–18 month lead window | **Catastrophic / intractable:** millions of deployed BRC-100 SPV wallets, hardware signers, and embedded devices break on flag day |
| **Ecosystem Coordination** | **Tractable:** BSV Node, Teranode, ARC, Pulse, pools, and active exchanges can coordinate a single clean cutover | **Politically & operationally frozen:** global enterprise contracts and multi-jurisdiction custodians resist any consensus header change |
| **“Set in Stone” Credibility** | **One final, explicit lock:** closes the last temporary 2017 deviation permanently | **Perpetual overhang:** leaves an unclosed 2017 patch in consensus forever, or breaks “set in stone” at maximum commercial scale |
| **Economic DAA Risk Exposure** | **Temporary:** active only during subsidy dependence (`S_day >> F_day`); collapses automatically once `F_day >> S_day` | **Zero at cutover**, but only if the ecosystem is willing to absorb a global-scale SPV break later |
| **Long-Term End State** | **Original 2009 Bitcoin header rules, permanently locked** | **Permanent departure from 2,016** (because the later fork never happens) |

---

## 1. The Irreversibility Asymmetry: Why Waiting Kills the Option

The Difficulty Adjustment Algorithm lives directly inside block-header validation (`GetNextWorkRequired`). Every full node, miner, and conforming SPV wallet (Whitepaper Section 8 [1]; `BRC-100` [8]) must validate each header's `nBits` target locally against consensus rules.

Because of that coupling, a DAA change is not a local server patch—it is a **flag-day header-rule change** across the entire installed base:

- **Today (pre-scale):** The full production surface is known and reachable—**BSV Node**, **Teranode**, **ARC**, **Pulse / Block Headers Service**, mining pools, active exchanges, and `@bsv/sdk` wallet maintainers. With a 12–18 month activation lead time, every active implementation can ship the final regime transition (`2016 -> EDA -> CW-144 -> 2016`) before flag day.
- **At global scale (post-flippening):** Once BSV anchors global enterprise ledgers, millions of mobile SPV wallets, hardware signers, point-of-sale terminals, and offline/air-gapped devices, breaking local `nBits` verification becomes socially, operationally, and commercially prohibitive. In practice, **deferring the return to 2,016 until after mass adoption is equivalent to deciding never to return to 2,016**.

### What Restoring Satoshi's 2,016-Block Retarget Locks In Permanently

| Parameter | `EDAA` (`CW-144`, Temporary 2017 Patch) | Satoshi's 2,016-Block Retarget (Permanent Target) |
|---|---|---|
| **Adjustment Cadence** | Every block (trailing 144-block window, ~24h) | Every 2,016 blocks (~14 days at 10-minute spacing) |
| **Clamping** | Timespan clamped `[0.5d, 2d]`; median-of-3 endpoints | Timespan clamped `[0.25x, 4x]` (`[3.5d, 56d]`) per epoch |
| **Classical Selfish-Mining Window** | Hours to ~1 day before difficulty adjusts downward | Up to ~14 days of unprofitable ramp-up before adjustment [3, 4, 5] |
| **Timestamp Manipulation Sensitivity** | Higher sensitivity to short-window timestamp skew | Low sensitivity across a 2,016-block epoch |
| **Protocol Lineage** | Nov 2017 minority-fork survival replacement for `EDA` [2, 6] | Genesis (2009) original Bitcoin consensus specification [1] |

Completing this restoration now removes the last major consensus exception introduced during the 2017 fork era—establishing a clean, permanent protocol baseline before global commercial lock-in.

---

## 2. Why the Economic Risks Are Block-Subsidy Artifacts, Not Permanent Fee-Era Flaws

The primary objection to reinstating Satoshi's 2,016-block retarget before hashpower dominance is that >98% external SHA-256d hashpower will destabilize the chain through profit-switching stalls, boom-bust cycling, miner capitulation, and cheap difficulty traps.

That analysis holds **only under block-subsidy dependence**. In Whitepaper Section 6 [1], Satoshi designed Bitcoin to transition from fixed per-block subsidies (`S`) to transaction fees (`F_day`) on unbounded blocks. Because subsidies pay **per block** while transaction fees arrive **per unit of wall-clock time**, the economics of a 2,016-block retarget flip completely once `F_day >> S_day`:

- **Subsidy-dependent regime (`S_day >> F_day`):** Faster blocks multiply total daily payout (`M×` speed = `M×` daily subsidy minted); slower blocks divide daily payout by `M`.
- **Fee-dominated unbounded-block regime (`F_day >> S_day`):** With no artificial block-size cap (Genesis / Teranode [7]), every block sweeps all accumulated mempool transactions. If blocks arrive `M×` slower, each block collects `M×` more fees (`(1/M) × M = 1`). If blocks arrive `M×` faster, each block collects `1/M` as many fees (`M × (1/M) = 1`). **Daily fee revenue per hash (`F_day / H_total`) is invariant to difficulty `D`.**

| Economic Risk Under 2,016-Block DAA | Under Block-Subsidy Dependence (`S_day >> F_day`) | Under Unbounded-Block Fee Dominance (`F_day >> S_day`) |
|---|---|---|
| **Small-Margin Profit-Switching Swarms** | **High:** a +5% price edge lets `4x–16x` external hash pile in and multiply daily block subsidies until the retarget | **Eliminated:** joining miners immediately dilute `F_day / H_total`; a +5% fee edge attracts only +5% hash, not 16× hash |
| **Boom-and-Bust `0.25x` Cycling** | **High:** `0.25x` difficulty is a 4× subsidy discount drained in days, snapping difficulty right back up `4x` | **Eliminated:** at `0.25x` difficulty, 4× faster blocks hold 1/4 the fees each—revenue per hash is unchanged, leaving **zero discount** to swarm |
| **Miner-Capitulation Revenue Spiral** | **High:** `4x`/`16x` difficulty cuts daily revenue `-75%`/`-93.75%`, driving honest miners offline and stretching stalls to years | **Eliminated mechanically:** slower blocks sweep proportionally more transactions (`(1/M) × M = 1`), keeping daily fee revenue invariant while traffic flows |
| **Near-Break-Even `4x` Adversarial Trap** | **Cheap:** mining 2,016 blocks in 21 hours harvests 14 days of subsidies for 14 days of hashes (**~break-even**) | **Deeply unprofitable:** mining 2,016 blocks in 21 hours harvests only **21 hours (`6.25%`) of fees** against 14 days of hash cost (**75%–94% net loss** on Epoch 1 alone) |

**Core strategic takeaway:** The economic fragility of Satoshi's 2,016-block retarget is **a temporary artifact of early subsidy dependence**, not a flaw in the 2,016-block algorithm. As halvings reduce `S` and Teranode utility scales `F_day`, all four profit-driven failure modes collapse automatically—with zero further consensus changes required.

---

## 3. Honest Accounting of the Subsidy-Era Bridge—and How to Survive It

Retiring EDAA now is only sound engineering if operators openly account for the **bounded bridge risks** that remain active *until* fee dominance (`F_day >> S_day`) and hashpower dominance (`s >= 80%`) arrive, rather than pretending they do not exist.

### 3.1 Exact Risks Active During the Pre-Fee-Dominance Bridge

Today, BSV's block reward is still overwhelmingly the `3.125 BSV` block subsidy (`6,300 BSV` per 2,016-block epoch), and global SHA-256d share `s` is `<1%`. During this interim bridge, four real risks must be managed:

1. **Natural `4x` profit-switching stalls (subsidy-era only):** A temporary rally pulling `>=4x` baseline hashpower across an epoch (`<=3.5` days) clamps difficulty up `4x`, creating 40-minute blocks for 56 days at `1x` baseline (112+ days if -75% subsidy revenue drives half of honest miners offline).
2. **Adversarial difficulty-trap bounds (`4^k` per epoch, capped at `1/s`):**
   - **1-epoch (`4x`) trap:** Near break-even today under subsidies (~21h at `16x` baseline) -> 56-day slowdown at `1x` baseline; painful, but survivable by committed miners.
   - **2-epoch (`16x`) freeze:** Costs `~18,900 BSV` net (`3` epochs spent after subsidy) -> 160-minute blocks for 224 days (2+ years if honest miners capitulate). Crucially, it yields **no direct on-chain profit** (it is a funded sabotage/griefing vector, not a self-funding heist), and operators must **not** assume a `16x` difficulty spike will force coin price up `16x` (price leads difficulty; ~20M existing circulating supply dwarfs `~450 BSV/day` new issuance, and frozen exchange deposits prevent miners from selling into trapped-liquidity squeezes).
   - **Higher multiples (`64x` / `100x+`):** Cost grows geometrically (`~113k`–`510k BSV` net) and requires averaging `M×` baseline hashpower across the final epoch, offering no practical gain over `16x`.
3. **Pure-loss latency griefing (persists until `s >= 80%`):** Even after `F_day >> S_day` eliminates economic profit-switching, a funded adversary willing to burn 75%–95%+ net hash cost can still induce a 56–224 day *confirmation-latency* slowdown while `s << 50%` (which can indirectly depress latency-sensitive tx demand).
4. **Majority-hashrate reorg risk (unchanged by DAA):** Neither `CW-144` nor 2,016 alters `p` vs. `q` (Whitepaper Sections 4 & 11 [1]); live 51% reorg risk closes operationally only once sustained `s > 50%`, and structural ASIC overhang ends at the cryptographic flippening (`W_BSV > W_BTC`, without literally reorging incompatible BTC nodes).

### 3.2 Engineering Playbook for a Clean, Final Transition Now

To make retiring EDAA now safe and permanent—without risking a humiliating emergency revert—four concrete operational prerequisites should accompany activation:

1. **Long-lead, fixed-height activation (12–18 months):** Announce the exact activation height far enough in advance that **BSV Node**, **Teranode**, **ARC**, **Pulse**, mining pools, exchanges, and `@bsv/sdk` SPV wallets ship and verify the final header rule (`2016 -> EDA -> CW-144 -> 2016`, matching Bitcoin's exact epoch-boundary math) well ahead of flag day.
2. **Committed baseline hashpower floor:** Aligned enterprise and ecosystem miners establish a committed baseline hashpower floor willing to mine through a subsidy-era `4x` (56-day) trough at a temporary loss—neutralizing the miner-exodus feedback loop that turns a survivable 56-day slowdown into a multi-month crisis.
3. **Aggressive fee-volume scaling (`F_day >> S_day`):** Prioritize Teranode throughput, commercial data/payment adoption, and `BRC-62 BEEF` / `BRC-100` SPV wallets so transaction fees overtake block subsidies as rapidly as possible—permanently extinguishing all four subsidy-era switching risks without ever touching consensus again.
4. **Explicit “Final Header Lock” commitment:** Frame and enforce this cutover as the **terminal consensus change** to block-header validation—eliminating future governance ambiguity and giving enterprises genuine multi-decade certainty in a frozen base layer.

---

## 4. Thermodynamic Convergence: One Pre-Scale Cutover, Never Again

With the maximum external difficulty perturbation bounded strictly by `D_max / D_0 = 1 / s` (where `s = H_BSV / (H_BSV + H_ext)`), retiring EDAA once before global scale aligns the protocol's entire future trajectory without ever needing another header hard fork:

```text
Phase 1: Pre-Scale Final Cutover (NOW — Smallest SPV Blast Radius)
  |-- Long-lead upgrade across BSV Node, Teranode, ARC, Pulse, exchanges, SPV SDKs
  |-- Restore Satoshi's 2,016-block retarget once; lock header consensus permanently
  |-- Bridge subsidy-era liveness exposure via committed baseline hashpower
  v
Phase 2: Fee Dominance (F_day >> S_day on Unbounded Blocks)
  |-- Switching swarms, 0.25x cycling, revenue collapse, and break-even 4x traps
  |   EVAPORATE AUTOMATICALLY with zero protocol changes
  |-- Growing fee revenue funds sustained SHA-256d hashpower expansion
  v
Phase 3: Operational Hashrate Majority (s > 50% sustained)
  |-- Flips q > p to p > q => live 51% reorg risk OPERATIONALLY CLOSED
  |-- Max external difficulty shock drops to <= 2x (<= 28 days)
  v
Phase 4: Dominant Single-Chain Equilibrium (s >= 80% AND W_BSV > W_BTC)
  |-- Max external shock <= 1.25x (12.5-min blocks; <= 1.11x at s >= 90%)
  |-- Cryptographic Flippening ends structural ASIC and chainwork overhang
  |-- Original 2009 Bitcoin consensus already running permanently — NO LATER FORK NEEDED
```

---

## 5. Conclusion

Keeping **EDAA (`CW-144`)** until after global adoption is a false economy: every wallet, hardware signer, and enterprise integration deployed under `CW-144` makes a future flag-day `nBits` change harder until returning to Satoshi's 2,016-block retarget becomes practically impossible. Meanwhile, the economic minority-chain risks of the 2,016-block DAA are not permanent flaws of Satoshi's design—they are **block-subsidy artifacts** that disappear automatically once unbounded-block transaction fees dominate miner revenue (`F_day >> S_day`), and whose residual adversarial latency risk vanishes as hashpower scales toward `s >= 80%` and `W_BSV > W_BTC`.

The disciplined engineering choice is to **pay the smaller, bounded coordination cost once now**—with a 12–18 month activation window, committed baseline hashpower to bridge the remaining subsidy era, and relentless focus on fee-generating Teranode volume—so BSV restores Satoshi's original 2,016-block retarget permanently and **never has to change header consensus again**.

---

## References

1. S. Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System*, October 2008, https://bitcoin.org/bitcoin.pdf.
2. Bitcoin Cash Network Upgrade Specification, *November 13, 2017 Difficulty Adjustment Algorithm Specification (`CW-144`)*, 2017.
3. I. Eyal and E. G. Sirer, *Majority is not Enough: Bitcoin Mining is Vulnerable*, Financial Cryptography and Data Security (FC 2014), LNCS 8437, pp. 436–454, 2014.
4. C. Grunspan and R. Pérez-Marco, *On Profitability of Selfish Mining*, arXiv:1805.08281, 2018.
5. K. A. Negy, P. R. Rizun, and E. G. Sirer, *Selfish Mining Re-Examined*, Financial Cryptography and Data Security (FC 2020), LNCS 12059, pp. 61–78, 2020.
6. S. Noda, K. Okumura, and Y. Hashimoto, *An Economic Analysis of Difficulty Adjustment Algorithms in Proof-of-Work Blockchain Systems*, SSRN / arXiv:1906.03891, 2020.
7. Bitcoin SV Node Team, *Genesis Upgrade Specification*, February 2020.
8. BSV Association, *BRC-62: Background Evaluation Extended Format (BEEF) Transactions* and *BRC-100: Unified, Vendor-Neutral, Unchanging, and Open BSV Blockchain Standard Wallet-to-Application Interface*, https://github.com/bsv-blockchain/BRCs.
9. B. Cryderman, *The Security Inversion: Why Premature Post-Quantum Migration Makes Systems Less Secure Today*, December 2026, https://github.com/GenericCPU/case-against-premature-pqc.
