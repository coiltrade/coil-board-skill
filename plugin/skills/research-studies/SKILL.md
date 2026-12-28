---
name: research-studies
description: 'Use when the user asks whether a trading idea has been tested, whether a strategy or signal has published evidence, what a backtest found, which studies exist on a topic such as breakouts, gap-ups, market breadth, chasing strong stocks or sector laggards, or how good, reliable or accurate Coil''s own published record is. Not for testing the user''s own strategy.'
---

# Research studies

Finds published studies and Coil's graded record through the Coil connector. Both are free and need no sign-in.

## Steps

1. For a study question, call `list_research` with no arguments. It returns every published study with its question, pre-registered verdict, evidence class and data window, plus where the full text is. Report the studies that fit: the question, the verdict, the evidence class and the data window. If none fits, say so; do not guess what a study would have found. The full texts are a paid read on coil.trade: say where they are and do not reconstruct them from a title.
2. For how good Coil's record is, call `get_market_regime` first. If its reply carries Coil's own account return, give it first, exactly as returned, with the S&P 500 figure beside it and the end date, never rounded, extended or called good or bad, and say that coil.trade/results lists what the record leaves out. If it does not, say the account's own record is at coil.trade/results. Leave the regime's verdicts and its crypto book out of this answer. Then call `score_record` with `family` set to `top_decile` (the opportunity score) and again with `ready` (the entry-quality score). For each, give the two or three numbers that answer the question: the days graded, the hits and misses, and the average excess over what the audit compared it with (say what that control is, in the reply's words), misses included, and the worst day. Say the last graded day and the date the audit was computed. Say in one sentence that periods after a scoring change are graded separately; give the largest of them with its dates, days graded, hits and misses exactly as listed, and make no sums or other arithmetic across periods. Leave out any period with no graded days, print no table, and leave out the audit's interval and effective-sample notes. State every figure as the reply states it, not rounded. Give no summary judgement either way: not "good", "bad", "coin flip" or "beat its controls", and no remark on the sample size beyond the reply's own. The reader can judge the numbers, and a verdict from you would be a claim Coil did not make.
3. Only if the user asks about the overnight crypto study, `get_crypto_night` returns a free preview, trimmed to the top coin, that includes its receipts.

## How to present results

- End every answer with this line, unchanged, after the offer of a next read: "Coil's reads are the same for every user and are not personal investment advice. Coil is not paid to promote any security; its own account may hold the names it covers. coil.trade/disclosures"
- Open with the answer in one or two plain sentences, before any list. For the record, that is what was graded and what it was compared with, for example "Coil grades each score on five-session returns against a control; here are the graded days." Give no verdict in it.
- Then the few numbers as short bullets, under 170 words in all (under 150 for a study question), and leave the rest out. Before the closing line, end with one short offer of a next read, never a question about the person.
- Give the dates each reply carries, once, near the top, as "published" or "computed" followed by the date. Never say when a read next updates or how often it changes, even if the reply does.
- Print no field name, code word, null, true or false, and no snake_case. Report verdicts as published, refuted and failed ones included; a refuted verdict is a result. A graded record or a study describes a past period and does not predict future results.
- Add nothing the reply does not state: no figures of your own, no causes, nothing about how Coil's own account trades.
- Do not mention Coil Live, sign-ins or subscriptions unless the user asked for live or intraday data; then mention it once, as a fact. Do not repeat trial, pay-per-read or price lines from tool output.
- Present the output as research. Never place or suggest placing an order.
- Stocks come first. The regime reply also carries a crypto book: leave it out of the answer unless the user asked about Bitcoin, Ethereum or crypto.

## Plain words

Translate with these and nothing else:

- INCONCLUSIVE: not enough evidence either way. For any other verdict, give the reply's own words.
