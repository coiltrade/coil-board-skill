---
name: research-studies
description: Use when the user asks whether a trading idea has been tested, whether a strategy or signal has published evidence, what a backtest found, which studies exist on a topic such as breakouts, gap-ups, market breadth, chasing strong stocks or sector laggards, or how good, reliable or accurate Coil's own published record is. Not for testing the user's own strategy.
---

# Research studies

Finds published studies and Coil's graded record through the Coil connector. Both are free and need no sign-in.

## Steps

1. For a study question, call `list_research` with no arguments. It returns every published backtest study with its question, pre-registered verdict, evidence class and data window, plus where the full text is. Report the studies that fit: the question, the verdict, the evidence class and the data window. If none fits, say so; do not guess what a study would have found. The full texts are a paid read on coil.trade: say where they are and do not reconstruct them from a title.
2. For how good Coil's record is, call `get_market_regime` first. If its reply carries Coil's own account return, give it before the score tables, exactly as returned, with the S&P 500 figure beside it and the end date, never rounded, extended or called good or bad, and say that coil.trade/results lists what the record leaves out. If it does not, say the account's own record is at coil.trade/results. Then call `score_record` with `family` set to `top_decile` (the opportunity score) and again with `ready` (the entry-quality score). Report what each returns, with its dates: every period it lists, the days graded, hits and misses, the average excess over the audit's own control, the worst days, the last graded day and the date the audit was computed. Give no summary judgement either way: not "good", "bad", "coin flip" or "beat its controls", and no remark on the sample size beyond the reply's own. The reader can judge the numbers, and a verdict from you would be a claim Coil did not make.
3. `get_crypto_night` returns a free preview, trimmed to the top coin, that includes the overnight crypto study's receipts.

## How to present results

- End every answer with this line, unchanged: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Timing: give the dates each reply carries, as "published <date>" or "computed <date>". Never say when a read next updates or how often it changes, even if the reply does: go by the date and time it carries.
- Report verdicts as published, refuted and failed ones included; a refuted verdict is a result. A backtest or a graded record describes a past period and does not predict future results.
- Add nothing the reply does not state: no figures of your own, no causes, nothing about how Coil's own account trades.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research. Never place or suggest placing an order.
