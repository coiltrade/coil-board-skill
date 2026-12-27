---
name: stock-check
description: Use when the user asks about one specific stock or ETF by name or ticker: whether it is a buy, a wait or a chase, why it is not a buy right now, how it looks, which way it is trending, whether the trend of a stock they own still holds (including "should I hold or sell?"), or whether earnings are close. Covers S&P 500, Nasdaq-100 and macro ETFs. Not for price quotes, news, price targets or sizing a trade.
---

# Stock check

Reads a single name from the Coil connector using the free tools. Each reply states its own date and time.

## Steps

1. Take the ticker from the user's message. If it is ambiguous, ask which ticker they mean.
2. Call `get_stock_summary` with `symbol` set to the ticker, one symbol per call. It is one read with everything on the name: its percentile band, entry window, hold label, leadership flag, trading days to the next earnings report, the plain reason it is or is not a candidate today, its hold state, the technical rating and the gate of its book. Use `get_stock_read` only when the user wants just the headline fields. If the tools do not know the symbol, say the board does not list it and stop: do not list the directory's suggested symbols, no description of the company, no other sources to check, no offer to look at their holdings.
3. For a question about why a name is not at an entry window, report the `why_not` reasons as returned (`why_not` gives the same answer on its own). Each reason carries a level: wait means wait for something to change, pass means pass on this one today. Give the reasons in the tool's words and no way back that the reply does not state.
4. For which way a name is pointing, `get_technical_rating` returns the daily verdict and how many swing timeframes agree. Say the rating is new and its own record is still being built.
5. If the user owns the name, or asks whether to hold or sell it, also call `get_hold_state` with `symbol` set to the ticker. It takes at most three comma-separated symbols (for example `NVDA,AMD,BTC-USD`); tell the user about any it dropped. It reports the hold label and which deterioration conditions are true (the `watch_flags`), never reading the user's entry, size or account.
6. For market context, call `get_market_regime`.
7. For Bitcoin or Ethereum, use `BTC-USD` or `ETH-USD` with `get_hold_state`, or `get_crypto_trend`, which is one completed UTC close behind (report its `signal_close_date`).

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some clients get a PaymentRequired object and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Timing: give the date and time each reply carries, and each separately when a reply holds two (the board's and the rating's carry different times). Never say when a read next updates or how often it changes, even if the reply does: go by the date and time it carries. Describe timing only as "published <date> at <time>": never "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Report states as the board's labels: "the board lists NVDA as WAIT", "its entry window is BASING", and the band, hold label and true watch flags. Never say a stock "is a buy" or "is not a buy", and never give a buy or sell instruction. The board describes conditions; a call from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows" or "buying early is how a small loss starts"); give the field it describes instead (`ladder_ok` false, window BASING).
- Add nothing the reply does not state: no company descriptions (such as size or what it does), no conditions, causes or ways back of your own, no prices, targets or stop levels, nothing about how Coil's own account trades. A word no tool returned can be wrong, and the reader will take it as Coil's.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research; the decision and the size belong to the user. Never place or suggest placing an order. Send only ticker symbols to the tools; do not ask for account details, entry prices or sizes.
