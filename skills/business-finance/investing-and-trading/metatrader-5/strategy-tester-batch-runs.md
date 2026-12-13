---
id: business-finance.investing-and-trading.metatrader-5.strategy-tester-batch-runs
name: strategy-tester-batch-runs
category: business-finance
field: investing-and-trading
product: metatrader-5
tags: [metatrader-5, mt5, metatrader, strategy-tester, backtest, backtesting, batch-backtest, backtest-queue, unattended, command-line, headless, expert-advisor, ea, mql5, tester-config, ini-file, config-file, tester-inputs, input-parameters, inherited-inputs, stale-inputs, wrong-inputs, half-the-trades, results-changed, execution-delay, random-delay, executionmode, fill-delay, latency, slippage, real-ticks, every-tick, test-report, drawdown, maximal-drawdown, relative-drawdown, lot-step, small-deposit, re-baseline, rebaseline, reproducibility, deterministic, forex, cfd, algo-trading, algorithmic-trading, automated-trading, trading-bot, trading-robot]
level: practitioner
status: draft
description: "Run MetaTrader 5 Strategy Tester batches from config files and prove each run used the inputs and fill delay you meant: list every input, check the report header, re-baseline on a change."
sources:
  - "MetaTrader 5 Help, Platform Start: the configuration file at startup ([Tester] and [TesterInputs] sections), https://www.metatrader5.com/en/terminal/help/start_advanced/start"
  - "MetaTrader 5 Help, Strategy Testing: the testing report (maximal and relative drawdown), https://www.metatrader5.com/en/terminal/help/algotrading/testing_report"
  - "MQL5 Python integration reference: history_orders_get (time_setup_msc, time_done_msc), https://www.mql5.com/en/docs/python_metatrader5"
  - "Own measurements, December 2026: about 130 single tests of several Expert Advisors on real ticks, 2017 to 2026, each run with a random delay and with none; one live account's fills"
licence: Apache-2.0
version: 1
updated: 2026-12-14
---

# Strategy Tester batch runs

**Goal:** run a queue of MetaTrader 5 Strategy Tester single tests from config files, unattended, and
be able to prove afterwards that every run used the inputs and the execution model you meant. Use it
when you keep a set of standing backtests (one per strategy, per account, per variant) and compare new
runs against them.

Two things silently corrupt such a set, and neither raises an error:

1. **A config that leaves an input out does not get the Expert Advisor's default. It gets whatever the
   previous run of that Expert Advisor used.**
2. **A run with the random execution delay and a run without it are different experiments.** Mixing
   them in one comparison measures the delay, not your change.

## 1. The config file

```ini
[Tester]
Expert=Folder\MyEA.ex5
Symbol=XAUUSD
Period=M1
Optimization=0
Model=4
FromDate=2017.06.01
ToDate=2026.10.09
ForwardMode=0
Deposit=100000
Currency=USD
ProfitInPips=0
Leverage=30
ExecutionMode=0
Visual=0
Report=gold_range_base
ReplaceReport=1
ShutdownTerminal=1
[TesterInputs]
OpenHour=16||16||0||16||N
StopATRPct=20.0||20.0||0||20.0||N
UseFilter=false||false||0||true||N
NewsFile=news.txt
```

- `Model=4` is "every tick based on real ticks". `ExecutionMode=0` fills with no delay, `-1` adds a
  random delay, a positive number is a fixed delay in milliseconds. Only `Model=4` with
  `ExecutionMode` `0` and `-1` were exercised for this skill; the other values are from the vendor's
  help.
- An input line is `name=value||start||step||stop||N`. The last field is `Y` only for a parameter that
  an optimisation steps through.
- `Report=` with a bare name writes `<name>.htm` into the terminal's data folder. Give every config
  its own report name, and use that name for the config file too, so a report can always be traced to
  its config.

## 2. Running a queue

Launch one test at a time: `terminal64.exe /config:<full path to the .ini>`. With
`ShutdownTerminal=1` the terminal exits when the test ends. Around that:

- **No other copy of that terminal may be running.** Close the interactive one first.
- **Wait on the process list, not on the launcher.** The launcher can return before the terminal has
  finished. Poll until `terminal64` is gone.
- **Before the next launch, `terminal64` and `metatester64` (the tester agent) must both be gone.**
  Started while the previous agent is still closing, the next launch exits at once and runs no test.
- **A missing report is a failed run.** After the terminal exits, copy `<name>.htm` out of the data
  folder; if it is not there, log the config as failed. Do not let the queue pass over it silently.
- Write a start line and a done line with the time for every config, and an end marker when the
  queue finishes. A queue that died halfway looks exactly like a short queue otherwise.
- Budget memory. A nine-year real-tick test of an index, gold or crypto symbol held 8 to 10 GB and
  took one to three minutes. One light process beside it was fine; do not run CPU-bound jobs on
  every core beside it.

## 3. Every config lists every input

The Tester remembers the inputs of the last run of each Expert Advisor. A config overrides only the
inputs it lists:

- **An input the config does not list keeps the last run's value**, not the default written in the
  source code.
- **A text input listed with an empty value (`NewsFile=`) also keeps the last run's value.** An empty
  value does not clear it.

What that looked like in practice, over two queues of 126 configs:

- A gold config did not list a "take no long trade above this price" input. It ran straight after a
  currency-pair config of the same Expert Advisor that set it to 159. Gold trades far above 159, so
  the run took no long trade at all: 753 trades where the baseline had 1,427, every one a short, and
  the profit gone. No error, no warning, a complete-looking report.
- A config that listed 17 of its Expert Advisor's 46 inputs inherited the same value, and a daily
  loss limit of 3% where its own was 6%.
- Twelve reports had inherited a text input (a news file name, a reference symbol). They were
  harmless only because the number that switches that feature on was listed as 0 in the same config.

Of the 126 configs, written over several months, 46 left at least one input out. Most had been
written before a newer input was added to the Expert Advisor.

**The rule:**

1. A config lists every input of its Expert Advisor, including the ones "at default". Generate the
   configs from one template for each Expert Advisor rather than by copying an old config.
2. When an input is added to an Expert Advisor, add it to every existing config in the same change.
3. Do not rely on an empty text input. Give the feature a numeric or boolean switch, list that, and
   treat the text input as holding anything.
4. After every queue, check each report against its config (next part). Order-dependent faults do not
   show when a config is run alone, so a spot check of one run proves nothing.

Not confirmed: where the terminal stores the remembered values, whether some placeholder value forces
a text input empty, and whether optimisation runs behave the same way.

## 4. Check what each run used

The report's header lists every input with the value the run used, as `Inputs:` rows of
`name=value`. That is the evidence. Compare it with the config after every queue:

```python
"""python check_inputs.py <config.ini> <report.htm> [more pairs]   exit 1 if any run differs"""
import re, sys


def text(path):
    raw = open(path, 'rb').read()                      # MT5 writes its reports in UTF-16
    return raw.decode('utf-16' if raw[:2] in (b'\xff\xfe', b'\xfe\xff') else 'utf-8', 'replace')


def used(report):
    """inputs as the run used them: the 'Inputs:' rows of the report's header"""
    out, on = {}, False
    for row in re.findall(r'<tr[^>]*>(.*?)</tr>', text(report), re.S | re.I):
        c = [re.sub(r'<[^>]+>', '', x).strip() for x in re.findall(r'<t[dh][^>]*>(.*?)</t[dh]>', row, re.S | re.I)]
        c = [x for x in c if x]
        if not c: continue
        if c[0] == 'Inputs:': on, c = True, c[1:]
        elif on and not (len(c) == 1 and '=' in c[0]): break
        if on and c:
            k, _, v = c[0].partition('=')
            out[k.strip()] = v.strip()
    return out


def listed(config):
    body = text(config).split('[TesterInputs]', 1)[1].split('\n[', 1)[0]
    return {k.strip(): v.split('||')[0].strip() for k, v in (ln.split('=', 1) for ln in body.splitlines() if '=' in ln)}


def same(a, b):
    try: return float(a) == float(b)
    except ValueError: return a.lower() == b.lower()


def check(config, report):
    want, got = listed(config), used(report)
    assert got, f'no Inputs rows found in {report}'
    return {k: (want.get(k, 'NOT LISTED'), v) for k, v in got.items() if k not in want or not same(want[k], v)}


if __name__ == '__main__':
    bad = 0
    for config, report in zip(sys.argv[1::2], sys.argv[2::2]):
        d = check(config, report)
        bad += bool(d)
        print(report, 'ok' if not d else d)
    sys.exit(1 if bad else 0)
```

It prints, for example, `{'RefSymbol': ('', 'US500')}` for an inherited text input and
`{'SizeBalance': ('NOT LISTED', '0')}` for an input the config leaves out. When a run replaces an
older report, compare the two headers the same way: an input that changed between them is a change in
the experiment, whatever the reason.

Also look at the result itself. The inherited-input fault above was found because the trade count
halved in every year, not by a check. After a re-run, compare with the report it replaces: trade
count, long and short counts, and the result year by year.

## 5. The execution delay is part of the experiment

`ExecutionMode=-1` makes every market order wait a random time. Measured by matching each trade of a
delayed run with the same trade of a no-delay run (same Expert Advisor and inputs, same day and
side), about 8,500 trades on 11 strategies:

- **The wait:** a median of 4 to 5 seconds, 95% within 12 to 16 seconds, the longest 18 seconds, and
  none at all on 6 to 12% of trades. Closes sent by the Expert Advisor (a timed exit) waited the same
  way. A stop-loss or take-profit is not an order the Expert Advisor sends at that moment, and exit
  prices matched to a hundredth of an R on average.
- **What it cost:** a breakout entry is moving away when the order goes in, so the wait made the
  entry 0.01 to 0.04 R worse on average (R = the stop distance), and up to about 1 R on single
  trades. On two strategies that was a quarter and a third of the whole edge (+0.151 to +0.200 R a
  trade, and +0.089 to +0.130). Strategies that fade a move got a slightly better price from the wait
  and made slightly less without it.
- **Risk moved too:** the position is sized on the price asked for, so a late fill put the entry
  further from the stop. Strategies sized at 1% of the balance had single losses of 1.15 to 2.7% in
  the delayed runs and 1.02 to 1.06% with no delay.
- **A delayed run is one draw.** One config run six times with the delay gave 30.2 to 30.6% a year.
  Two configs whose only difference was a loss limit that the no-delay runs never reached gave 924
  and 925 trades and different profits with the delay, and the same 919 trades and the same profit to
  the dollar without it.

**Choose the mode from your own fills, then use it everywhere.** Take the time from order setup to
fill for every live trade (`time_done_msc - time_setup_msc` on the orders of
`history_orders_get` in the Python integration). On the account measured, all 157 trades filled
within 155 ms, median 53 ms: nothing like seconds, so the tests moved to no delay. Then match live
trades with the tester's trades of the same day and side on both bases. There, live entries were
0.003 R worse than the no-delay tester's over 90 trades, and closer to it than to the delayed run on
56 trades against 23. Totals over seven weeks could not tell the bases apart
(+37.4 R live, +36.6 and +38.0 tested), so judge on the entry gap, and repeat the comparison as live
trades accumulate. No delay is the tester's ideal: it never requotes or rejects, so keep watching the
gap.

## 6. Changing the standard: re-baseline everything

When the execution mode, the tick model, the data or the Expert Advisor's sizing changes, every
standing report is on the old basis.

1. Change the setting in every config and in whatever writes new configs.
2. **Copy the old reports to a dated folder before the first re-run, and keep them.** `ReplaceReport=1`
   overwrites, and the old set is the only "before".
3. Record the cut-over time. A report older than it is on the old basis; never compare across it.
4. Re-run every standing config, not only the ones you care about today. Then run the check of part 4
   on all of them.
5. Compare report by report (net profit, trades, profit factor, drawdown) and strategy by strategy on
   a measure that does not depend on the report's own lot sizes: R a trade, or the return with every
   trade re-sized to a fixed risk.
6. Re-run whatever reads the reports: a portfolio replay, a drawdown limit, a prop-firm loss limit.
7. Restate published figures in one step, after whoever owns them has agreed. Until then label each
   figure with its basis.

For scale: on 97 reports, moving from random delay to no delay raised net profit on 75 and lowered it
on 22, with a median change of +12%. Trade counts differed on 21, by nine trades at most.

## 7. Reading two reports side by side

- **A small deposit turns lot rounding into noise.** With a 0.01 lot step and trades of 0.05 to 0.15
  lots, one step is about a tenth of a trade. Two runs of one strategy on a 3,000 deposit had the same
  491 trades and the same sum of R (9.86 and 9.87), and net profits 10.8% apart, because one run
  sized a step smaller on 60 trades. On a large deposit the same pair differed by 1.1%. Compare R, or
  test on a deposit where the lot step is under 1% of a trade.
- **"Maximal" drawdown is the largest in money; "relative" is the largest in per cent.** The
  percentage printed beside the maximal figure is what that fall was at the time. On a compounding
  account the largest fall in money is usually late and small in per cent. Two runs printed maximal
  drawdowns of 15.5% and 22.5% while their relative drawdowns were 22.8% and 22.5%: the same curve,
  with the "largest in money" landing on a different fall. Quote the relative figure for "worst
  fall".
- **The tester agent's log is where the Expert Advisor's `Print` lines go**: under the tester's data
  folder, in `Agent-127.0.0.1-3000/logs/<date>.log`. It is UTF-16 and reaches hundreds of megabytes
  after a night of real-tick runs. Search it in binary chunks for a UTF-16-encoded pattern
  (`'cannot read'.encode('utf-16-le')`), carrying the tail of each chunk over to the next, rather
  than loading it.

## Self-check

A queue is good when all of these hold:

- One report for each config, and the queue log ends with its end marker and no failed run.
- The check of part 4 prints nothing but inputs you can explain.
- Every re-run is within a few trades of the report it replaces, with both sides still trading, and
  tracks it year by year. A count that halves is a fault, not a finding.
- Every report in a comparison is on the same execution mode, tick model and build, and dated after
  the last cut-over.
- The agent log has no "cannot read" or "file not found" line from the Expert Advisor.
