# Hyperliquid Wallet Classification Taxonomy

## Core Principle

Daily order count alone is a noisy classifier. A market maker can place 100k+ orders/day with 99% cancels, while a whale can move nine figures in 3 clicks. Use **fills** as the primary frequency signal, then enrich with behavioral dimensions.

---

## Primary Archetypes (by daily fill count)

| Tier | Daily Fills | Archetype | Typical Tells |
|------|-------------|-----------|---------------|
| T0 | 0 | Dormant / Depositor | Balance but no fills; often HLP LP |
| T1 | 1 | Tourist / One-shot | Test tx, airdrop hunter, closing position |
| T2 | 2–5 | Manual Directional | ~100% taker, 1–2 symbols, BTC/ETH/HYPE skew |
| T3 | 6–20 | Active Retail / Degen | Taker-heavy, momentum & meme perps, leverage spikes |
| T4 | 21–100 | Semi-Pro / Manual Scalper | Mixed maker/taker, few symbols, discretionary |
| T5 | 101–500 | Systematic / Prop | >50% maker, multi-symbol, consistent schedule |
| T6 | 500+ fills **or** 5k+ orders | HFT / Market Maker | >95% maker, >95% cancel rate, sub-second quote life, many symbols, builder codes / post-only |

---

## Low-Frequency Cadence (sub-daily traders)

For traders where daily bucketing misses the pattern — use **30-day active days** instead.

| Cadence | 30d Active Days | Archetype |
|---------|-----------------|-----------|
| Inactive | 0 | Churned |
| Positional / Holder | 1–3 | LTF-agnostic, large size per entry |
| Swing | 4–10 | Multi-day holds, fewer symbols |
| Tactical | 11–20 | Most sessions |
| Daily Regular | 21–30 | See T2–T6 tiers above |

---

## Enrichment Signals

These dimensions resolve overlaps that fill count alone can't separate.

| Signal | How to Compute | MM Range | Retail Range |
|--------|---------------|----------|--------------|
| **Maker ratio** | maker_fills / total_fills | >0.95 | <0.10 |
| **Cancel ratio** | cancels / placed_orders | >0.95 | <0.30 |
| **Quote half-life** | median(cancel_time - place_time) | <1s | minutes–hours |
| **Position half-life** | median time position is non-zero | seconds–minutes | hours–days |
| **Notional/fill** | avg fill size | varies (large whales exist across tiers) | small right tail |
| **Symbol breadth** | distinct symbols traded | 10+ | 1–3 |
| **Builder code usage** | has builder_code in orders | common | rare |
| **Post-only flag** | post-only order ratio | high | low |
| **Vault participation** | HLP depositor / vault leader | segment separately | n/a |
| **Sub-account count** | distinct sub-accounts per master | 5–50 | 1 |

---

## Recommended SQL Bucketing

Extend the default order buckets to capture the MM/HFT tail (orders/day can reach 10⁵–10⁶):

```sql
bucketed AS (
    SELECT
        multiIf(
            daily_orders = 0,          'T0_dormant',
            daily_orders = 1,          'T1_oneshot',
            daily_orders <= 5,         'T2_manual',
            daily_orders <= 20,        'T3_active_retail',
            daily_orders <= 100,       'T4_semi_pro',
            daily_orders <= 500,       'T5_systematic',
            daily_orders <= 5000,      'T6_algo',
                                       'T7_mm_hft'
        ) AS order_bucket,
        daily_orders
    FROM wallet_daily_orders
)
```

### Final label logic (intersection)

```
T7_mm_hft  AND  maker_ratio > 0.90  AND  symbols >= 5   → confirmed MM
T7_mm_hft  AND  maker_ratio < 0.30                       → sniper / liquidation bot
T5         AND  cancel_ratio > 0.80                       → algo with partial quoting
T2         AND  notional_per_fill > $500k                → whale / OTC-style manual
```

---

## Notes

- **Orders vs Fills**: Using `daily_orders` overcounts MMs (they spam); using `daily_fills` undercounts MMs (their quotes often don't fill). Use orders for tier assignment, fills for behavioral profiling.
- **HLP depositors** should be segmented out before applying this taxonomy — they hold balance and receive passive yield but are not active traders.
- **TWAP users** appear as T5–T6 by order count but are systematic retail / institutional, not HFT — distinguish via TWAP order type flag.