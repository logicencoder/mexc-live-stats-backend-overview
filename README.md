# MEXC Live Trading Stats Data Service

![MEXC Live Trading Stats app, the front end of the data service, with the markets table, prices, 24-hour volume, buy share and bot score](assets/mexc-live-stats-desktop.png)

Live: [logicencoder.com/mexc-app](https://logicencoder.com/mexc-app/)

This is my test of optimisation: how to process a lot of real-time data, add it up and draw it for many visitors at once without wasting resources.

This is the data service behind MEXC Live Trading Stats. It listens to every trade of about 1,200 MEXC USDT spot pairs, keeps them in PostgreSQL and turns them into live and historical statistics: figures for the last 24 hours, order flow, whale orders, signs of bots, order-book liquidity, views of the whole market and a comparison with Gate.io. The WordPress app on logicencoder.com reads everything from here.

## Tech stack

| Layer | Technologies |
|---|---|
| Service | Python, FastAPI, asyncio, WebSocket |
| Market data | MEXC public market data, Protocol Buffers |
| Storage | PostgreSQL |
| Delivery | JSON API and a live WebSocket feed |

## Market data

It begins with listening. The service follows the trades of every tracked pair on MEXC as they happen. Every trade is counted once, also when the exchange sends it twice, so the figures stay right.

New pairs come to the exchange and old ones go, so the list keeps itself up to date.

## Trade summaries

Keeping every single trade for ever would not make sense, so trades are turned into summaries, and those go back a long way. One row of a summary has the open, high, low and close, VWAP, how much was bought and sold, the number of trades and orders, the 50th, 90th and 99th percentile of the order size, what the whales bought and sold, the count of small and medium trades and the largest trade. The hourly row also has the bot score.

Once a day each pair gets a profile of its order sizes over 7 days, so a whale is measured against what is usual for that pair, not against one number for all of them. When there are too few orders to say, the whale figures say unknown, not zero.

<img src="assets/mexc-live-stats-flow-history.png" width="420" alt="Flow history of BTC/USDT over 7 days built from the hourly summaries, with price, cumulative net taker flow and whale net flow">

## Statistics for each pair

What happened with this pair in the last 24 hours? For each one you have the open, high and low, the change since the open and the volume-weighted average price. Then how many trades there were, how many of them buys and sells and in what ratio, the net flow in USDT, how big an average trade was and how long the pause between trades. A label says which side is stronger, and there is the volume hour by hour.

Trades are divided into small, medium and large at $10 and $100, and the largest one is shown with its size, side and time. When several fills have the same time and side, they count as one order.

## Trading pattern signals

People and programs do not trade the same way. The service looks for four habits that often come with automated trading: the same order size again and again, round sizes, bursts of orders, and the same pause between orders.

Together they make a bot score from 0 to 100. You also see the share and the count of each habit. The hourly summaries remember how it changed. It is a hint from the trades that were seen. It does not say who was trading.

## History and market views

The app also gets history that is ready to draw. The flow comes for 24 hours in 5-minute pieces, or for 7 or 30 days in hours, with the price impact of every $100,000 of net buying. There is the liquidity of the order book, candles, and a typical day: the median volume of each UTC hour over up to 30 earlier days against today. The list of the whole market has price, change, volume, share of buys, number of trades and bot score.

Some answers are about the market as a whole. One finds pairs with an unusual volume against the same hour of their previous 7 days, leaving out those below $10,000 in the hour. Another says for each hour how widely the market was buying. And because Logic Encoder records Gate.io in the same way, the two exchanges can be put next to each other for the last 24 hours in 5-minute steps: the gap in price, the share of volume, and which one moves first, measured in 10-second steps over the last 6 hours.

## Order-book liquidity

A price is nice, but could you really trade for it? The service keeps coming back to the order book of each pair and takes a picture of it, 100 levels on each side.

Each picture keeps the best bid and ask, the spread, the depth within ±0.5 % and ±2 % of the middle price, and what a market buy or sell of $1,000, $10,000 and $100,000 would cost. All of it is counted only from those 100 levels. If they are not enough for the order, the answer is "not fillable", not a guess.

## Live feed

When you open a pair in the app, its trades come to you as they happen, together with fresh statistics. A busy pair can make a lot of trades in a moment, and what you get is still a steady stream and not one big shock.

## Management tools

Somebody has to look after it all, and for that there are tools. They give information about a coin, add and remove pairs, keep backups of the pair list and go back to one of them, and remove pairs that nobody trades. A report names the pairs without a single trade, and another view shows how the whole service is doing.

---

Private code: [mexc-live-stats](https://github.com/logicencoder/mexc-live-stats)

[MEXC Live Trading Stats app](https://github.com/logicencoder/mexc-live-stats-plugin-overview)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
