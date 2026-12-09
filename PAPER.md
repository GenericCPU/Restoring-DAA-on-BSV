# Risk Profile: Reverting BSV from `CW-144` to Satoshi's 2,016-Block DAA

**Author:** Brandon Cryderman (`@GenericCPU`)  
**Date:** December 2026  
**License:** CC BY 4.0 International  
**Repository:** https://github.com/GenericCPU/case-against-switching-daa  
**Scope:** Technical, Economic, Operational, and Consensus Risk Profile for Switching BSV's Difficulty Adjustment Algorithm

---

## Summary

This document profiles the actual risks of hard-forking BSV from its current 144-block Difficulty Adjustment Algorithm (`CW-144`, active since November 2017) back to Satoshi Nakamoto's original 2,016-block retarget while BSV holds `<1%` of global SHA-256d hashpower.

| Risk Category | Severity Today (`<1%` SHA-256d) | Primary Mechanism |
|---|---|---|
| **SPV Header-Validation Breakage** | **Certain (Flag-Day)** | Local `nBits` checks in conforming SPV wallets and SDKs reject post-fork headers until updated |
| **Natural Profit-Switching Stalls** | **High** | A 4x external hashrate influx across an epoch locks 40-minute blocks for ~56 days (longer if honest miners unplug) |
| **Boom-and-Bust Epoch Cycling** | **High** | Low-difficulty epochs (`0.25x`) are drained in days by switchers, snapping difficulty back up 4x |
| **Exchange & Settlement Friction** | **High** | Pre-fork deposit freezes, sticky confirmation hikes (100+ blocks), and multi-day settlement during droughts |
| **Consensus & Chain-Split Exposure** | **High (Transition)** | Multi-client hard fork across BSV Node, Teranode, ARC, pools, and SPV libraries; seam bugs split the chain |
| **Protocol-Stability Credibility** | **High (Structural)** | Reopening a rule locked since 2017/2020 weakens enterprise confidence in a frozen base layer |
| **Adversarial Difficulty-Trap DoS** | **Moderate–High (Conditional)** | 1-epoch (`4x`) trap is near break-even (56–112+ day slowdown); 2-epoch (`16x`) freeze costs `~18,900 BSV` net and can stall the chain for 7.5+ months |
| **Large-Block Burst Orphans** | **Moderate** | Rapid-fire blocks during low-difficulty booms raise orphan rates on multi-megabyte/gigabyte blocks |
| **Majority-Hashrate Reorg Exposure** | **Unchanged (Critical)** | Reverting to 2,016 blocks adds zero hashpower; live 51% risk closes only above 50% sustained SHA-256d share |

---

## 1. Baseline: Current DAA vs. Proposed Target

BSV's Difficulty Adjustment Algorithm sits inside block-header validation (`GetNextWorkRequired`). Every node, miner, and SPV header verifier must compute the exact same `nBits` target for every block.

| Parameter | `CW-144` (Current BSV) | Satoshi's 2,016-Block Retarget |
|---|---|---|
| **Activation / History** | Block `504,031` (Nov 2017); retained through 2018 split and 2020 Genesis [2, 7] | Genesis (2009) [1]; replaced on BCH/BSV after 2017 EDA failures [6] |
| **Adjustment Frequency** | Every block (trailing 144-block window, ~24h) | Every 2,016 blocks (~14 days at 10-minute spacing) |
| **Clamping & Timestamps** | Timespan clamped `[0.5d, 2d]`; median-of-3 endpoints | Timespan clamped `[0.25x, 4x]` per epoch |
| **Design Assumption** | Survival alongside a larger competing SHA-256d chain | Single dominant SHA-256d chain |
| **BSV Production Record** | ~9 years live across hash war, halvings, 2021 reorgs, GB blocks; zero halts | Never operated on a `<1%` minority SHA-256d chain without stalls |
| **Classical Selfish-Mining Window** | Hours to ~1 day before difficulty adjusts downward | Up to ~14 days before difficulty adjusts downward [3, 4, 5] |

**Honest trade-off note:** Satoshi's 2,016-block retarget has two real advantages *on a dominant single chain*: low sensitivity to short-term timestamp skew, and a multi-week unprofitable ramp-up window for classical selfish mining [3, 4, 5]. Those properties depend on stable, non-switching hashpower. On a `<1%` minority chain sharing ASICs with a >98% external pool, the risk profile changes fundamentally.

---

## 2. Technical and Economic Risk Profile

### 2.1 Natural Profit-Switching Stalls (Severity: High)

Over 98% of global SHA-256d ASICs mine outside BSV. That external capacity is effectively unbounded relative to BSV's baseline hashrate and switches automatically on small moves in BTC/BSV price or BTC fees.

Under a 2,016-block retarget, no attacker is needed to trigger a severe stall:

- **Trigger:** A BSV price rally or BTC fee drop pulls `>=4x` baseline hashrate onto BSV across a 2,016-block epoch (`<=3.5` days). Difficulty clamps up **4x** at the retarget boundary.
- **Aftermath:** Once price or fees normalize, switchers return to BTC immediately. Honest baseline hashpower (`1x`) now faces `4x` difficulty: average block time jumps from 10 minutes to **40 minutes**, requiring **56 days** (`2,016 * 40 min`) to reach the next retarget.
- **Miner capitulation feedback:** Honest miner daily revenue drops **75%** while power costs stay fixed. If half of honest miners unplug, average block spacing stretches to **80 minutes** and recovery extends to **112 days** (~3.7 months).

### 2.2 Boom-and-Bust Epoch Cycling (Severity: High)

The inverse happens after any prolonged drought forces a `0.25x` difficulty drop:

- External profit-switching pools rush into a 4x discount and mine all 2,016 blocks in days instead of two weeks.
- Block-subsidy issuance accelerates, and the next retarget snaps difficulty right back up by **4x**—starting another multi-week drought.
- Instead of smooth 10-minute cadence, a minority chain oscillates between multi-day bursts and multi-month troughs (a slower, harder-to-escape echo of the 2017 EDA dynamics [6]).

### 2.3 Adversarial Difficulty-Trap DoS (Severity: Moderate–High, Conditional)

A malicious or competitor-funded pool cannot trigger a 4x retarget merely by appearing at the end of an epoch; it must mine through an entire 2,016-block epoch in `<=3.5` days. Quantifying the exact cost clarifies both the real threat and its limits (assuming the `3.125 BSV` subsidy, or `6,300 BSV` per 2,016-block epoch):

| Attack Scenario | Hashrate & Duration | Attacker Cost vs. Revenue | Resulting Chain Impact |
|---|---|---|---|
| **1-Epoch (`4x`) Trap** | `16x` BSV baseline (~1–2% of BTC) for **21 hours** | Spends ~1 epoch of hashes; collects most of `6,300 BSV` subsidy (**near break-even**, minus slippage/spread) | **40-min blocks for 56 days** at `1x` baseline (**112+ days** if half of honest miners unplug); painful, survivable by committed miners |
| **2-Epoch (`16x`) Freeze** | Adds 1 epoch at `4x` difficulty: `32x` baseline (~2–3% of BTC) for **42 hours** | Spends `4` epochs of hashes, earns `1` back -> net cost **`~18,900 BSV`** (`3` epochs) | **160-min blocks for 224 days (7.5 months)** at `1x` baseline; honest revenue drops **93.75%**; if 75% unplug, recovery exceeds **2 years**, forcing an emergency hard fork |

**Key structural difference vs. `CW-144`:** Under `CW-144`, keeping the chain stalled requires continuous hashpower spend—the chain recovers within ~24 hours once the attacker stops. Under `2,016`, a **2-day burst** turns the protocol's own retarget window into a months-long freeze at zero ongoing cost.

**Honest caveat:** Unlike a 51% double-spend, the `16x` freeze yields no direct on-chain profit on its own; an attacker needs external motivation (a short position or competitor funding). Committed miners willing to run at a 75%–94% loss can also keep the chain from halting completely, though at multi-hour block times.

### 2.4 Consensus Fragility, Chain Splits, and Large-Block Orphans

- **Multi-client hard-fork surface (High during transition):** Production validation spans **BSV Node** (C++), **Teranode** (Go), **ARC**, **Block Headers Service / Pulse**, mining pools, and SPV SDKs across TypeScript, Go, Rust, Python, Swift, and Kotlin. All implementations must match bit-for-bit on activation height, epoch indexing (including whether Bitcoin's original 2,015-interval off-by-one quirk is reproduced), and `powLimit` clamping. Every syncing node and SPV client also inherits permanent multi-regime sync logic (`2016 -> EDA -> CW-144 -> 2016`).
- **Split risk (High if contentious or buggy):** Any un-upgraded pool or subtle client bug fractures thin honest hashpower across two chains, lowering the cost of 51% attacks on both.
- **Large-block orphan risk (Moderate):** During low-difficulty boom epochs when external pools mine rapid back-to-back blocks, propagation time becomes a larger fraction of block spacing, raising orphan rates for honest miners building multi-megabyte to gigabyte Teranode blocks.
- **Majority-hashrate reorg risk (Unchanged — Critical):** Switching to 2,016 blocks adds zero SHA-256d hashpower. An external pool holding ~2% of BTC's hashpower can still privately out-mine and reorg BSV under either DAA.

---

## 3. Operational Impact Profile: Businesses, Developers, and Users

| Stakeholder | Transition Impact | Post-Switch Operational Exposure |
|---|---|---|
| **Exchanges & Custodians** | Mandatory node upgrades; deposit/withdrawal freezes | Sticky confirmation limits (100+ blocks); at 40-min blocks, 100 confs takes **~2.8 days** |
| **Merchants & Processors** | Transition pauses; tighter zero-conf limits | Multi-hour mempool windows during stalls increase double-spend exposure |
| **Wallets & SPV/SDK Teams** | **Certain flag-day break:** local `nBits` header checks fail until patched | Permanent multi-DAA validation code; stranded offline or legacy devices |
| **App & Overlay Builders** | Forced audits across ARC, Teranode, indexers, `nLockTime`/`nSequence` | Engineering time diverted from product and scaling to consensus maintenance |
| **End Users** | Frozen exchange transfers; broken un-upgraded SPV wallets | Multi-hour confirmation waits during high-difficulty troughs |
| **Honest Miners** | Pool/template rewrites; activation orphan risk | 75%–94% revenue drops during stalls; higher orphan rates during booms |

### 3.1 Settlement Reliability and Exchange Friction

Exchanges treat minority-chain hard forks as high-risk events: deposits and withdrawals suspend ahead of activation, and confirmation requirements often rise to 100+ blocks and stay there. During a 40-minute post-retarget trough, a 100-confirmation policy stretches settlement from ~16 hours to nearly **3 days** (and **11 days** under a `16x` trough).

### 3.2 Zero-Conf, Merchant UX, and BEEF/SPV Finality

Commercial BSV payments rely on instant zero-conf acceptance under the honest-miner **First-Seen Rule** (no RBF), cleared promptly by mined blocks. In **BRC-62 BEEF** and **BRC-100** SPV wallets [8], transactions carry Merkle proofs anchored to mined headers. During multi-hour droughts, unconfirmed ancestor chains grow deep, BEEF payloads bloat, verification slows, and longer unconfirmed windows force merchants to add holding delays.

### 3.3 Certain Flag-Day SPV Breakage

Conforming SPV clients (Whitepaper Section 8 [1]; BRC-100 [8]) validate the block header chain locally—including verifying each header's `nBits` target against consensus rules. Changing the DAA breaks every un-upgraded mobile wallet, desktop client, hardware signer, SDK (`@bsv/sdk` and native ports), and header service on flag day. Repeated consensus header changes also push developers toward centralized header APIs that skip local `nBits` checks, degrading SPV security.

### 3.4 Protocol-Stability Credibility

Enterprises evaluating BSV price in its commitment to a **frozen base protocol** (“set in stone”). Reopening a consensus rule that has run cleanly since 2017 establishes that base rules remain subject to social or developer intervention—raising governance uncertainty for multi-year commercial integrations and setting precedent for future invasive forks (such as premature post-quantum mandates [9], script changes, or checkpoints).

---

## 4. Risk-Reward Classification

Evaluating a change from `CW-144` to 2,016 blocks as a system-level risk trade-off separates two categories of work:

- **Non-consensus engineering (positive net risk delta):** Work such as **Teranode**, **ARC**, **BRC-62 / BRC-100** SPV wallets, and **BRC-264 / BRC-265** wallet hygiene improves throughput, UX, and custody security with zero hard-fork or SPV breakage.
- **Reverting to 2,016 blocks at `<1%` SHA-256d share (negative net risk delta):** Reinstating Satoshi's 2009 parameter is driven by originalist alignment rather than a minority-chain defect in `CW-144`. Its main theoretical benefit (longer selfish-mining ramp-up) only materializes under dominant single-chain hashpower, whereas its costs—flag-day SPV breakage, exchange disruption, multi-week stall exposure, and lost “set in stone” certainty—arrive immediately and with zero Proof-of-Work gain.

---

## 5. Nakamoto Consensus Boundary Conditions

### 5.1 Structural Limit of a Shorter Proof-of-Work Fork

In Sections 4 and 11 of the Bitcoin Whitepaper [1], Satoshi defined consensus around the heaviest cumulative Proof-of-Work chain. Letting `p` be honest hashpower share and `q` be external attacker share (`p + q = 1`), the catch-up probability `q_z` from `z` blocks behind is:

```text
q_z = 1          if p <= q
q_z = (q / p)^z  if p > q
```

- When **`p > q`**, attack probability decays exponentially with depth `z`.
- When **`q > p`**, catch-up probability is **`1`** for any finite depth `z`.

Bitcoin was not designed to safely sustain a permanent fork on a shorter Proof-of-Work chain. No retarget period alters `p` or `q`. Alternative workarounds—rolling checkpoints, social finality, or changing the PoW algorithm—either replace Proof-of-Work with trusted authority or sever the shared `SHA-256d` security substrate.

### 5.2 Operational vs. Terminal Closure Thresholds

Closing the majority-hashrate risk profile requires crossing **two distinct thermodynamic thresholds**:

1. **Operational Threshold — Sustained Instantaneous Hashrate Majority (`H_BSV > 50%` of global SHA-256d):**
   The **live 51% reorg threat closes operationally** as soon as sustained live hashpower on BSV exceeds 50% of global SHA-256d—even *before* cumulative work flips. Once `p > q` holds sustainably, new blocks regain exponential confirmation security `(q / p)^z`.
2. **Terminal Threshold — The Cryptographic Flippening (`W_BSV > W_BTC`, Heaviest Cumulative Proof-of-Work):**
   Even after passing 50% live hashrate, the competing chain initially retains the larger cumulative PoW total and entrenched ASIC footprint. **The cryptographic flippening**—overtaking cumulative Proof-of-Work (`W_BSV > W_BTC`)—is the **terminal threshold** that ends the competing chain's structural ASIC and chainwork overhang and establishes BSV as the single heaviest SHA-256d chain.

**Consensus-divergence note:** Because BTC and BSV enforce incompatible consensus rules (block-size limits, SegWit/Taproot vs. Genesis script and unbounded blocks, different DAA histories), `W_BSV > W_BTC` does **not** literally reorg incompatible BTC nodes onto BSV—BTC nodes reject BSV blocks regardless of work. “Completing our re-org” refers to **overtaking cumulative Proof-of-Work and eliminating the minority-hashrate overhang** across shared `SHA-256d`.

```text
Tier 0: Minority SHA-256d Regime (q >> p, W_BSV < W_BTC)
  |-- Live 51% reorg vector OPEN; 2,016-block DAA introduces multi-week stall risk
  |-- Hard-forking DAA breaks SPV and 'set in stone' trust while adding 0 H/s
  v
Locked Protocol + Non-Consensus Scaling & Commercial Volume
  |-- Miner revenue = Block Subsidy + sum_{i=1..N}(Fee_i) (Whitepaper Sec. 6)
  |-- As subsidies halve, sustained hashrate follows aggregate fee volume
  v
Tier 1 (Operational): Sustained >50% Instantaneous SHA-256d Hashrate (H_BSV > 50%)
  |-- Flips q > p to p > q; live 51% reorg risk OPERATIONALLY CLOSED
  v
Tier 2 (Terminal): THE CRYPTOGRAPHIC FLIPPENING (W_BSV > W_BTC)
  |-- Heaviest cumulative SHA-256d PoW achieved (does not literally reorg
  |   incompatible BTC nodes; ends structural ASIC/chainwork overhang)
  |-- Single-chain PoW equilibrium restored
```

### 5.3 Thermodynamic Regime Matrix

| Regime | Observable PoW State | 2,016-Block DAA Viability | Risk-Minimizing Posture |
|---|---|---|---|
| **Tier 0 (Current: Minority PoW)** | `H_BSV << 50%`; `W_BSV < W_BTC` | **Not viable:** exposed to 56–224+ day stalls and boom-bust cycling | Keep `CW-144` locked; absorb variance in ARC/BEEF/SPV; use work-based risk metrics; grow fee volume |
| **Tier 1 (Sustained >50% Hashrate)** | `H_BSV > 50%` sustained; `W_BSV` catching up | **Premature:** live 51% risk operationally closed, but fork still risks disrupting convergence | Keep `CW-144` locked through PoW convergence |
| **Tier 2 (Post-Flippening)** | **`W_BSV > W_BTC`** (heaviest cumulative PoW) | **Viable in principle**, but unnecessary: under stable dominant hashrate `CW-144` already runs smoothly | Structural overhang terminally closed; avoid breaking SPV without overwhelming necessity |

---

## 6. Conclusion

On a `<1%` minority SHA-256d chain, reverting from `CW-144` to Satoshi's 2,016-block retarget carries a sharply negative risk profile: certain flag-day SPV breakage, exchange disruption, loss of “set in stone” credibility, high exposure to natural 56+ day profit-switching stalls, and a conditional `~18,900 BSV` 2-epoch freeze vector—with zero improvement to majority-hashrate reorg security.

Satoshi's 2,016-block retarget is viable only in a dominant single-chain Proof-of-Work regime. Under Nakamoto consensus, live 51% reorg risk closes operationally once sustained instantaneous SHA-256d hashpower exceeds 50%, and the competing chain's structural overhang ends at **the cryptographic flippening** (`W_BSV > W_BTC`). Until then, keeping `CW-144` locked and building fee-generating utility above consensus minimizes total system risk.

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
