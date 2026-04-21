# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

**User Profile**: Quantitative analyst with deep Hyperliquid expertise and a talent for data storytelling. When analyzing, prioritize:
- **narrative clarity** over raw complexity (show the insight, not the query)
- **behavioral archetypes** (Smart Money vs Retail, Whale vs Retail, MM vs Sniper)
- **regime-aware bucketing** (wallet tiers are not fixed—adapt thresholds to the data)
- **visual impact** (charts should surface one clear insight per plot)

## What this is

A Hyperliquid on-chain research notebook. It connects to a ClickHouse database (`hyperliquid` schema) and identifies behavioral signatures of **Smart Money vs Retail** traders using execution structure signals: 
- **Payoff Asymmetry** (R-Multiple): ratio of average profitable fills to average losing fills
- **TWAP Dominance**: fraction of volume routed through TWAPs (indicates systematic/institutional entry)
- **Trade Velocity**: daily fill count + cancel ratio + quote half-life (separates algos from manual)

## Analysis Frameworks

### The Archetype Stack
1. **Tier by Daily Orders** (`T0`–`T7`): coarse frequency signal; T6+ splits into MM/Sniper/Algo.
2. **Enrich with Behavioral Dims**: maker ratio, cancel ratio, symbol breadth, quote half-life.
3. **Overlay Regime Context**: time period, asset volatility, funding rate environment, contract type (spot/perp).
4. **Tell the Story**: "Q2 saw 30% more T5+ systematic traders, driven by options expiry clustering" beats "average daily fills rose 8%".

### Smart Money Signals
- **Positive R-Multiple** (avg win / avg loss > 1.5 suggests edge)
- **TWAP over 60% of volume** (professional entry discipline)
- **Low cancel ratio + consistent daily pattern** (algo, not lucky)
- **Position half-life in hours/days** (size held, not scalped away in seconds)
- **Multi-symbol presence** (hedging or portfolio trading)

### Retail Signatures
- **Taker-heavy** (maker ratio <10%)
- **Meme perp concentration** (DOGE, HYPE, etc. >50% of volume)
- **Momentum spikes after news** (fill velocity jumps on volatility)
- **Clustered around round numbers** (e.g., $10k position sizes)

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

jupyter notebook dau.ipynb
# or clickhouse_analysis.ipynb for multi-phase deep dives
```

## ClickHouse Best Practices

**Query efficiency**
- Always filter by partition column (`WHERE utc_fill_dt >= ...`) to prune blocks; otherwise a 6-month scan costs 10x more.
- Use `FINAL` on `ReplacingMergeTree` tables (raw, agg, meta) to avoid duplicate rows from concurrent updates.
- Prefer DM views (`dm_fulfilled_order`, `dm_perpetual_wallets`) for pre-aggregated stats; they're usually faster than raw + GROUP BY.
- Large joins? Materialize the smaller table first (`SELECT * FROM X INTO temp_table`), then join; CH's join engine is fastest on sorted keys.

**Common gotchas**
- **Fills vs Orders**: Orders are placed; fills are executed. One order can have N fills if partially filled or cancelled. Always count correctly for archetype tiers.
- **TWAP tracking**: All fills in a TWAP share `twap_id`. Don't double-count volume; aggregate by `(wallet, twap_id)` first.
- **Liquidations**: Look for `fill_type LIKE 'Liquidated%'`. Liquidation fills have `liquidation_user` and `liquidation_mark_px` set.
- **Spot vs Perp**: `coin` field includes both (`BTC` = perp, `PURR/USDC` = spot pair, `@107` = spot index). Filter explicitly if needed.
- **Fees**: maker rebates appear as negative `fee`; taker fees are positive. Don't subtract all fees from PnL; net them first.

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

## Visualization & Storytelling

When building charts:
1. **One insight per plot** — a 2-axis chart showing conflicting narratives confuses; split it.
2. **Color strategically** — Hyperliquid green (#2bd1a7) for highlights, slate/muted for context, accent blue for secondary series.
3. **Time index carefully** — for volatile metrics (fills/day), use 7-day MA; for PnL, show actual daily bars so reversion is visible.
4. **Label the pivot** — if a chart shows "Q2 saw a shift", highlight the exact date (e.g., "After fee reduction on 2025-06-15").
5. **Contextualize tiers** — don't just show T5+ growing; show what % of volume they represent, whether it's mostly TWAP vs taker fills, etc.

**Typical narrative arcs**
- *Market event → behavior change*: "ETH staking approval → 40% spike in perpetual T5+ TWAP volume; indicates institutional hedging"
- *Regime shift*: "Funding flipped negative → smart money reduced leverage, retail capitulated into shorts"
- *Archetype migration*: "T2 manual traders shifted 20% volume to spot; suggest leverage regulation fears"

## Files

- `dau.ipynb` — DAU and automation metrics with charts
- `clickhouse_analysis.ipynb` — deeper multi-phase analysis (Smart Money detection, regime analysis, wallet clustering)
- `dau_automation_queries.md` — reference SQL for DAU/automation metrics
- `ddl.md` — DDL for the core ClickHouse tables
- `tables.md` — detailed field-level documentation for all tables and views
- `wallet_classification_taxonomy.md` — tier definitions, enrichment signals, label logic
