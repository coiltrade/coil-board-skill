---
name: sector-check
description: Use when the user asks which sectors are leading or lagging, where money is rotating, whether a sector such as energy, tech or health care is strong, what the strongest stocks in a sector are, or how bonds, gold or commodities are doing against stocks. Not for price quotes or forecasts.
---

# Sector check

Reads sector and macro rotation from the Coil connector using the free tools. Each reply states its own date and time.

## Steps

1. For a broad question, call `get_rotation`. It labels about 50 sector ETFs and macro instruments as GO (money already here), HOLDING (here but paused), TURNING (money arriving) or OUT (money left). It is a state map, not a buy list. Group by state, naming each GO, HOLDING, TURNING or OUT (not "lagging" or "leading") with those definitions; the free sample shows only the first few of each state, so say when a sector you were asked about is not in it.
2. For one sector, call `get_sector_read` with `sector` set to a sector name (for example `Energy` or `Information Technology`) or its ETF symbol (`XLE`, `XLK`). It returns the top three member stocks, the member count, a count of members by state and the sector's ETF row; an unknown value returns the sector directory, so use it to correct the input. For "is it strong", give those rows as returned, not a verdict of your own.
3. For market context, call `get_market_regime` and `get_market_leaders`.

## Live data

Use the `_live` tools only when the user asks for live or intraday data. Check `data_tier.tier` in the result: if it is `delayed`, the call returned the free read, not live data, so say that and that live data needs a Coil Live sign-in. Some clients get a PaymentRequired object and no data instead; treat it the same way. Do not retry in a loop.

## How to present results

- End every answer with this line, unchanged: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Timing: give the date and time each reply carries, and each separately when a reply holds two. Never say when a read next updates or how often it changes, even if the reply does: go by the date and time it carries. Describe timing only as "published <date> at <time>": never "morning read", "delayed", "old", "live", "next update" or a refresh rate.
- Report states as the board's labels and never rank sectors as picks or say "buy" a sector. The board describes conditions; a call from you would be advice. Do not repeat a note that tells the reader what to do (such as "act only on ... rows" or "buying early is how a small loss starts"); give the field it describes instead (`ladder_ok` false, window BASING).
- Add nothing the reply does not state: a bare symbol such as NEM or IAU stays a symbol unless the reply names it, with no description of what a fund or company holds or does, no conditions or causes of your own, nothing about how Coil's own account trades. A word no tool returned can be wrong, and the reader will take it as Coil's.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not say what the free read lacks. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research. Never place or suggest placing an order.
