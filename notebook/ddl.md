-- hyperliquid.raw_node_fills_by_block definition

CREATE TABLE hyperliquid.raw_node_fills_by_block
(

    `utc_fill_dttm` DateTime64(3,
 'UTC'),

    `utc_fill_dt` Date,

    `fill_id` Int64,

    `fill_hash` String,

    `fill_type` String,

    `utc_block_dttm` DateTime64(9,
 'UTC'),

    `block_id` Int64,

    `block_tx_idx` UInt16,

    `wallet_address` String,

    `coin` String,

    `price` Float64,

    `size` Float64,

    `side` String,

    `start_position` Float64,

    `closed_pnl` Float64,

    `order_id` Int64,

    `order_crossed_spread_flg` Bool,

    `fee` Float64,

    `fee_token` String,

    `client_order_id` Nullable(String),

    `builder_fee` Nullable(Float64),

    `builder` Nullable(String),

    `liquidation_user` Nullable(String),

    `liquidation_mark_px` Nullable(Float64),

    `liquidation_method` Nullable(String),

    `twap_id` Nullable(Int64),

    INDEX utc_fill_dttm_minmax_index utc_fill_dttm TYPE minmax GRANULARITY 1,

    INDEX order_id_dttm_minmax_index order_id TYPE minmax GRANULARITY 1,

    INDEX wallet_address_bloom_filter_index wallet_address TYPE bloom_filter GRANULARITY 1,

    INDEX coin_bloom_filter_index coin TYPE bloom_filter GRANULARITY 8,

    INDEX fill_type_bloom_filter_index fill_type TYPE bloom_filter GRANULARITY 8
)
ENGINE = ReplacingMergeTree
PARTITION BY utc_fill_dt
ORDER BY (block_id,
 block_tx_idx)
SETTINGS index_granularity = 8192;

-- hyperliquid.perp_asset_stats definition

CREATE TABLE hyperliquid.perp_asset_stats
(

    `utc_fetch_dttm` DateTime('UTC') DEFAULT now(),

    `utc_fetch_dt` Date,

    `asset_name` String,

    `asset_index` UInt32,

    `funding_rate` Nullable(Float64),

    `open_interest_amt` Float64,

    `prev_day_px` Float64,

    `day_ntl_vlm` Float64,

    `premium` Nullable(Float64),

    `oracle_px` Float64,

    `mark_px` Float64,

    `mid_px` Nullable(Float64),

    `impact_px_bid` Nullable(Float64),

    `impact_px_ask` Nullable(Float64),

    `day_base_vlm` Float64
)
ENGINE = MergeTree
PARTITION BY utc_fetch_dt
ORDER BY (utc_fetch_dttm,
 asset_name)
SETTINGS index_granularity = 8192;

-- hyperliquid.spot_asset_meta definition

CREATE TABLE hyperliquid.spot_asset_meta
(

    `token_name` String,

    `token_index` Int32,

    `token_id` String,

    `sz_decimals` Int32,

    `wei_decimals` Int32,

    `is_canonical` Bool,

    `evm_contract_address` Nullable(String),

    `evm_extra_wei_decimals` Nullable(Int32),

    `full_name` Nullable(String),

    `deployer_trading_fee_share` Decimal(18,
 6),

    `updated_at` DateTime DEFAULT now()
)
ENGINE = ReplacingMergeTree(updated_at)
ORDER BY token_index
SETTINGS index_granularity = 8192;


-- hyperliquid.spot_pair_meta definition

CREATE TABLE hyperliquid.spot_pair_meta
(

    `pair_name` String,

    `pair_index` Int32,

    `token_base_index` Int32,

    `token_quote_index` Int32,

    `is_canonical` Bool,

    `updated_at` DateTime DEFAULT now()
)
ENGINE = ReplacingMergeTree(updated_at)
ORDER BY pair_index
SETTINGS index_granularity = 8192;


-- hyperliquid.spot_pair_meta definition

CREATE TABLE hyperliquid.spot_pair_meta
(

    `pair_name` String,

    `pair_index` Int32,

    `token_base_index` Int32,

    `token_quote_index` Int32,

    `is_canonical` Bool,

    `updated_at` DateTime DEFAULT now()
)
ENGINE = ReplacingMergeTree(updated_at)
ORDER BY pair_index
SETTINGS index_granularity = 8192;



-- hyperliquid.perp_asset_meta definition

CREATE TABLE hyperliquid.perp_asset_meta
(

    `asset_name` String,

    `sz_decimals` Int32,

    `max_leverage` Int32,

    `margin_table_id` Int32,

    `is_delisted` Bool,

    `only_isolated` Nullable(Bool),

    `margin_mode` Nullable(String),

    `updated_at` DateTime DEFAULT now()
)
ENGINE = ReplacingMergeTree(updated_at)
ORDER BY asset_name
SETTINGS index_granularity = 8192;



-- hyperliquid.perp_asset_stats definition

CREATE TABLE hyperliquid.perp_asset_stats
(

    `utc_fetch_dttm` DateTime('UTC') DEFAULT now(),

    `utc_fetch_dt` Date,

    `asset_name` String,

    `asset_index` UInt32,

    `funding_rate` Nullable(Float64),

    `open_interest_amt` Float64,

    `prev_day_px` Float64,

    `day_ntl_vlm` Float64,

    `premium` Nullable(Float64),

    `oracle_px` Float64,

    `mark_px` Float64,

    `mid_px` Nullable(Float64),

    `impact_px_bid` Nullable(Float64),

    `impact_px_ask` Nullable(Float64),

    `day_base_vlm` Float64
)
ENGINE = MergeTree
PARTITION BY utc_fetch_dt
ORDER BY (utc_fetch_dttm,
 asset_name)
SETTINGS index_granularity = 8192;


---

In another format:

=== Tables in hyperliquid ===
name
0	_backup_raw_node_fills_by_block
1	agg_fulfilled_order
2	agg_perpetual_wallet
3	agg_wallet_position
4	dxn_funding
5	perp_asset_meta
6	perp_asset_stats
7	raw_node_fills_by_block
8	spot_asset_meta
9	spot_pair_meta
10	view_perpetual_wallet
11	view_wallet_position


=== DESCRIBE hyperliquid.agg_fulfilled_order ===
name	type	default_type	default_expression	comment	codec_expression	ttl_expression
0	utc_first_fill_dttm	SimpleAggregateFunction(min, DateTime64(3, 'UT...					
1	utc_first_fill_dt	Date	MATERIALIZED	toDate(utc_first_fill_dttm)			
2	order_id	Int64					
3	wallet_address	String					
4	coin	String					
5	side	String					
6	twap_id	Nullable(Int64)					
7	size	SimpleAggregateFunction(sum, Float64)					
8	volume	SimpleAggregateFunction(sum, Float64)					
9	closed_pnl	SimpleAggregateFunction(sum, Float64)					

=== DESCRIBE hyperliquid.view_perpetual_wallet ===
name	type	default_type	default_expression	comment	codec_expression	ttl_expression
0	wallet_address	String					
1	total_pnl	Float64					
2	total_volume	Float64					
3	cnt_unique_orders	UInt64					
4	last_utc_order_dt	SimpleAggregateFunction(max, Date)					
5	win_count	UInt64					
6	total_count	UInt64					
7	sum_order_roi	Float64					
8	sum_profitable_pnl	Float64					
9	cnt_profitable_orders	UInt64					
10	sum_unprofitable_pnl	Float64					
11	cnt_unprofitable_orders	UInt64					
12	cnt_unique_coins	UInt64					
13	cnt_trade_days	UInt64					
14	roi_quantiles	Array(Float64)					

=== DESCRIBE hyperliquid.raw_node_fills_by_block ===
name	type	default_type	default_expression	comment	codec_expression	ttl_expression
0	utc_fill_dttm	DateTime64(3, 'UTC')					
1	utc_fill_dt	Date					
2	fill_id	Int64					
3	fill_hash	String					
4	fill_type	String					
5	utc_block_dttm	DateTime64(9, 'UTC')					
6	block_id	Int64					
7	block_tx_idx	UInt16					
8	wallet_address	String					
9	coin	String					
10	price	Float64					
11	size	Float64					
12	side	String					
13	start_position	Float64					
14	closed_pnl	Float64					
15	order_id	Int64					
16	order_crossed_spread_flg	Bool					
17	fee	Float64					
18	fee_token	String					
19	client_order_id	Nullable(String)					
20	builder_fee	Nullable(Float64)					
21	builder	Nullable(String)					
22	liquidation_user	Nullable(String)					
23	liquidation_mark_px	Nullable(Float64)					
24	liquidation_method	Nullable(String)					
25	twap_id	Nullable(Int64)					
26	deployer_fee	Nullable(Float64)	DEFAULT	NULL	