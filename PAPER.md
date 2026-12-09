# The Function of EDAA and Its Completion Conditions

**Author:** Brandon Cryderman (`@GenericCPU`)  
**Date:** December 2026  
**License:** CC BY 4.0 International  
**Repository:** https://github.com/GenericCPU/case-against-switching-daa  
**Scope:** Defining the Consensus Function of BSV's 144-Block Difficulty Adjustment Algorithm (`EDAA` / `CW-144`), the Minority-Chain Mechanics Requiring It, and the Exact Thermodynamic Thresholds That Complete Its Role

---

## Summary

BSV's Difficulty Adjustment Algorithm—commonly referred to in the BSV ecosystem as **EDAA** (the post-2017 minority-survival regime initiated by the August 2017 `EDA` and stabilized at block `504,031` as the 144-block trailing-window `CW-144`)—serves one specific consensus function: **preserving block-production liveness while BSV holds a minority share of global SHA-256d hashpower**.

Its function is not tied to a calendar date, block height, or coin price. Under Satoshi's original 2,016-block retarget, the maximum difficulty shock that external SHA-256d hashpower can inflict on a chain with global share `s` is bounded thermodynamically by **`1 / s`** (clamped at `4x` per epoch, compounding up to `1 / s` across consecutive epochs). Consequently, **EDAA's function is precisely complete when two observable thermodynamic conditions hold simultaneously and durably:**

1. **Sustained Hashrate Dominance (`s >= 80%`, i.e., external SHA-256d `<= 25%` of BSV's baseline):** Even a coordinated 100% migration of all remaining external SHA-256d ASICs can perturb difficulty by at most `1.25x` (12.5-minute blocks for 17.5 days), making multi-month difficulty traps physically impossible.
2. **The Cryptographic Flippening (`W_BSV > W_BTC`):** BSV overtakes cumulative SHA-256d Proof-of-Work, ending the competing chain's structural ASIC and chainwork overhang.

| Regime | Observable PoW State | Max External Difficulty Shock (`1 / s`) | Status of EDAA's Function |
|---|---|---|---|
| **Stage 0: Minority Survival (Today)** | `s <= 25%` (`<1%` today); `W_BSV < W_BTC` | `4x` per epoch; multi-epoch `4^k` traps feasible (`16x+`) | **Mandatory** — removing EDAA exposes the chain to 56-day to multi-year stalls |
| **Stage 1: Sub-Majority** | `25% < s <= 50%`; `W_BSV < W_BTC` | `2x–4x` ceiling (28–56 day slowdowns); 51% reorg risk open | **Active** — external majority can still induce multi-week stalls |
| **Stage 2: Operational Majority** | `50% < s < 80%` and/or `W_BSV < W_BTC` | `1.25x–2x` (17.5–28 days); live 51% risk operationally closed | **Tapering (Incomplete)** — switching drag and cumulative PoW overhang persist |
| **Stage 3: Single-Chain Dominance** | **`s >= 80%` sustained AND `W_BSV > W_BTC`** | **`<= 1.25x`** (`<= 1.11x` at `s >= 90%`) — within normal variance | **Complete** — minority-survival role ended; retiring EDAA becomes an optional SPV trade-off, not a mandate |

---

## 1. What EDAA Is — and What Its Function Is (and Is Not)

The Difficulty Adjustment Algorithm lives inside block-header validation (`GetNextWorkRequired`). Every full node, miner, and conforming SPV wallet must compute the exact same `nBits` target for every block.

| Parameter | `EDAA` (`CW-144`, Current BSV) | Satoshi's 2,016-Block Retarget |
|---|---|---|
| **Activation / Lineage** | Block `504,031` (Nov 2017), replacing the Aug 2017 `EDA`; retained through 2018 split and 2020 Genesis [2, 7] | Genesis (2009) [1]; failed to maintain minority-chain liveness without `EDA` in 2017 [6] |
| **Adjustment Frequency** | Every block (trailing 144-block window, ~24 hours) | Every 2,016 blocks (~14 days at 10-minute spacing) |
| **Clamping & Timestamps** | Timespan clamped `[0.5d, 2d]`; median-of-3 endpoints | Timespan clamped `[0.25x, 4x]` (`[3.5d, 56d]`) per epoch |
| **Operating Assumption** | Minority survival alongside a larger competing SHA-256d chain | Single dominant SHA-256d chain |
| **BSV Production Record** | ~9 years live across hash war, halvings, 2021 reorgs, GB blocks; zero halts | Never operated on a `<1%` minority SHA-256d chain without severe stalls |
| **Classical Selfish-Mining Window** | Hours to ~1 day before difficulty adjusts downward | Up to ~14 days before difficulty adjusts downward [3, 4, 5] |

### 1.1 The Three Concrete Functions of EDAA

While an external SHA-256d pool dwarfs BSV (`>98%` of global ASICs today), EDAA performs three specific jobs that a 2,016-block retarget cannot:

1. **Bounded liveness recovery (~24 hours vs. months):** When external profit-switching hashpower surges onto BSV and abruptly leaves, `CW-144` adjusts difficulty downward over ~144 blocks (~1 day) instead of locking elevated difficulty across 2,016 blocks.
2. **Eliminating the persistence multiplier on difficulty traps:** Under `CW-144`, keeping the chain stalled requires continuous hashpower expenditure—the moment an attacker stops, cadence recovers within ~24 hours. Under a 2,016-block retarget, a 1–4 day burst turns the protocol's own retarget window into a months-long freeze at zero ongoing cost.
3. **Cadence stability for commercial infrastructure:** Sustains predictable ~10-minute confirmation spacing for exchanges, zero-conf merchants relying on the First-Seen Rule, Teranode large-block propagation, and `BRC-62 BEEF` / `BRC-100` SPV wallets [8].

### 1.2 Explicit Boundary: What EDAA Does *Not* Do

EDAA is strictly a **liveness mechanism**, not a majority-security substitute:

- **Adds zero hashpower:** No retarget rule alters the ratio between honest hashpower (`p`) and external hashpower (`q`). In Whitepaper Sections 4 and 11 [1], when `q >= p`, attacker catch-up probability `q_z = 1` from any finite confirmation depth `z`. Live 51% reorg exposure persists under *either* `CW-144` or 2,016 blocks until sustained `p > q`.
- **Trade-off against Satoshi's 2,016-block retarget:** On a *dominant single chain*, Satoshi's 2,016-block window has two real advantages: low sensitivity to short-term timestamp skew, and an up-to-14-day unprofitable ramp-up window against classical selfish mining [3, 4, 5]. Those advantages depend on stable, non-switching hashpower—precisely the condition that does not hold while `s << 50%`.

---

## 2. Why EDAA's Function Remains Active Today (`s < 1%`)

Removing EDAA before its minority-survival function is complete exposes BSV to immediate liveness and operational failure modes driven by the >98% external SHA-256d pool.

### 2.1 Natural Profit-Switching Stalls and Boom-Bust Cycling

No adversary is required to break a 2,016-block retarget at `<1%` share:

- **Profit-switching stall:** A temporary BSV price rally or BTC fee drop pulls `>=4x` baseline hashpower across a 2,016-block epoch (`<=3.5` days). Difficulty clamps up **4x** at the boundary. When switchers return to BTC, honest baseline hashpower (`1x`) faces **40-minute blocks for 56 days** (`2,016 * 40 min`). Daily revenue per hash drops **75%**; if half of honest miners unplug, blocks slow to **80 minutes** and recovery stretches to **112 days** (~3.7 months).
- **Boom-and-bust cycling:** After a prolonged drought forces a `0.25x` difficulty drop, external switchers drain the entire low-difficulty epoch in days, accelerating issuance and snapping difficulty straight back up **4x**—producing a slower, harder-to-escape echo of the 2017 `EDA` oscillations [6].

### 2.2 Adversarial Difficulty Traps and the `4^k` Multi-Epoch Ceiling

Bitcoin's 2,016-block retarget clamps each epoch's measured timespan to `[3.5d, 56d]`, capping any single epoch at **4x** regardless of how fast those 2,016 blocks are mined. However, a coordinated pool can chain `k` consecutive epochs to compound difficulty by **`4^k`**, subject to two exact constraints:

1. **Hashrate floor:** Locking difficulty at `M×` baseline requires averaging **at least `M×` baseline hashrate** across the final epoch (since `T_actual = T_target * D_curr / D_new` implies `H / H_0 = D_new / D_0`).
2. **Geometric hash cost:** Each additional epoch burns 4× more hashes while paying the same single epoch of block subsidies (`6,300 BSV` at `3.125 BSV`/block).

| Epochs (`k`) | Target Difficulty | Min Hashrate (Final Epoch) | Net Attacker Cost (After Subsidy) | First Retarget at `1x` Baseline |
|---|---|---|---|---|
| **1** | `4x` | `4x` baseline (`16x` takes 21h) | **~0 epochs** (break-even minus slippage) | **56 days** (112+ days if 50% unplug) |
| **2** | `16x` | `16x` baseline (`32x` takes 42h) | **`~3` epochs (`~18,900 BSV`)** | **224 days / 7.5 mo** (2.5–6 yr if 75%–90% unplug) |
| **3** | `64x` | `64x` baseline | `~18` epochs (`~113,400 BSV`) | ~2.5 years |
| **4** | `100x–256x` | `100x–256x` baseline | `~81` epochs (`~510,300 BSV`) | 3.8–9.8 years |

**Practical ceiling & attacker economics:** Pushing beyond 2 epochs (`16x`) is unnecessary—at `16x`, honest miner revenue drops **93.75%**, profit-driven miners unplug immediately, and the chain is already forced into an emergency hard fork. Note also that unlike a 51% double-spend, a `16x` freeze produces **no direct on-chain profit**; it is a disruption/sabotage vector (requiring external motivation or a short position), whereas the 1-epoch `4x` stall is near break-even and easily triggered either maliciously or accidentally.

### 2.3 Failure Cascade — and Why Difficulty Spikes Do Not Force Price Up

Under a completed `16x` freeze, the realistic kill mechanism is not infinite silence—it is a **forced emergency hard fork** followed by exchange delistings, node splits, or repeat attacks if the fork only resets difficulty without restoring EDAA.

A common misconception is that a `16x` jump in mining cost would force market price to `16x` and rescue miners organically. It does not:

- **Price leads difficulty, not the reverse:** Miners cannot compel buyers to pay 16× more; when production cost exceeds market price, miners shut off hardware (as observed repeatedly on BCH in late 2017 before `CW-144`).
- **Existing supply dwarfs issuance:** Roughly ~20M BSV already circulate vs. `~450 BSV/day` in normal new issuance (`<0.0025%`/day). Slowing issuance barely dents sellable supply on exchanges, while the attacker holds up to `12,600 BSV` freshly minted during the trap.
- **Deposit-halt squeezes do not save miners:** Suspended exchange deposits can trigger a temporary trapped-liquidity short squeeze *on a specific exchange* (which can backfire on an attacker holding a short), but because deposits are frozen, **miners cannot send newly mined coins to that exchange to capture the inflated price**.

### 2.4 Premature-Removal Operational Exposure

Hard-forking EDAA out while `s < 1%` also imposes immediate non-mining costs:

- **Certain flag-day SPV breakage:** Conforming SPV wallets and SDKs (Whitepaper Section 8 [1]; BRC-100 [8]) validate `nBits` locally and reject post-fork headers until upgraded; legacy/offline devices break permanently.
- **Multi-client consensus risk:** Bit-for-bit coordination across **BSV Node**, **Teranode**, **ARC**, **Pulse / Block Headers Service**, mining pools, and multi-language SDKs, plus permanent 4-regime header history (`2016 -> EDA -> CW-144 -> 2016`).
- **Exchange, merchant, and large-block friction:** Pre-fork deposit freezes, sticky 100+ confirmation thresholds (~2.8 days at 40-minute blocks; ~11 days at 160-minute blocks), deeper unconfirmed BEEF ancestor chains during droughts, and elevated orphan rates on gigabyte blocks during low-difficulty bursts.
- **Governance credibility:** Reopening a rule locked since 2017/2020 weakens enterprise confidence in a “set in stone” base layer and sets precedent for further invasive forks (such as premature post-quantum mandates [9]).

---

## 3. When Precisely EDAA's Function Is Complete

### 3.1 The Exact Thermodynamic Bound (`D_max / D_0 = 1 / s`)

Let `H_BSV` be BSV's sustained baseline hashpower, `H_ext` be all external SHA-256d hashpower, and `s = H_BSV / (H_BSV + H_ext)` be BSV's share of global SHA-256d hashpower.

Suppose **100% of global SHA-256d hashpower** (`H_global = H_BSV / s`) simultaneously mines BSV for an entire 2,016-block epoch starting at baseline difficulty `D_0`, then all external miners vanish at the retarget boundary:

```text
T_actual = T_target * (H_BSV / H_global) = s * T_target
D_new    = D_0 * min(4, T_target / T_actual) = D_0 * min(4, 1 / s)
```

Crucially, **`1 / s` is also the absolute multi-epoch ceiling**. Locking difficulty at `M * D_0` across *any* number of consecutive epochs requires averaging at least `M * H_BSV` during the final epoch, and total global SHA-256d hashpower is physically bounded by `(1 / s) * H_BSV`. Even an infinite-budget global cartel cannot push BSV's difficulty above `1 / s` times baseline.

| BSV Global SHA-256d Share (`s`) | External Ratio (`H_ext / H_BSV`) | Max Possible Difficulty Multiplier (`1 / s`) | Worst-Case Post-Retarget Block Time (at `1x` Baseline) | Worst-Case Recovery Epoch | Honest Revenue Dip |
|---|---|---|---|---|---|
| `< 1%` (Today) | `> 99x` | `4x` / epoch; `100x+` multi-epoch | **40 min (`4x`) / 160 min (`16x`)** | **56 d / 224 d** (years w/ exodus) | `-75%` / `-93.75%` |
| `25%` | `3.0x` | **`4.0x`** (full clamp still reachable) | 40.0 min | 56.0 days | `-75%` |
| `50%` | `1.0x` | **`2.0x`** (live 51% risk closes here) | 20.0 min | 28.0 days | `-50%` |
| `67%` | `0.5x` | **`1.5x`** | 15.0 min | 21.0 days | `-33%` |
| **`80%`** | **`0.25x`** | **`1.25x`** | **12.5 min** | **17.5 days** | **`-20%`** |
| **`90%`** | **`0.11x`** | **`1.11x`** | **11.1 min** | **15.6 days** | **`-10%`** |

### 3.2 Two-Part Objective Completion Criterion

EDAA's minority-survival function is **not** complete at `s = 25%` (where a 4x stall remains mathematically reachable), nor at `s = 50%` (where live 51% reorg risk closes operationally, `p > q`, yet external hashpower can still double difficulty for a month and the competing chain still holds the cumulative PoW lead).

**EDAA's function is precisely complete only when both conditions below hold simultaneously and durably:**

1. **Sustained Hashpower Dominance (`s >= 80%`, `H_ext <= 0.25 * H_BSV`):**
   Even in the theoretical worst case where 100% of external SHA-256d hashpower migrates onto BSV for an epoch and departs instantly, difficulty rises at most **`1.25x`** (12.5-minute blocks for 17.5 days, a temporary 20% revenue dip—well inside routine single-chain variance). At `s >= 90%`, the absolute worst-case perturbation drops to `1.11x` (11.1-minute blocks). External difficulty traps and profit-switching stalls become **physically impossible**.
2. **The Cryptographic Flippening (`W_BSV > W_BTC`):**
   BSV surpasses the competing chain in cumulative SHA-256d Proof-of-Work, eliminating the rival chain's structural ASIC and chainwork overhang and restoring single-chain PoW equilibrium. *(Consensus-divergence note: because BTC and BSV enforce incompatible rules—block-size limits, SegWit/Taproot vs. Genesis script and unbounded blocks, different DAA histories—`W_BSV > W_BTC` does not literally reorg incompatible BTC nodes onto BSV; it ends the external SHA-256d overhang.)*

```text
Stage 0: Minority Survival (s <= 25%, today <1%, W_BSV < W_BTC)
  |-- EDAA MANDATORY: absorbs >98% external SHA-256d volatility in ~24h
  |-- Live 51% reorg risk open (q > p); grow fee volume above locked consensus
  v
Stage 1 -> Stage 2: Operational Majority (s > 50% sustained, W_BSV < W_BTC)
  |-- Live 51% reorg risk OPERATIONALLY CLOSED (p > q => exponential (q/p)^z)
  |-- EDAA STILL TAPERING: external hash can still induce up to 2x (28d) lag
  v
Stage 3: FUNCTIONAL COMPLETION (s >= 80% sustained AND W_BSV > W_BTC)
  |-- Max external shock <= 1.25x (12.5-min blocks); difficulty traps impossible
  |-- Cumulative PoW overhang ended (Cryptographic Flippening)
  |-- EDAA's minority-survival function is PRECISELY COMPLETE
```

### 3.3 Completion Is a Precondition, Not an Automatic Mandate to Fork

Identifying precisely when EDAA's function ends answers *when removal becomes safe*, not *whether removal is required*:

- **Once Stage 3 is reached, `CW-144` runs smoothly anyway:** Under stable dominant hashpower (`s >= 80%`), `CW-144` tracks ~10-minute blocks with no minority-chain instability.
- **Removal still carries permanent SPV and governance costs:** Hard-forking back to 2,016 blocks at Stage 3 still breaks local `nBits` validation in every un-upgraded SPV wallet, adds a fourth permanent DAA epoch to header sync, and reopens a frozen consensus rule.
- **The sole post-completion rationale:** The only technical benefit left to weigh after Stage 3 is extending the unprofitable ramp-up window for *internal* classical selfish mining (from ~1 day to ~14 days [3, 4, 5]). Reaching Stage 3 is therefore a **strict necessary precondition** for ever considering retirement of EDAA—not a binding mandate to break SPV if `CW-144` imposes no live failure mode.

---

## 4. Conclusion

The function of **EDAA (`CW-144`)** is exact and bounded: it guarantees block-production liveness on a minority SHA-256d chain by absorbing external hashpower volatility within ~24 hours and denying profit-switchers or adversaries the months-long persistence multiplier of a 2,016-block retarget. It does not close 51% majority-hashrate risk—only sustained hashpower growth funded by transaction-fee volume does that.

Because the maximum difficulty shock external hashpower can impose is bounded strictly by `1 / s`, **EDAA's function is precisely complete only when BSV achieves both sustained SHA-256d dominance (`s >= 80%`, capping worst-case external shock at `<= 1.25x`) and the cryptographic flippening (`W_BSV > W_BTC`)**. Until both thermodynamic conditions hold durably, EDAA is performing live critical work; removing it beforehand trades zero Proof-of-Work gain for certain SPV breakage and severe liveness risk.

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
