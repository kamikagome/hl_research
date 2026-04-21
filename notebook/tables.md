## Table `hyperliquid.raw_node_fills_by_block`

**What it is**

A raw log of all executed trades (fills) for Hyperliquid perpetual markets at the block level.

One row = one “fill” for a specific order, from a specific wallet, in a specific block.

**Fields**

- `utc_fill_dttm` — timestamp of the trade execution (fill) in UTC.  
- `utc_fill_dt` — calendar date of the trade execution (simplified date, used as a partition key).  
- `fill_id` — internal execution ID (may be shared between the “buyer/seller” sides of a trade).  
- `fill_hash` — hash of the transaction/event execution on the Hyperliquid network.  
- `fill_type` — type of execution / position effect:
  - `Open Long`, `Open Short`, `Close Long`, `Close Short`,
  - `Long > Short`, `Short > Long` (position reversal),
  - `Buy`, `Sell`,
  - `Liquidated ...` (various liquidation types).
- `utc_block_dttm` — timestamp of the block in which the execution was included.  
- `block_id` — identifier / number of the Hyperliquid block.  
- `wallet_address` — wallet address of the trader for whom this fill is recorded.  
- `coin` — ticker/symbol of the contract (e.g., `BTC`, `ETH`, `HYPE`, `@107`, `PURR/USDC`, etc.).  
- `price` — execution price (contract quote in the quoted currency, usually USDC/USDT/stablecoin).  
- `size` — trade size in the base asset (number of coins/contracts).  
- `side` — aggressor side:
  - `B` — buy (aggressive buyer),
  - `A` — ask/sell (aggressive seller).  
- `start_position` — position size in this contract **before** the execution of this fill (in base asset units; sign indicates direction).  
- `closed_pnl` — realized PnL associated with the closed portion of the position within this fill (in USD/quote token).  
- `order_id` — Hyperliquid-level order ID to which this fill belongs.  
- `order_crossed_spread_flg` — flag indicating whether the order crossed the spread (true = aggressive/market order executed against the best opposite side of the order book).  
- `fee` — execution fee (including possible maker rebate; may be positive or negative).  
- `fee_token` — token in which the fee is charged (e.g., `USDC`, `USDH`).  
- `client_order_id` — client (user-defined) order ID, possibly set on the client/bot side; may be `NULL`.  
- `builder_fee` — fee paid to the block builder, if applicable (may be `NULL`).  
- `builder` — address of the builder who received the fee (`builder_fee`); may be `NULL`.  
- `liquidation_user` — address of the liquidated user in case of liquidation (if this is a liquidation fill); otherwise `NULL`.  
- `liquidation_mark_px` — mark price of the asset at the time of liquidation; `NULL` for regular trades.  
- `liquidation_method` — type/method of liquidation (e.g., cross / isolated, etc.); `NULL for regular trades.  
- `twap_id` — identifier of the TWAP order, if the execution is related to TWAP; otherwise `NULL`.  


## View `hyperliquid.dm_fulfilled_order`

**What it is**

An order-level aggregated view:

one row = **one order** (`wallet_address` + `order_id`) with all its fills, expressed in terms of total volume, PnL, and average price.

Source: `hyperliquid.agg_fulfilled_order` → aggregation → this DM.

**Fields**

- `utc_order_dt` — date (UTC) when the order was first executed (minimum date across its fills).  
- `utc_order_dttm` — timestamp (UTC) of the first execution of the order.  
- `wallet_address` — wallet address of the order owner.  
- `order_id` — order ID (at the Hyperliquid level).  
- `order_type` — resulting order/position type based on fills:
  - `Open Long`, `Open Short`, `Close Long`, `Close Short`, `Buy`, `Sell`,
  - or `Liquidated ...`, etc. (taken via `anyMerge` from underlying fills).  
- `coin` — contract/ticker for which the order was executed.  
- `twap_id` — TWAP ID to which this order belongs (if part of a TWAP); otherwise `NULL`.  
- `order_size` — total order size in the base asset (sum of `size` across the order’s fills).  
- `order_pnl` — total realized PnL for the order (sum of `closed_pnl` across its fills).  
- `order_volume` — total traded volume of the order in notional terms (sum of `size * price` across fills).  
- `order_price` — average order price (effectively VWAP):  

  `order_volume / order_size`  

- `cnt_fill_id` — number of fills used to execute the order.  


## View `hyperliquid.dm_fulfilled_twap`

**What it is**

An aggregated view at the **TWAP order** level (a large order split into many smaller orders/fills).

One row = one TWAP (`wallet_address` + `twap_id`) with statistics on size, PnL, volume, and time range.

Source: `hyperliquid.agg_fulfilled_twap`.

**Fields**

- `wallet_address` — wallet address on whose behalf the TWAP is executed.  
- `twap_id` — identifier of the TWAP strategy/order.  
- `order_type` — TWAP type: `Open Long`, `Open Short`, `Close Long`, `Close Short`, `Buy`, `Sell`, etc. (aggregated from fill types).  
- `coin` — contract/ticker on which the TWAP is executed.  
- `twap_size` — total executed size of the TWAP in the base asset (sum of `size` across all TWAP fills).  
- `twap_pnl` — total realized PnL across all TWAP fills.  
- `twap_volume` — total notional volume of the TWAP (sum of `size * price` across fills).  
- `twap_avg_price` — value of `twap_pnl / nullIf(twap_volume, 0)`:
  - effectively **average PnL per unit of volume** (ROI relative to volume), not a “standard” price;
  - `NULL` if volume = 0.  
- `cnt_fill_id` — number of fills within the entire TWAP.  
- `cnt_order_id` — number of unique underlying orders that make up this TWAP.  
- `utc_twap_start_dt` — date of the first TWAP trade (minimum `utc_fill_dt`).  
- `utc_twap_end_dt` — date of the last TWAP trade (maximum `utc_fill_dt`).  
- `utc_twap_start_dttm` — exact timestamp of the first TWAP trade (minimum `utc_fill_dttm`).  
- `utc_twap_end_dttm` — timestamp of the last TWAP trade (maximum `utc_fill_dttm`).  



## View `hyperliquid.dm_perpetual_wallet_coin_stat`

### What it is

Per-coin statistics for perpetual trading for each wallet.

One row = one `wallet_address` + one `coin`, and all metrics are calculated **based on closing/liquidation trades** (Close / Liquidated).

Source: `hyperliquid.dm_fulfilled_order`  
(`WHERE order_type IN (...)` includes only Close/Liquidated types).

---

### Fields

- `wallet_address` — wallet address.  
- `coin` — contract/ticker for which the metrics are calculated.  

---

### Aggregated totals

- `total_pnl` — total realized PnL for this coin (in currency), rounded to 2 decimal places.  
- `total_volume` — total trading volume for this coin (notional), rounded to 2 decimal places.  
- `cnt_unique_orders` — number of orders (closing/liquidation) included in the calculation.  
- `cnt_trade_days` — number of unique trading days on which such orders occurred.  

---

### Percentage metrics

- `prct_win_rate` — % of orders with positive PnL:  
  `countIf(order_pnl > 0) / count(*) * 100`.

- `prct_wallet_roi` — overall ROI for this coin as a percentage of volume:  
  `sum(order_pnl) / sum(order_volume) * 100`.

- `prct_avg_order_roi` — average ROI per order (P&L/volume per order, then averaged and multiplied by 100).  

---

### Averages by trades and days

- `avg_trade_cnt_per_day` — average number of trades (orders) per day for this coin.  
- `avg_volume` — average trade volume:  
  `total_volume / cnt_unique_orders`.

- `avg_pnl` — average PnL per order:  
  `total_pnl / cnt_unique_orders`.

- `avg_daily_volume` — average daily volume:  
  `total_volume / cnt_trade_days`.

- `avg_daily_pnl` — average daily PnL:  
  `total_pnl / cnt_trade_days`.

---

### Avg. profitable / losing trades

- `avg_profitable_pnl` — average PnL among profitable orders (where `order_pnl > 0`).  
- `avg_unprofitable_pnl` — average PnL among losing orders (where `order_pnl < 0`).  

---

### Quantile ROI profile by orders (in percentages)

All are calculated as quantiles of `(order_pnl / order_volume) * 100`.

- `p0_prct_avg_order_roi` — 0th percentile (minimum ROI per order).  
- `p20_prct_avg_order_roi` — 20th percentile.  
- `p40_prct_avg_order_roi` — 40th percentile.  
- `p60_prct_avg_order_roi` — 60th percentile.  
- `p80_prct_avg_order_roi` — 80th percentile.  
- `p100_prct_avg_order_roi` — 100th percentile (maximum ROI per order).  

---

### Service field

- `last_utc_order_dt` — last date (UTC) when a closing/liquidation trade occurred for this coin and wallet.


## View `hyperliquid.dm_perpetual_wallets`

### What it is

Aggregation at the **wallet level overall** across all perpetual coins.

One row = one `wallet_address`. Metrics are similar to `dm_perpetual_wallet_coin_stat`, but without breakdown by `coin`.

Source: `hyperliquid.dm_fulfilled_order` (same order types: Close/Liquidated).

---

### Fields

- `wallet_address` — wallet address.  

---

### Aggregated totals

- `total_pnl` — total realized PnL across all coins.  
- `total_volume` — total trading volume across all coins.  
- `cnt_unique_coins` — number of unique contracts traded.  
- `cnt_unique_orders` — number of orders (Close/Liquidated) included in the calculation.  
- `cnt_trade_days` — number of unique trading days.  

---

### Percentage metrics

- `prct_win_rate` — % of profitable orders for the wallet.  
- `prct_wallet_roi` — overall wallet ROI as a percentage of total volume.  
- `prct_avg_order_roi` — average ROI per order (in %).  

---

### Averages by trades and days

- `avg_trade_cnt_per_day` — average number of orders per day.  
- `avg_volume` — average order volume.  
- `avg_pnl` — average PnL per order.  
- `avg_daily_volume` — average daily volume.  
- `avg_daily_pnl` — average daily PnL.  

---

### Avg. profitable / losing trades

- `avg_profitable_pnl` — average profit among profitable orders.  
- `avg_unprofitable_pnl` — average loss among losing orders.  

---

### Quantile ROI profile by orders (in percentages)

Same as in the coin-level view, but aggregated for the entire wallet:

- `p0_prct_avg_order_roi`  
- `p20_prct_avg_order_roi`  
- `p40_prct_avg_order_roi`  
- `p60_prct_avg_order_roi`  
- `p80_prct_avg_order_roi`  
- `p100_prct_avg_order_roi`  

---

### Service field

- `last_utc_order_dt` — last date (UTC) of a closing/liquidation order for the wallet.




## View `hyperliquid.dm_perpetual_wallets_intro_day`

### What it is

Daily aggregation for each wallet:

First, statistics are calculated **within each day** (based on closing/liquidation orders) using the `prep` logic,

then the metrics are averaged/summed across all days.

In other words, the focus is on **day-level dynamics**, not individual orders.

---

### Fields

- `wallet_address` — wallet address.  

---

### Totals and averages

(All metrics are based on daily aggregates `daily_pnl` and `daily_volume`):

- `total_pnl` — total PnL across all days.  
- `total_volume` — total daily volume across all days.  

- `avg_daily_pnl` — average daily PnL:  
  - first within a day: `daily_pnl / cnt_unique_orders`  
  - then averaged across days (based on this “daily average per order”).  

- `avg_daily_volume` — same logic for volume:  
  - first within a day: `daily_volume / cnt_unique_orders`  
  - then averaged across days.  

- `cnt_unique_orders` — total number of orders across all days (sum of daily `cnt_unique_orders`).  
- `cnt_trade_days` — number of trading days with available data.  



## View `hyperliquid.dm_wallet_position`

### What it is

The current (most recent) position size of a wallet for each perpetual coin.

One row = one `wallet_address` + one `coin`.

Source: `hyperliquid.agg_wallet_position`, where the position is calculated incrementally from `raw_node_fills_by_block` using the rule `start_position ± size` depending on `fill_type`.

---

### Fields

- `wallet_address` — wallet address.  
- `coin` — ticker/contract for which the position is calculated.  

- `last_position_size` — most recent known position for this coin:  
  - `> 0` — long position,  
  - `< 0` — short position,  
  - `0` or `NULL` — no position / unknown.  

- `last_position_update_dttm` — timestamp (UTC) of the last position update (the most recent fill that affected the position).  