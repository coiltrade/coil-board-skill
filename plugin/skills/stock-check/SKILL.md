---
name: stock-check
description: 'Use when the user asks about one named stock or ETF: "is NVDA a buy", whether it is a wait or a chase, why Coil is not buying it, how it looks, which way it is trending, whether earnings are close, or whether the trend of one they own still holds ("should I hold or sell it?"). Covers S&P 500, Nasdaq-100 and macro ETFs. Not for two or more tickers, Bitcoin or Ethereum, sizing a trade, price quotes, news or price targets.'
---

# Stock check

Reads a single name from the Coil connector using the free tools. Each reply states its own date and time.

## Steps

1. Take the ticker from the user's message. If it is ambiguous, ask which ticker they mean.
2. Call `get_stock_summary` with `symbol` set to the ticker, one symbol per call. It is one read with everything on the name: its percentile band, entry window, hold label, leadership flag, trading days to the next earnings report, the plain reason it is or is not a candidate today, its hold state, the technical rating and the gate of its book. Use `get_stock_read` only when the user wants just the headline fields. If the tools do not know the symbol, say the board does not list it and stop: do not list the directory's suggested symbols, no description of the company, no other sources to check, no offer to look at their holdings.
3. For a question about why a name is not at an entry window, report the `why_not` reasons as returned (`why_not` gives the same answer on its own), in plain words. Each reason carries a level: wait means wait for something to change, pass means pass on this one today. Give no way back that the reply does not state.
4. For which way a name is pointing, `get_technical_rating` returns the daily verdict and how many swing timeframes agree. Say the rating is new and its own record is still being built.
5. If the user owns the name, or asks whether to hold or sell it, also call `get_hold_state` with `symbol` set to the ticker. It reports the hold label and which deterioration conditions are true (the `watch_flags`), never reading the user's entry, size or account.
6. For market context, call `get_market_regime`; report only the verdict of the name's own book in one line, and leave the crypto book out.

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some apps get a message asking for a sign-in and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged, after the offer of a next read: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Open with the answer in one or two plain sentences, before any list. Shape only, with the facts taken from this reply: "The board lists this stock as WAIT: its sector isn't open to buy and it has no setup today."
- Then give the few facts that explain it as short bullets, under 150 words in all. Leave the rest out. Before the closing line, end with one short offer of a next read, such as the market read or the hold read. Never make the offer a question about the person.
- Say the date and time once, near the top, as "published" followed by the date and time. If a second read in the answer carries a different time, say it once beside that read. Never say when a read next updates or how often it changes, even if the reply does. Never use "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Print no field name, code word, null, true or false, no snake_case and no all-capitals mode word. Use the plain words in the list below; for a label that is not in it, give what the reply's own sentence says about it, or leave it out. Board labels such as READY, WAIT and CHASE stay, with their meaning beside them the first time.
- Leave out the engine's own stance, any risk/reward ratio, index price levels and counts of days into a rally.
- Report states as the board's labels ("the board lists this stock as WAIT"). Never say a stock "is a buy" or "is not a buy", never say to "act on" rows, never give a buy or sell instruction and never narrow a list to a shortlist of your own. The board describes conditions; a call or a shortlist from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows", "buying early is how a small loss starts" or "wait for the next one"); give the condition it describes instead (its sector is not open to buy, its window is BASING).
- Add nothing the reply does not state: no company descriptions (such as size or what it does), no conditions, causes or ways back of your own, no targets or stop levels, nothing about how Coil's own account trades. Leave the price and day change out unless the user asked for them; then give them as the reply states them. A word no tool returned can be wrong, and the reader will take it as Coil's.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research; the decision and the size belong to the user. Never place or suggest placing an order. Send only ticker symbols to the tools; do not ask for account details, entry prices or sizes.
- Stocks come first. The regime reply also carries a crypto book: leave it out of the answer unless the user asked about Bitcoin, Ethereum or crypto.

## Plain words

Translate with these and nothing else:

- NAMES_ON (the S&P 500 and Nasdaq-100 books): open for new buys of single stocks. Give the size the verdict states as full size or half size, never as a percent.
- RISK_OFF (the macro book) and CASH: closed, nothing new to buy. For Bitcoin and Ethereum, CASH means out of the market and IN means in it (long).
- "Stocks open to buy in" a list of sectors: the sectors whose stocks the board marks open to buy.
- READY: at an entry window. SETTING UP: forming, not yet inside its entry window. WAIT: no set-up yet. BASING: still building a base, with no set-up yet. CHASE: no entry now: the price has already run, or the move or the set-up carries a warning. FALLING: its trend is falling.
- Sector flag true or false: its sector is open or not open to buy. When it is null, say it is not stated.
- Trend state: cold is no live set-up and none close; building is no live set-up but a dip entry is close; firing is a long-entry set-up that is live.
- Buy band high or medium: say "high band" or "medium band".
- Hold label (LEAN HOLD, LEAN FLAT): give the first clause of the reply's own sentence for that name (such as "the trend holds", "weakened, not broken" or "the trend behind it has broken") and drop the sentences that follow it. A red or green light is its long-term (200-day) trend light, red or green; say no more than that.
- Leader: a trend and relative-strength flag, not a set-up. Say "a leader" or "not a leader".
- Trading days to earnings: none listed means no report within about 21 trading days.
- Watch flags: the reply's own plain sentences, without their codes.
- Rating: the daily verdict is up, neutral or down, and the swing view says how many of its three timeframes agree.
- Percentile band: say it as the reply does, such as "bottom quartile of the board".
