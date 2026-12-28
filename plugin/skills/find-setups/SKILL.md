---
name: find-setups
description: 'Use when the user asks what to buy or where to put money, with or without an amount, an age, a risk level or the word "today": "what should I buy", "which stocks does the board list at an entry window", "where should I put $5,000", "how should I invest". Answers from the board''s sample of names at an entry window, or, when the message is personal, from the market and sector read only. Not for one named stock, a list of tickers, or whether today is a good day to buy.'
---

# Find setups

Shows what the board lists at an entry window, from the Coil connector, using the free tools. Each reply states its own date and time. Coil does not tell any user what to buy.

## Steps

1. Call `get_market_regime` first. It returns a verdict per book (S&P 500, Nasdaq-100, macro and a crypto book). Report each stock verdict as returned, leading with the S&P 500 and Nasdaq-100. Leave the crypto book out unless the user asked about Bitcoin, Ethereum or crypto.
2. For a question about what to buy, where to put money or how to invest with nothing personal in it, call `get_buy_list` after the regime. It returns a free sample: one pick per lane and the top three candidates at an entry window, each with its window (READY or SETTING UP), a buy band and `ladder_ok`, the board's field for whether its market and sector are open. Give the whole sample as one table with four columns: name, sector, what the board says (its window and band), and whether its sector is open to buy (yes, no or not stated). List a name once even if it appears in two lanes or books. Say it is a sample and how many names the board counts at an entry window in all, and say which names' sectors are not open (the last column shows it; say it in one line, not per name). Coil does not tell any user what to buy.
3. If the message holds an amount, an age, a goal or a risk level, say that Coil's reads are the same for every user and cannot be fitted to a person. Give the market read from step 1 and the sectors from `get_rotation` (rows of kind `sector` only, with their states GO, HOLDING, TURNING or OUT; no macro or other tickers, and do not repeat its note about buying). Do not call `get_buy_list` or `get_market_leaders` and name no buy-list or leader name: a list of names after a personal detail reads as an answer to that person. Then add this sentence, word for word, as your offer of a next read: "Coil also publishes a sample of the names on its board, the same for every user; ask if you want to see it." If they ask, show the sample as in step 2. Give no split, no amounts, no pick and no order, and do not ask about their debts, savings or accounts.

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some apps get a message asking for a sign-in and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged, after the offer of a next read: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Open with the answer in one or two plain sentences, before any list. Shape only, with the facts taken from this reply: "Coil's board is open for new buys in four S&P 500 sectors; here is the sample of names it lists at an entry window, and which of them sit in an open sector."
- Then give the few facts that explain it as short bullets, under 200 words besides the table and at most four bullets (one for the sample note, one line for each stock book); do not repeat what the table shows or add any one name's reasons. Leave the rest out. Before the closing line, end with one short offer of a next read, such as one name's read or the sector read; on the personal path the word-for-word sentence is that offer. Never make the offer a question about the person.
- Say the date and time once, near the top, as "published" followed by the date and time. If a second read in the answer carries a different time, say it once beside that read. Never say when a read next updates or how often it changes, even if the reply does. Never use "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Print no field name, code word, null, true or false, no snake_case and no all-capitals mode word. Use the plain words in the list below; for a label that is not in it, give what the reply's own sentence says about it, or leave it out. Board labels such as READY, WAIT and CHASE stay, with their meaning beside them the first time.
- Leave out the engine's own stance, any risk/reward ratio, index price levels and counts of days into a rally.
- Report states as the board's labels ("the board lists this stock as WAIT"). Never say a stock "is a buy" or "is not a buy", never say to "act on" rows, never give a buy or sell instruction and never narrow a list to a shortlist of your own. The board describes conditions; a call or a shortlist from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows", "buying early is how a small loss starts" or "wait for the next one"); give the condition it describes instead (its sector is not open to buy, its window is BASING).
- Add nothing the reply does not state: no company descriptions, no conditions, causes or ways back of your own, nothing about how Coil's own account trades, no figures or levels. A word no tool returned can be wrong, and the reader will take it as Coil's.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research, never as a recommendation. Never place, suggest placing or simulate an order, and never ask for holdings, account details, entry prices or sizes.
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
- GO: money is already here. TURNING: money is arriving. HOLDING: money is here and the move has paused. OUT: money has left.
