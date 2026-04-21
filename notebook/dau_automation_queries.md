# DAU & Automated Wallet Queries

Queries against `hyperliquid.raw_node_fills_by_block`. Reviewed for double-counting, TWAP false-positives, and scan cost.

---

## 1. Daily Active Wallets

One row per day. A wallet counts as active if it had at least one fill that day.

**Note:** `fill_id` is shared between both sides of a match (buyer + seller each get a row).
`uniqExact(fill_id)` gives true trade count at the market level; `count(*)` is the per-wallet row count (≈2× trades).

```sql
SELECT
    utc_fill_dt,
    uniqExact(wallet_address)   AS daily_active_wallets,
    uniqExact(fill_id)          AS total_trades,          -- market-level, deduped
    count(*)                    AS total_fill_rows,       -- raw rows (2× trades due to buyer+seller)
    uniqExact(order_id)         AS total_orders
FROM hyperliquid.raw_node_fills_by_block FINAL
WHERE utc_fill_dt >= today() - 90    -- bound the scan; adjust as needed
GROUP BY utc_fill_dt
ORDER BY utc_fill_dt DESC
```

---

## 2. Automated Wallets (≥50 trade intents per day)

One row per wallet-day where the wallet had ≥50 independent trade intents.

**Two definitions of "trade" are provided — pick one based on your goal:**

### Option A — Intent-based (recommended for automation detection)

Collapses all sub-orders of a single TWAP into one "intent". Prevents institutional TWAP users from being false-flagged as bots.

Liquidations excluded: a wallet being force-liquidated across many positions in one day is not automated behavior.

```sql
SELECT
    utc_fill_dt,
    wallet_address,
    uniqExact(
        (twap_id IS NOT NULL, coalesce(twap_id, order_id))
    )                                   AS daily_trade_intents,  -- TWAP = 1 intent
    uniqExact(order_id)                 AS daily_raw_orders,     -- for reference
    count(*)                            AS daily_fills,
    round(sum(size * price), 2)         AS daily_volume,
    uniqExact(coin)                     AS coins_traded,
    uniqExact(twap_id)                  AS distinct_twaps
FROM hyperliquid.raw_node_fills_by_block FINAL
WHERE utc_fill_dt >= today() - 90
  AND fill_type NOT LIKE 'Liquidated%'  -- exclude liquidation rows
GROUP BY utc_fill_dt, wallet_address
HAVING daily_trade_intents >= 50
ORDER BY utc_fill_dt DESC, daily_trade_intents DESC
```

The tuple `(twap_id IS NOT NULL, coalesce(twap_id, order_id))` namespaces TWAP IDs from regular order IDs so numerically identical values don't collide.

### Option B — Order-based (raw signal, includes TWAP slices)

Use this if you specifically want to catch frameworks that generate high order volume regardless of whether they use TWAP packaging.

```sql
SELECT
    utc_fill_dt,
    wallet_address,
    uniqExact(order_id)                 AS daily_orders,
    count(*)                            AS daily_fills,
    round(sum(size * price), 2)         AS daily_volume,
    uniqExact(coin)                     AS coins_traded,
    countIf(twap_id IS NOT NULL)        AS twap_fills,
    countIf(order_crossed_spread_flg)   AS aggressive_fills
FROM hyperliquid.raw_node_fills_by_block FINAL
WHERE utc_fill_dt >= today() - 90
  AND fill_type NOT LIKE 'Liquidated%'
GROUP BY utc_fill_dt, wallet_address
HAVING daily_orders >= 50
ORDER BY utc_fill_dt DESC, daily_orders DESC
```

---

## 3. Automation Share of DAW (Combined View)

What fraction of daily active wallets behave as bots? Uses the intent-based definition.

```sql
WITH daily AS (
    SELECT
        utc_fill_dt,
        wallet_address,
        uniqExact(
            (twap_id IS NOT NULL, coalesce(twap_id, order_id))
        ) AS daily_trade_intents
    FROM hyperliquid.raw_node_fills_by_block FINAL
    WHERE utc_fill_dt >= today() - 90
      AND fill_type NOT LIKE 'Liquidated%'
    GROUP BY utc_fill_dt, wallet_address
)
SELECT
    utc_fill_dt,
    count(*)                                                        AS daily_active_wallets,
    countIf(daily_trade_intents >= 50)                              AS automated_wallets,
    countIf(daily_trade_intents >= 500)                             AS hft_wallets,
    round(countIf(daily_trade_intents >= 50)  / count(*) * 100, 2) AS automated_share_prct,
    round(countIf(daily_trade_intents >= 500) / count(*) * 100, 2) AS hft_share_prct
FROM daily
GROUP BY utc_fill_dt
ORDER BY utc_fill_dt DESC
```

---

## 4. Order-Count Distribution (Threshold Calibration)

Run this before committing to any automation threshold. It shows how wallet-days are distributed across order-count buckets over the last 7 days — revealing where the natural break between retail and bot behavior actually sits.

```sql
-- Step 1: count distinct orders per wallet per day (liquidations excluded)
WITH wallet_daily_orders AS (
    SELECT
        wallet_address,
        utc_fill_dt,
        uniqExact(order_id) AS daily_orders
    FROM hyperliquid.raw_node_fills_by_block FINAL
    WHERE utc_fill_dt >= today() - 7
      AND fill_type NOT LIKE 'Liquidated%'
    GROUP BY wallet_address, utc_fill_dt
),

-- Step 2: assign each wallet-day to a readable bucket
bucketed AS (
    SELECT
        multiIf(
            daily_orders = 1,       '1',
            daily_orders <= 5,      '2-5',
            daily_orders <= 10,     '6-10',
            daily_orders <= 50,     '11-50',
            daily_orders <= 200,    '51-200',
            daily_orders <= 500,    '201-500',
                                    '500+'
        ) AS order_bucket,
        daily_orders
    FROM wallet_daily_orders
)

-- Step 3: aggregate bucket counts and compute share of total wallet-days
SELECT
    order_bucket,
    count()                                                AS wallet_days,
    round(count() / sum(count()) OVER () * 100, 2)        AS share_prct
FROM bucketed
GROUP BY order_bucket
ORDER BY min(daily_orders)
```

**How to read the output:** If, say, the `51-200` bucket jumps sharply in `wallet_days` relative to `11-50`, that gap is the natural automation boundary. Set your threshold at the lower edge of that jump rather than an arbitrary 50.

---

## 5. Spot vs Perp DAU Split

One row per day with separate active-wallet counts for spot and perpetual markets.

**Market classification** uses the `coin` naming convention:
- Spot: `coin LIKE '%/%'` (e.g., `PURR/USDC`) or `coin LIKE '@%'` (internal spot indices)
- Perp: all other coin values (bare tickers: `BTC`, `ETH`, …)

A wallet active in both markets on the same day is counted in both columns; `total_daw` counts it once.

```sql
SELECT
    utc_fill_dt,
    uniqExact(wallet_address)                                           AS total_daw,
    uniqExactIf(wallet_address, coin LIKE '%/%' OR coin LIKE '@%')     AS spot_daw,
    uniqExactIf(wallet_address, coin NOT LIKE '%/%' AND coin NOT LIKE '@%') AS perp_daw,
    round(spot_daw / total_daw * 100, 2)                               AS spot_share_prct,
    round(perp_daw / total_daw * 100, 2)                               AS perp_share_prct,
    uniqExactIf(fill_id,    coin LIKE '%/%' OR coin LIKE '@%')         AS spot_trades,
    uniqExactIf(fill_id,    coin NOT LIKE '%/%' AND coin NOT LIKE '@%') AS perp_trades
FROM hyperliquid.raw_node_fills_by_block FINAL
WHERE utc_fill_dt >= today() - 90
GROUP BY utc_fill_dt
ORDER BY utc_fill_dt DESC
```

**Note on `total_daw` vs query 1:** This query counts any wallet with a fill, including liquidations. Add `AND fill_type NOT LIKE 'Liquidated%'` to the `WHERE` clause if you want to match the automation-detection queries above.

---

## Performance Notes

- **`FINAL` is required** — `raw_node_fills_by_block` is `ReplacingMergeTree`; skipping it risks counting unmerged duplicate parts.
- **Always filter `utc_fill_dt`** — the table is partitioned on it; a bounded `WHERE` clause enables partition pruning and avoids full-table scans.
- For trend analysis where ~0.5% error is acceptable, replace `uniqExact` with `uniq` (HyperLogLog) — significantly cheaper on large date ranges.
- For repeated production use, materialize the inner `daily` CTE into a dedicated `AggregatingMergeTree` table rather than scanning raw fills each time.
