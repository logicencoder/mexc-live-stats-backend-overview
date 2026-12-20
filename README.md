# MEXC Live Trading Stats Data Service

![MEXC Live Trading Stats app, the front end of the data service, with the markets table, prices, 24-hour volume, buy share and bot score](assets/mexc-live-stats-desktop.png)

The data service behind [MEXC Live Trading Stats](https://logicencoder.com/mexc-app/) records every trade of about 1,200 MEXC USDT spot pairs from the exchange's public feed, keeps them in PostgreSQL and turns them into live and historical statistics: 24-hour figures per pair, order flow, whale orders, bot signals, order-book liquidity, market-wide views and a comparison with Gate.io. The WordPress app on logicencoder.com reads everything from it, for traders and analysts who want the trade flow behind a price move.

## Tech stack

| Layer | Technologies |
|---|---|
| Service | Python with FastAPI, uvicorn and asyncio; aiohttp WebSocket and HTTP clients |
| Market data | MEXC spot WebSocket API v3 with Protocol Buffers messages; the public REST order book |
| Storage | PostgreSQL through asyncpg; hourly partitions for raw trades; Parquet archive of expired hours with pyarrow |
| Delivery | HTTP JSON API and a WebSocket feed with MessagePack frames to the app |
| Pages | Pair pages are rendered by the WordPress plugin from the service's stats response |

## Collecting the markets

The service subscribes to MEXC's aggregated trade stream, pushed every 100 ms in Protocol Buffers, for every tracked pair, 20 pairs per WebSocket connection. MEXC's aggregated trades carry no trade id of their own, so each fill gets an identifier hashed from pair, time, price, amount and side, and a unique key on pair, time and identifier drops duplicates, so a reconnect cannot count a trade twice. Trades are queued and written in batches of up to 200 or every 100 ms. The pair list is checked against the exchange catalogue every hour: delisted pairs are dropped, and a check that would remove more than 20 % of the pairs at once is refused as suspicious.

## Storage and history

| Data | Kept |
|---|---|
| Raw trades, in hourly partitions | 26 hours; an expired hour is dropped as a whole partition, and the main server first writes it to a compressed Parquet file |
| 5-minute summaries per pair | 90 days |
| Hourly summaries per pair | no end date |
| Order-book samples, one per pair every 5 minutes | 30 days |

A summary row holds open, high, low, close, VWAP, buy and sell volume, trades and orders, the 50th, 90th and 99th percentile order size, whale buy and sell volume, small and medium trade counts and the largest trade; the hourly row adds the bot score. Each 5-minute bucket is rolled up 30 seconds after it ends, and the last three buckets are rolled up again to pick up late inserts. A daily profile per pair stores the order-size percentiles over 7 days and the whale threshold: the pair's own 99th percentile order size, never below $1,000. A pair with fewer than 200 orders in those 7 days gets no threshold, and its whale figures stay unknown instead of zero.

<img src="assets/mexc-live-stats-flow-history.png" width="420" alt="Flow history of BTC/USDT over 7 days built from the hourly summaries, with price, cumulative net taker flow and whale net flow">

## Statistics for each pair

For every pair the service publishes the 24-hour open, high and low, the change against the open, the volume-weighted average price, trade count with buy and sell counts and their ratio, net flow in USDT, the average trade size and the average interval between trades. A trading-direction label summarises which side dominates. Trades are split into small, medium and large at $10 and $100, the largest trade is reported with its size, side and time, and an hourly volume series is included. Fills that share a timestamp and side count as one taker order. Pairs that a visitor has open are refreshed every 5 seconds, pairs the app has just looked up every minute and the rest every 5 minutes, which keeps the load on the database flat; a request for stale figures is computed on demand.

## Trading pattern signals

The service counts four patterns that often accompany automated trading: repeated identical order sizes, round-lot sizes, bursts of orders that repeat the previous size within one second, and a recurring interval between orders. MEXC stamps its trades on a 500 ms grid, so intervals are measured in 500 ms steps and only from 2.5 seconds up, which keeps the grid itself from reading as a timer. Together the patterns form a bot score from 0 to 100 for each pair, scored only on the part of each pattern above what chance alone would give, with the share and count of each pattern. A pair needs at least 50 orders to be scored; the score is kept for 5 minutes per pair, and the hourly summaries keep it as a time series. The score is an indicator calculated from observed trades and does not identify who traded.

## History and market views

Beyond the live statistics the API serves ready-made history for the app: flow history over 24 hours in 5-minute buckets or over 7 or 30 days in hourly buckets, with the fitted price impact per $100,000 of net taker buying, order-book liquidity, the typical day as the median volume of each UTC hour over up to 30 earlier days against today, candles, and a market list with price, change, volume, buy share, trade count and bot score for every pair, read from memory every 30 seconds while the app shows it. Market-wide endpoints rank unusual volume against the same hour on each pair's previous 7 days, leaving out pairs below $10,000 in the hour, and give the hourly breadth of buying. The Gate.io comparison reads the Gate.io trades that Logic Encoder records the same way and lines up, over the last 24 hours in 5-minute steps, the price gap, the volume share and which exchange moves first, measured in 10-second steps over the last 6 hours.

## Order-book liquidity

One order-book sample per pair every 5 minutes is read from MEXC's public REST order book, 100 levels a side, paced so that every active pair is sampled once per bucket at 6 requests per second at most. The sampler pauses for a minute when the exchange answers with a rate limit or a refusal. Each sample stores the best bid and ask, the spread, the depth within ±0.5 % and ±2 % of the mid price and the cost of a $1,000, $10,000 and $100,000 market buy and sell. Depth and cost are what those 100 levels cover, and an order the levels cannot fill is reported as not fillable instead of guessed.

## Live feed

The app's browser connection joins a room for each open pair, up to 4 pairs per connection, and receives the pair's trades as they arrive and fresh statistics every 5 seconds, in MessagePack frames. Trade pushes are paced per pair and capped market-wide, so a burst on one busy pair arrives as a steady stream instead of a spike.

## Two data servers

The service runs on two servers, each with its own database. The page and the WordPress plugin ask the main server first and the second one when it does not answer, and the browser makes the same switch. A server reports itself ready only when the last trade is under 60 seconds old and no 5-minute bucket of the last 24 hours and no minute since the last comparison is missing. Every 10 minutes a gap job compares both databases bucket by bucket and copies the trades one server missed from the other, in whole 5-minute buckets, with inserts that cannot create duplicates, and then rolls the summaries up again; after a longer outage it copies the newest hours first, so the restarted server stays not ready only until its 24-hour figures are whole.

## Pair list and operations

Operators can fetch coin information, add or remove pairs, list the backups of the pair list and revert to one, and prune pairs that have not traded; these actions need an admin key, and without a configured key they are switched off. A status call shows for each pair whether it is subscribed, blocked or unknown, and a dead-symbol report lists pairs without trades. A monitoring view shows connection health, activity, storage figures and the memory held per pair, and a workers view lists both servers with their status, database size and PostgreSQL load. The service also pushes structured data for each pair to WordPress in batches of 40 every 10 minutes, so the plugin pages carry current schema.

---

Private code: [mexc-live-stats](https://github.com/logicencoder/mexc-live-stats)

[MEXC Live Trading Stats app](https://github.com/logicencoder/mexc-live-stats-plugin-overview)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
