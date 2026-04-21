# Data Storytelling Angles: Hyperliquid Smart Money vs Retail

Creative angles for behavioral analysis of traders using execution structure signals.

---

## **1. "The Liquidation Trap"**
Do retail traders get caught in predictable liquidation cascades while smart money uses them as entry signals? 

**Story:** Compare fill timing before/after liquidation events across wallet tiers. Do T2–T3 retailers trade *into* liquidations while T6+ traders scale in on the cascade? 

**Hypothesis:** T5+ have position half-life extending across liquidation spikes; T1–T3 collapse (exit at lows).

---

## **2. "The Maker Rebellion"**
Are high-frequency market makers genuinely providing liquidity or gaming meme coins? 

**Story:** Segment MM wallets (high maker ratio, low symbol breadth, concentrated on HYPE/DOGE) vs institutional MMs (multi-symbol, consistent delta hedging, overnight positions). Does retail pay more in fees to "get filled" by these concentrated MMs? 

**Callout:** "80% of HYPE volume is recycled between 3 wallets."

---

## **3. "The TWAP Paradox"**
TWAP is supposed to be institutional discipline—but what if retail is faking it? 

**Story:** Bin TWAP wallets by order size and slippage tolerance. Find "fake TWAPs" (cancelled after 1 execution, or executed at 99% limit fills). Then show: institutional TWAPs (90%+ limit fills, multi-day holds) vs retail pseudo-TWAPs (orphaned mid-execution). 

**Narrative:** "30% of 'systematic' entries are actually manual panic buys masked as algos."

---

## **4. "The Funding Rate Arbitrageur"**
Who's actually capturing basis and funding rate volatility? 

**Story:** Track wallet behavior *across* spot + perp contracts. Show T5+ wallets that move volume into perps during high positive funding (arbitrage play), then flip to spot when funding inverts. Compare realized PnL vs retail (who trades *against* funding flows). 

**Callout:** "Smart money earns $X in funding while retail loses $Y."

---

## **5. "The Symbol Breadth Moat"**
Multi-symbol presence = edge. 

**Story:** Create a "portfolio complexity score" (symbol breadth + average position half-life + cancel ratio). Tier wallets by this score. Then show: high-complexity wallets have lower slippage, higher fill sizes, and better realized PnL on winners. Retail (single-symbol, high cancel ratio) has execution quality 30% worse. 

**Narrative:** "The smartest money plays portfolio hedging, not single-coin convictions."

---

## **Questions to Sharpen These**

- Do you have realized PnL data per wallet? (Unlocks the "arbitrageur" and "complexity moat" angles)
- How granular is your TWAP data? (Are you tracking limit fill % and execution timing?)
- How many wallets are you working with, and what's the time window? (Determines statistical power for claims)
