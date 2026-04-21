# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Hyperliquid on-chain research notebook. It connects to a ClickHouse database (`hyperliquid` schema) and identifies behavioral signatures of **Smart Money vs Retail** traders using execution structure signals: Payoff Asymmetry (R-Multiple), TWAP Dominance, and Trade Velocity.

## Running the notebook

```bash
# Install dependencies
pip install clickhouse-connect pandas numpy matplotlib

# Set connection env vars before launching
export CLICKHOUSE_HOST=localhost
export CLICKHOUSE_PORT=8123
export CLICKHOUSE_USER=default
export CLICKHOUSE_PASSWORD=

# Optional: override target wallet for Phase 3 velocity analysis
export TARGET_WALLET=0x...

jupyter notebook clickhouse_analysis.ipynb
```

## Database schema

The `hyperliquid` ClickHouse schema has two layers:

**Raw / source tables**
- `raw_node_fills_by_block` — one row per fill; partitioned by `utc_fill_dt`, ordered by `(block_id, block_tx_idx)`; uses `ReplacingMergeTree` — always query with `FINAL`
- `perp_asset_stats` — periodic snapshots of per-asset funding rates, OI, mark/oracle prices
- `perp_asset_meta`, `spot_asset_meta`, `spot_pair_meta` — reference/dimension tables (also `ReplacingMergeTree`, query with `FINAL`)

**Aggregated / derived tables and views**
- `agg_fulfilled_order` — order-level aggregation (`wallet_address` + `order_id`); `SimpleAggregateFunction` columns; always query with `FINAL`
- `agg_wallet_position` — running position per wallet+coin; source for `view_wallet_position`
- `view_perpetual_wallet` / `view_wallet_position` — wallet-level summary views; use `FINAL`
- DM views (`dm_fulfilled_order`, `dm_fulfilled_twap`, `dm_perpetual_wallets`, `dm_perpetual_wallet_coin_stat`, `dm_wallet_position`, `dm_perpetual_wallets_intro_day`) — documented in `tables.md`

**Key schema notes**
- Closing/liquidation fill types to filter on: `Close Long`, `Close Short`, `Long > Short`, `Short > Long`, `Liquidated ...`
- `side`: `B` = aggressive buyer, `A` = aggressive seller
- `coin` field includes spot pairs like `PURR/USDC` and internal indices like `@107` alongside standard tickers
- `closed_pnl` is only non-zero on closing fills; `fee` can be negative (maker rebate)
- TWAP fills are identified by `twap_id IS NOT NULL` in `raw_node_fills_by_block`

## Files

- `clickhouse_analysis.ipynb` — main analysis notebook (3 phases)
- `ddl.md` — DDL for the core ClickHouse tables
- `tables.md` — detailed field-level documentation for all tables and views
