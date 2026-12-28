---
name: sector-check
description: 'Use when the user asks which sectors are leading or lagging, where money is rotating, whether a sector such as energy, tech or health care is strong, what the strongest stocks in a sector are, or how bonds, gold or commodities are doing against stocks. Not for price quotes or forecasts.'
---

# Sector check

Reads sector and macro rotation from the Coil connector using the free tools. Each reply states its own date and time.

## Steps

1. For a broad question, call `get_rotation`. It labels about 50 sector ETFs and macro instruments as GO (money already here), HOLDING (here but paused), TURNING (money arriving) or OUT (money left). It is a state map, not a buy list. Group by state, naming each GO, HOLDING, TURNING or OUT (not "lagging" or "leading") with those definitions; the free sample shows only the first few of each state, so say when a sector you were asked about is not in it.
2. For one sector, call `get_sector_read` with `sector` set to a sector name (for example `Energy` or `Information Technology`) or its ETF symbol (`XLE`, `XLK`). It returns the top three member stocks, the member count, a count of members by state and the sector's ETF row; an unknown value returns the sector directory, so use it to correct the input. For "is it strong", give those rows as returned, not a verdict of your own.
3. Only when the user asks about the market around the sectors, or about the leading stocks, also call `get_market_regime` and `get_market_leaders`, and leave the crypto book out unless asked.

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some apps get a message asking for a sign-in and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged, after the offer of a next read: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Open with the answer in one or two plain sentences, before any list. Shape only, with the facts taken from this reply: "Money is already in three sectors (the board's GO state) and arriving in three more."
- Then give the few facts that explain it as short bullets, under 150 words in all. Leave the rest out. Before the closing line, end with one short offer of a next read, such as one sector's leading stocks. Never make the offer a question about the person.
- Say the date and time once, near the top, as "published" followed by the date and time. If a second read in the answer carries a different time, say it once beside that read. Never say when a read next updates or how often it changes, even if the reply does. Never use "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Print no field name, code word, null, true or false, no snake_case and no all-capitals mode word. Use the plain words in the list below; for a label that is not in it, give what the reply's own sentence says about it, or leave it out. Board labels such as READY, WAIT and CHASE stay, with their meaning beside them the first time.
- Leave out the engine's own stance, any risk/reward ratio, index price levels and counts of days into a rally.
- Report states as the board's labels ("the board lists this stock as WAIT"). Never say a stock "is a buy" or "is not a buy", never say to "act on" rows, never give a buy or sell instruction and never narrow a list to a shortlist of your own. The board describes conditions; a call or a shortlist from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows", "buying early is how a small loss starts" or "wait for the next one"); give the condition it describes instead (its sector is not open to buy, its window is BASING).
- Never rank sectors as picks or say "buy" a sector. Name each sector as the reply does, with its symbol in brackets; a bare symbol such as NEM or IAU stays a symbol unless the reply names it.
- Add nothing the reply does not state: no description of what a fund or company holds or does, no conditions or causes of your own, nothing about how Coil's own account trades.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not say what the free read lacks. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research. Never place or suggest placing an order.
- Stocks come first. The regime reply also carries a crypto book: leave it out of the answer unless the user asked about Bitcoin, Ethereum or crypto.

## Plain words

Translate with these and nothing else:

- GO: money is already here. TURNING: money is arriving. HOLDING: money is here and the move has paused. OUT: money has left.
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
