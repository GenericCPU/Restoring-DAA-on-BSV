# Keeping EDAA vs. Restoring Satoshi's 2,016-Block DAA Now

**Author:** Brandon Cryderman (`@GenericCPU`)  
**Date:** December 2026  
**License:** CC BY 4.0 International  
**Repository:** https://github.com/GenericCPU/case-against-switching-daa

---

## The Point in Plain English

This paper documents two conclusions about BSV's Difficulty Adjustment Algorithm (**EDAA** / `CW-144`, the 144-block rule added in 2017) versus **Satoshi's original 2,016-block retarget**:

1. **The Original Conclusion (Subsidy View):** Keep EDAA until BSV controls most SHA-256d hashrate (`>= 80%` and more total work than BTC). Otherwise, external miners can spike difficulty `4x` to `16x`, wipe out miner pay, and stall the chain for months.
2. **The Logical Conclusion (Fee View):** BSV is meant to run on **transaction fees**, not stay dependent on the block subsidy. If real businesses are operating on top of BSV and paying fees, **blocks will get mined** even if difficulty spikes—because slower blocks just collect more fees. And since changing block-header rules becomes almost impossible once the network is huge, **the logical move is to restore Satoshi's 2,016-block DAA now, while the network is small, so we never have to change it later.**

---

## 1. The Original Conclusion: Why Keep EDAA?

BSV currently uses **EDAA (`CW-144`)**, which adjusts mining difficulty every block based on the last 144 blocks (~24 hours). Satoshi's original Bitcoin rule adjusts difficulty every **2,016 blocks** (~14 days), capped at `0.25x` down or `4x` up per period.

Because BSV currently holds `<1%` of global SHA-256d hashrate, the original analysis reached a clear defensive conclusion:

- **Profit-switching stalls (`4x`):** If external miners jump onto BSV for a few days, finish a 2,016-block period early, and leave, difficulty jumps **4x**. Regular BSV miners suddenly face **40-minute blocks for 56 days** and a **75% drop in daily pay**. If half of them turn off their machines, recovery stretches to **112 days**.
- **Multi-period traps (`16x`):** A coordinated miner can push difficulty up **16x** across two periods (at a net cost of roughly `18,900 BSV` today). Regular miners see a **93.75% drop in daily pay**, unplug, and the chain stalls for **months or years** unless an emergency hard fork rescues it.
- **Original threshold to remove EDAA:** Keep EDAA until BSV holds **`>= 80%` of global SHA-256d hashrate** (so even 100% of external miners can only nudge difficulty by `1.25x`) **and** overtakes BTC in cumulative Proof-of-Work (`W_BSV > W_BTC`).

### The Hidden Assumption in the Original Conclusion

Every single stall scenario above assumes one thing: **miners are paid almost entirely by the fixed block subsidy** (`3.125 BSV` per block).

Under a fixed block subsidy, pay is **per block**. If blocks slow down by `4x`, daily pay drops by `75%`. If blocks slow down by `16x`, daily pay drops by `93.75%`. Miners go unprofitable, shut down, and blocks stop getting mined.

---

## 2. The Simple Shift: Fees Change Everything

BSV's entire purpose is to move off the block subsidy and run on **transaction fees from unbounded blocks**. Once BSV is not entirely subsidy-dependent, the stall math breaks down:

- **Subsidies pay per block.** Slower blocks = less money per day.
- **Transaction fees pay over time.** With no artificial block-size cap, every block sweeps all waiting transactions from the mempool.

That leads to one simple fact: **if businesses are operating on top of BSV and paying fees, blocks will get mined.**

Here is why:

1. **Slower blocks hold more fees.** If difficulty spikes `4x` and blocks take 40 minutes instead of 10, four times as many business transactions accumulate before the next block is found. That block pays **4x as much in fees**. Daily fee revenue stays the same (`1/4` as many blocks × `4x` fees per block = `1x` daily pay). Even if blocks take hours, fees keep stacking up in the mempool until mining the next block is worth the electricity.
2. **Miners do not need to quit.** Because daily fee income stays intact as long as businesses keep transacting, honest miners do not face a 75%–94% revenue collapse.
3. **Swarming in stops paying extra.** Under subsidies, external miners could jump in, mine blocks `4x` faster, and collect `4x` more daily coins. Under fees, mining `4x` faster does not create `4x` more business activity—it just splits the same day's fees across `4x` as many blocks. The profit-switching windfall disappears.
4. **Low-difficulty bursts disappear too.** If difficulty drops to `0.25x`, blocks arrive `4x` faster but each block holds only `1/4` of the fees. There is no cheap discount to swarm.

---

## 3. The Logical Conclusion: Change It Now So We Never Change It Later

Put two facts together:

1. **Changing the DAA later gets harder every day.** The DAA is built into block-header validation (`nBits`). Every node, mining pool, exchange, wallet, and SPV app checks it. When the ecosystem is small, everyone can coordinate a single clean upgrade. Once millions of wallets, hardware devices, and global businesses rely on BSV, changing header validation breaks too much of the world—meaning **waiting until global adoption effectively locks EDAA in forever**.
2. **Fee-paying businesses make Satoshi's 2,016-block rule work.** If BSV is actually going to depend on transaction fees—not subsidies—then real business traffic keeps blocks getting mined without needing EDAA as a permanent crutch.

**Logical conclusion:** If Satoshi's original 2,016-block DAA is the permanent rule Bitcoin is supposed to run on, **remove EDAA now while the network is still small enough to change cleanly**, so block-header rules are set in stone once and never have to be changed again.

---

## 4. What Still Holds True (No Illusions)

Keeping the argument simple also means being honest about what does not magically vanish overnight:

- **Today is still a transition period:** Right now, the `3.125 BSV` block subsidy is still most of the block reward, and BSV is `<1%` of global SHA-256d hashrate. Until business fee volume grows large enough to outweigh the subsidy, a difficulty spike or a money-losing sabotage attack can still slow down confirmation times.
- **No DAA stops a 51% attack:** Neither EDAA nor Satoshi's 2,016-block rule prevents a majority-hashrate reorg. Only winning majority hashrate (`W_BSV > W_BTC`) closes that risk.
- **Businesses are the foundation:** The whole case rests on real businesses operating on top of BSV and generating steady fee volume. Without fee-paying usage, the chain stays subsidy-dependent and the original conclusion still applies.

---

## 5. Original Conclusion vs. Logical Conclusion

| Question | Original Conclusion (Subsidy View) | Logical Conclusion (Fee View) |
|---|---|---|
| **What pays miners?** | Mostly the fixed per-block subsidy (`3.125 BSV`) | Transaction fees from businesses using unbounded blocks |
| **What happens if difficulty jumps `4x`?** | Daily miner pay drops 75%; miners unplug; chain stalls for months | Slower blocks collect `4x` more fees each; daily fee pay holds; **blocks still get mined** |
| **Can external miners farm fast blocks?** | Yes—faster blocks mint more subsidy per day | No—faster blocks just split the same day's business fees |
| **When should EDAA be removed?** | Wait until `>= 80%` hashrate and `W_BSV > W_BTC` | **Now**, while the ecosystem is small enough to update headers cleanly |
| **Long-term result** | Safe during subsidy era, but waiting makes changing headers later nearly impossible | Takes the transition risk early, locks Satoshi's 2,016-block rule permanently, and never changes consensus again |

---

## References

1. S. Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System*, October 2008, https://bitcoin.org/bitcoin.pdf.
2. Bitcoin Cash Network Upgrade Specification, *November 13, 2017 Difficulty Adjustment Algorithm Specification (`CW-144`)*, 2017.
3. Bitcoin SV Node Team, *Genesis Upgrade Specification*, February 2020.
4. BSV Association, *BRC-62 (BEEF)* and *BRC-100*, https://github.com/bsv-blockchain/BRCs.
