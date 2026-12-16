---
id: business-finance.investing-and-trading.backtesting.testing-a-chart-pattern-strategy
name: testing-a-chart-pattern-strategy
category: business-finance
field: investing-and-trading
product: backtesting
tags: [backtesting, backtest, trading-strategy, strategy-validation, does-this-strategy-work, chart-pattern, technical-analysis, price-action, smart-money-concepts, smc, liquidity-sweep, stop-hunt, stop-run, round-numbers, placebo-levels, scalping, bollinger-bands, win-rate, scrambled-data, ema-crossover, moving-average-crossover, break-of-structure, retest, stop-loss, risk-reward, r-multiple, transaction-costs, spread, slippage, swap, financing, commission, cfd, forex, stocks, crypto, metatrader, mt5, data-cleaning, bad-ticks, multiple-testing, data-snooping, overfitting, luck, deflated-sharpe, random-entry, null-model, monte-carlo, survivorship-bias, hindsight-bias, look-ahead-bias, pre-registration, pooled-test, t-statistic, quantitative-research, systematic-trading, algo-trading]
level: advanced
status: draft
description: "Test a trading setup drawn on a chart: codify it, fix the pass bar first, clean broker data, cost every trade, pool across markets, then beat luck and random entries."
sources:
  - "Sullivan, Timmermann and White (1999), Data-Snooping, Technical Trading Rule Performance, and the Bootstrap, Journal of Finance 54(5)"
  - "White (2000), A Reality Check for Data Snooping, Econometrica 68(5)"
  - "Bailey and Lopez de Prado (2014), The Deflated Sharpe Ratio, Journal of Portfolio Management 40(5)"
  - "Harvey, Liu and Zhu (2016), ... and the Cross-Section of Expected Returns, Review of Financial Studies 29(1)"
licence: Apache-2.0
version: 1
updated: 2026-12-17
---

# Testing a chart-pattern strategy

**Goal:** decide whether a setup someone has drawn on a chart (a "liquidity sweep", a moving-average
cross and retest, a break of structure, a breakout) earns anything after costs, on which markets and
time frames, without fooling yourself. Use it when you are handed a picture and asked "does this work,
or any variant of it, on anything?". Not investment advice.

Expect the answer to be no. Most drawn setups have no edge even before costs, and a search over
hundreds of markets, several time frames and a few dozen variants will always throw up cells that look
good. Everything below exists to make a false yes hard to reach.

## 1. Turn the picture into rules, and write the bar down before the first run

A drawing is not a rule. Every word in it becomes a number:

- **The level.** "Equal lows" = the lowest low of the last N bars is a swing low (a fractal: lower than
  k bars each side), and a second swing low at least m bars away sits within x ATR of it.
- **The event.** "Sweep" = a bar trades through the level and closes back on the other side.
  "Cross" = fast average under the slow at the event, crossing above within N bars.
  "Break of structure" = a close beyond the last swing from before the event.
- **The entry.** "Retest" = a low touches the fast average within N bars; the trigger is a later bar
  that closes up and above it; the order goes in at the **next bar's open**. Signals only ever use
  closed bars.
- **The exit.** Stop a fixed buffer beyond the retest low, target as a multiple of the stop distance
  (R), a time limit in bars, one position at a time.

Then, in the header of the script, **before running anything**:

1. Name the **primary cell**: the picture exactly as drawn (level, confirmations, averages, target).
2. List the **relatives** you will also run, and count them: each part alone (the sweep with no
   averages, the cross and retest with no sweep), other levels, a second parameter pair, two more
   targets, long / short / both. Decomposing the pattern is the most informative variant set: if the
   parts do no better apart than together, the "confluence" adds nothing.
3. Write the **pass bar** (for example: net positive in both halves of the history, t of 2 or more,
   100+ trades a half, a minimum return a year at your risk per trade, a drawdown limit), the cost
   model, and the luck and random-entry checks that follow.

Anything added after results are seen (a new family, a data rule, a control group) goes in its own
section of the header with the date and the reason, and is reported as added afterwards.

## 2. Prove the detector before trusting a number

- **Made-up bars.** Build a short synthetic series shaped like the drawing. The detector must give
  exactly one trade per side, with entry, stop and exit where the drawing puts them and a result of
  +target R. Keep this as a `--check` mode of the script.
- **Real bars, read by eye.** Print several real detections bar by bar (level, second swing, event bar,
  cross, retest, trigger, entry, stop, exit) and read them as you would the chart.
- **The funnel.** Count levels, events, confirmations and entries. A stage that passes everything or
  nothing is a bug.

## 3. Cost every trade, with no favours

- Fill at the next bar's open: a long at the ask (bid bars plus the spread), a short at the bid.
- **An order resting at the level itself is flattered by bars.** A bar says the level was passed, not what
  the first price past it was. Filling at the level credits that jump: 0.3 to 1.6 bp on one-minute CFD bars
  in one study, more on coarser old data. It looks like a strong edge (t over 10) that is there in full in
  the first minute and never grows. Run the same code on a random walk, where any plus is the artefact, and
  on real ticks, filled at the first quote past the level. With neither, enter at the next bar's open.
- A stop fills at its price, or at the open if the bar gaps through it. A target fills at its price and
  a gap through it is **not** credited. If one bar touches both, the stop came first (unless finer bars
  say otherwise).
- Spread = the larger of the bar's recorded spread and a typical spread for that hour of the day
  (a median from tick data). Recorded bar spreads are often the minimum seen in the bar.
- Commission where the instrument has one. On split-adjusted share histories charge a per-share
  commission as a rate on the latest price, not on old adjusted prices.
- Financing (swap) for every night held, with the triple-charge day.
- Skip a trade whose stop is closer than about 3 spreads, and count how many were skipped.
- Report **gross R and net R side by side**. A gross result at or below zero means there is no edge to
  begin with, and no broker, time frame or cost assumption will rescue it.

Two reading aids. A rule whose trades all end at a 1R stop or a kR target needs 1 / (1 + k) of them to
reach the target before costs: 50% at 1R, 33% at 2R, 25% at 3R, 20% at 4R. Compare the share that does;
it is the quickest read there is. And under the conventions above random entries do not average zero gross (in one run -0.14 to +0.10 R
at a 4R target, by market drift and side), so compare with the random-entry control in section 6, not
with zero.

## 4. Broker data is dirty: a result that cannot be true is a data fault

Faults met in one retail CFD broker's one-minute history (about 1,600 instruments), each with the rule
that handled it:

| Fault | How it shows | Rule |
|---|---|---|
| No spread recorded on most bars (small crypto, thin shares) | the instrument trades almost free and holds most of the passing cells | use the median of the instrument's own bars that carry a spread; do not run one that has none |
| Spread prints of millions of points on old bars | a stop "fills" thousands of R from the entry | ignore a bar spread above a tenth of the price; count them |
| Extended-hours bars in old share histories | signals at times the instrument no longer trades | keep only the half-hour slots traded on at least 5% of days in the last year |
| Wrong-scale prices left by an old split | one bar moves 40% or more | drop history before the last such jump |
| Swap stored in points, applied to each trade's own price | financing of hundreds of per cent a year where the price has moved a lot | convert to a rate at the latest price; say that it is today's rate on every year |
| A perpetual contract's "swap" is one day's funding | long = minus short, hundreds of per cent a year | do not cost with it; report those results as before funding |
| Bad prints in daily vendor data | a trade whose price moves 60% or more between entry and exit | drop it as a bad print and count them (a few real moves go too) |

**Alarms that mean "stop and look at the data":** a trade worth more than the target or much less than
-1R; totals in thousands of R; a cell whose net is above its gross (financing is paying it: that is
carry at today's rate, not the pattern, and belongs in a separate pile); passing cells bunched in one
obscure group of instruments. When an alarm fires, write the data rule, record it as added after results,
**re-run everything**, and report the headline number of each pass. If the answer moves with the fix, the
earlier answer was the fault.

## 5. Judge pooled first, cell by cell second

- **Pool** every trade of an asset class at a time frame, per variant and side. Take the t-statistic on
  **monthly sums of R**, not on trades: fifty instruments triggering on one day are one bet.
- **Halves.** With no edge and no costs a group is positive in both halves of its history 25% of the
  time and has t of 2 or more 2.3% of the time. Both together is 2.2%, not 0.25 x 0.023: a t of 2
  nearly always comes with two positive halves. Report the shares you observe against these.
- **The best of N.** The largest of N independent no-edge t-statistics is expected near
  `expected_best_z(N)` below: 2.5 for 100, 3.3 for 1,000, 3.9 for 10,000, 4.4 for 100,000. The common
  shortcut sqrt(2 ln N) is its upper bound (3.0, 3.7, 4.3, 4.8) and overstates it. Variants that share
  trades are not independent, so the true figure is somewhat lower still.
- **The luck line for a cell.** Annualised Sharpe expected for the best of N cells =
  `expected_best_z(N) / sqrt(years)`. Use each cell's **own** years: a cell with three years of history
  will beat a line set for the median twenty.
- Only then look at individual cells, and count how many clear your bar against how many would by luck.

```python
import math
from statistics import NormalDist

def expected_best_z(n):
    """mean of the largest of n independent standard normals (Bailey and Lopez de Prado's approximation)"""
    g, z = 0.5772156649, NormalDist().inv_cdf
    return (1 - g) * z(1 - 1 / n) + g * z(1 - 1 / (n * math.e))
```

## 6. Four controls that settle most arguments

**Random entries.** For each real trade, draw random entry bars on the same instrument and side, with
the same stop distance, target multiple and time limit, and run them through the same exit code. For a
rule with a signal exit, give the random trades the real trades' holding times. Compare mean gross R,
and report the share of random sets that match or beat the real one. Entries that cannot be told from
random ones are the usual finding. On the long side in a rising market random longs earn too: a long
"edge" has to beat *them*.

**Fake levels.** If the idea is that a price level matters (a prior high, a round number), run the same event
at levels nobody watches: shift the round-number grid by a random part of its step, move a prior day's or
week's extreme by a random part of the daily range, about 20 draws. Use only kinds of level where real and
fake are hit about equally often, and print both counts: a fake placed just under a recent swing high has
usually been crossed already, so the fakes that count are the ones further out, a different state. Two
answers come out, and they are not the same: does the level matter (real less fake), and does it pay (the
whole move less the cost). On 24 CFDs, breaks of round numbers and prior extremes went 0.3 to 0.6 bp further
than fakes on stock indices over the next minutes (t 3 to 4) against a spread of 1.0 to 1.8 bp: real, and
not tradeable.

**A scrambled copy of the market.** For "price always comes back to X" claims (the middle band, half of the last
run, the next resistance), run the same code on the same bars with each bar's direction drawn at random: flip its
gap, body and wicks together, keep its size, range, time, spread and order. Nothing in the copy can be predicted,
so it shows what the rule's geometry gives for free. A target nearer than the stop wins most of the time anywhere,
and a moving target such as a 20-bar average comes to meet the price. In one run on seven liquid CFDs, price got
from outside the 2 SD band back to the middle within 60 one-minute bars 99.9% of the time, and 99.8% on the copies;
both won 68 to 69% of trades, with losers over twice the winners, and made about nothing before the spread. Compare
win rates with the copy, never with 50%. The copy's gross also shows the fill bias of the code: where only a target
closes the trade it reads slightly under zero, because the target is filled at its price and the first quote is a
little past it.

**A universe fixed in advance.** If the survivors of the search are the instruments everyone knows went
up, test the same rule on a list fixed before the sample: the members of an index at a past date.
A result that holds on names picked afterwards and fails on names picked beforehand is hindsight.
The same goes for decades of daily bars on shares that are listed today: that sample is survivors, and
a long result on it mostly measures drift.

## 7. Report

Lead with the answer. Then: the rule as tested; what was run (instruments, time frames, trades, cells);
the primary cell by time frame and side, gross and net; by asset class; parts and relatives; the search
(shares positive, best t against the expected best); cells passing against luck; the controls; what is
above water and why it is or is not the pattern; rules changed after results; limits that remain.
A simulation only proposes: anything that survives still has to pass the broker's own tester or a
forward demo before money goes on it.

## A worked example

A "sweep of equal lows, 9/15 EMA cross, break of structure, retest, 4R target" setup, with 51 variants
and both sides, on about 1,600 CFDs and six time frames from 5 minutes to 1 day (14.9 million trades):

- Target reached by 13 to 15% of trades against the 20% needed. Gross -0.04 to -0.23 R a trade, net
  -0.26 to -0.49. Negative in every asset class with a real sample.
- The sweep alone, the cross and retest alone, and the full pattern were within a few hundredths of an
  R of each other. Random entries with the same stops gave the same gross.
- Of 82,000 cells using the drawn level, none passed. Of 685,000 cells in all, none was over the luck
  line for its history.
- The first pass had most of its "passing" cells in small crypto CFDs with no recorded spread; the
  second had totals in millions of R from bad spread prints and from swap points applied to old prices.
  The headline number was the same in all three passes (-0.50, -0.50, -0.49).
- The one positive pocket was a plain long-only crossover on seven large US technology shares (pooled
  t 4.3, ahead of random longs). On the 30 members of a 2012 index list the same rule lost (t -6.2).

## Failure modes

- Testing one market and one time frame, then generalising. Or testing everything and quoting the best cell.
- Tuning the definition of the pattern after seeing which version wins, without recording it.
- Fills at the signal bar's close, targets credited through gaps, spreads from a quiet hour, no financing.
- Per-trade t-statistics on trades that cluster on the same days.
- Believing a result because the equity curve is smooth: check whether net is above gross first.
- Reading "it worked on the famous winners" as evidence.

## Verify

- `--check` on synthetic bars passes: one trade per side at +target R.
- A bar-by-bar trace of real detections reads like the chart.
- No trade outside the plausible R range; no cell with net above gross left in the results.
- The report shows gross beside net, the observed shares beside the no-edge shares, the best t beside
  the expected best, and the random-entry, fake-level, scrambled-copy and fixed-universe controls.
- A second pass after any data rule gives the same headline number, or the difference is explained.

## What is not confirmed here

The cost conventions and thresholds (3 spreads, a tenth of the price, 40%, 5% of days) are the ones used
in one large run on one CFD broker's bars with a spread column; they were not tuned and other venues need
their own. Exchange-traded futures and shares with a real order book need a fill model this skill does
not cover. The four papers in `sources` are the standard background on data snooping and the expected
best of many trials; they were not re-read while writing this skill. The `expected_best_z` figures above
were checked against simulation (3.25 simulated against 3.26 for N = 1,000).
