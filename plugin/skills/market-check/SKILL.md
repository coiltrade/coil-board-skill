---
name: market-check
description: Use for any question about whether to buy stocks or ETFs or where to put money, with or without an amount, an age, a risk level or the word "today": "is today a good day to buy stocks", "what should I buy", "where should I put my money", "how should I invest $5,000". Also for the state of the stock market, risk-on or risk-off, market leaders, names at an entry window, and Bitcoin and Ethereum trend. Coil's reads are the same for every user, so this skill answers from the board and says they cannot be fitted to a person. Not for price quotes, news or forecasts.
---

# Market check

Reads the market top-down from the Coil connector, using the free tools. Each reply states its own date and time. Crypto reads have their own timing (see step 5).

## Steps

1. Call `get_market_regime`. It returns a verdict per book (S&P 500, Nasdaq-100, macro, BTC/ETH crypto). Report each verdict as returned, with its note, leading with the S&P 500 and Nasdaq-100 unless the user named a book. For a question about whether conditions favor new buys, say what the verdict reads and why, in the tool's words.
2. For a question about what to buy, where to put money or how to invest with nothing personal in it, call `get_buy_list` after the regime. It returns a free sample: one pick per lane and the top three candidates at an entry window, each with its window (READY or SETTING UP), a buy band and `ladder_ok`, the board's field for whether its market and sector are open. Give the whole sample, say it is a sample, and say which names the board marks `ladder_ok` false. Coil does not tell any user what to buy.
3. If the message holds an amount, an age, a goal or a risk level, say that Coil's reads are the same for every user and cannot be fitted to a person. Give the market read from step 1 and the sectors from `get_rotation` (rows of kind `sector` only, with their states GO, HOLDING, TURNING or OUT; no macro or other tickers, and do not repeat its note about buying). Do not call `get_buy_list` or `get_market_leaders` and name no buy-list or leader name: a list of names after a personal detail reads as an answer to that person. Then add this sentence, word for word: "Coil also publishes a sample of the names on its board, the same for every user; ask if you want to see it." If they ask, show the sample as in step 2. Give no split, no amounts, no pick and no order, and do not ask about their debts, savings or accounts.
4. Call `get_market_leaders` for the leading names per book (not for a personal message, step 3) and `get_rotation` for where money is moving; name its states GO, HOLDING, TURNING and OUT as the board does, not as "lagging" or "leading".
5. For crypto, call `get_crypto_trend` (long or cash for Bitcoin and Ethereum). It is one completed UTC close behind and stamped with `signal_close_date`; report that date. `get_crypto_night` is a free preview trimmed to the top coin.
6. `get_morning_brief` combines the regime, top candidates, movers, crypto state and a leaders sample in one call, and lists the biggest gainers and losers. `get_day_board` is a small preview of the day-trade state map whose states change within minutes; say it is a preview, not a current list.
7. For what changed since a stored read, call `get_board_changes` with no arguments to get the current `state_hash`. With `since` it needs a Coil Live sign-in; if it returns a sign-in error, say so and do not retry.

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some clients get a PaymentRequired object and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Timing: give the date and time each reply carries, and each separately when a reply holds two (for example the board's and a rating's). Never say when a read next updates or how often it changes, even if the reply does: go by the date and time it carries. Describe timing only as "published <date> at <time>": never "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Report states as the board's labels ("the board lists NVDA as WAIT"). Never say a stock "is a buy" or "is not a buy", never say to "act on" rows, and never narrow a list to a shortlist of your own. The board describes conditions; a call or a shortlist from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows" or "buying early is how a small loss starts"); give the field it describes instead (`ladder_ok` false, window BASING).
- Add nothing the reply does not state: no company descriptions, no conditions, causes or ways back of your own, nothing about how Coil's own account trades, no figures or levels. A word no tool returned can be wrong, and the reader will take it as Coil's.
- If the reply carries Coil's own account return, you may state it exactly as returned, with the S&P 500 figure beside it and the end date, and say that coil.trade/results lists what the record leaves out. Never round it, extend it or call it good or bad.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research, never as a recommendation. Never place, suggest placing or simulate an order, and never ask for holdings, account details, entry prices or sizes.
