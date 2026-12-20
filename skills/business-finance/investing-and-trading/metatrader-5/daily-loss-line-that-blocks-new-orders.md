---
id: business-finance.investing-and-trading.metatrader-5.daily-loss-line-that-blocks-new-orders
name: daily-loss-line-that-blocks-new-orders
category: business-finance
field: investing-and-trading
product: metatrader-5
tags: [metatrader-5, mt5, metatrader, mql5, expert-advisor, ea, trading-bot, algo-trading, daily-loss-limit, daily-loss-line, daily-stop, max-daily-loss, circuit-breaker, kill-switch, risk-guard, risk-management, no-new-trades, block-new-orders, realised-loss, closed-trades, historyselect, deal-history, magic-number, strategy-tester, backtest, regression-test, trade-for-trade, pre-registration, chart-file, chr, ea-inputs, input-default, install, deploy, prop-firm, drawdown-limit]
level: practitioner
status: draft
description: "Give an MQL5 Expert Advisor a daily loss line that refuses new orders and never closes a trade, and prove it in the Strategy Tester before it goes on a live chart."
sources:
  - "MQL5 Reference, HistorySelect: https://www.mql5.com/en/docs/trading/historyselect"
  - "MQL5 Reference, HistoryDealGetTicket (history must be selected first): https://www.mql5.com/en/docs/trading/historydealgetticket"
  - "MQL5 Reference, Deal Properties (DEAL_MAGIC, DEAL_ENTRY, DEAL_PROFIT, DEAL_SWAP, DEAL_COMMISSION): https://www.mql5.com/en/docs/constants/tradingconstants/dealproperties"
  - "Own work, December 2026: the line added to two Expert Advisors, 21 Strategy Tester single tests on real ticks from March 2018 (old build against new, at the production level and at a trip level), then installed on ten charts of one terminal"
licence: Apache-2.0
version: 1
updated: 2026-12-20
aliases: []
---

# A daily loss line that blocks new orders, and its proof

**Goal:** once the day's closed trades have lost a set share of the account, the Expert
Advisor sends no new order until the next day, and every trade already open runs to its
own exit. Then show in the Strategy Tester that the new build does exactly that and
nothing else, before it touches a chart that trades money.

Use it when an account runs several Expert Advisors or charts and you want one line
across all of them that means "something has gone wrong today": a stop that did not
work, a large slip, a run of full losses.

## 1. Decide what the line is, before writing code

Three choices decide how the guard behaves on its worst day.

| Choice | Take | Why |
|---|---|---|
| What counts | Closed trades only | Open profit swings through any line and back. A guard that counts it fires on a fall that the trades' own stops were already handling. |
| What it does | Refuses new orders | A guard that closes positions turns an open loss into a realised one at a moment no strategy chose. Every trade already has a stop: that is its exit. |
| Whose trades | Every Expert Advisor trade on the account: any magic number except 0 (trades placed by hand) | The line is about the account's day, so every chart stops on it, including the charts that did not lose. |

Seen on a live account before this design: a guard of the other kind (open trades
counted, the chart's position closed) ended a trade that was still inside its stop, so
a loss was realised with no stop hit.

**Pick the level from the account's own arithmetic.** Add up what the account loses if
every chart is stopped out once on the same day, twice for a chart that can re-enter or
reverse. A line at or under that sum can be touched on a bad but ordinary day with
nothing broken. A line well above it marks a fault. Worked case: ten charts summed to
about 10% of the balance, so a line at 10% could fire with every stop working; it was
set at 20%.

**"Today" is the trade server's day** (`TimeCurrent()`), not the computer's and not the
exchange's. Say so in the input's comment.

## 2. The code

```mql5
input double NoNewAfterLossPct = 0;   // once today's closed EA trades (any magic except 0) have lost this % of the
                                      // day's starting balance, send no new order until tomorrow; open trades are
                                      // not counted and never closed (0 = off)

// today's loss on the closed EA trades of the account, as % of the day's starting balance
double ClosedDayLossPct()
{
   datetime dayStart = TimeCurrent() - TimeCurrent() % 86400;      // the server day
   double closed = 0;
   if(HistorySelect(dayStart, TimeCurrent() + 60))
      for(int i = HistoryDealsTotal() - 1; i >= 0; i--)
      {
         ulong d = HistoryDealGetTicket(i);
         if(HistoryDealGetInteger(d, DEAL_MAGIC) == 0 || HistoryDealGetInteger(d, DEAL_ENTRY) == DEAL_ENTRY_IN) continue;
         closed += HistoryDealGetDouble(d, DEAL_PROFIT) + HistoryDealGetDouble(d, DEAL_SWAP) + HistoryDealGetDouble(d, DEAL_COMMISSION);
      }
   double startBal = AccountInfoDouble(ACCOUNT_BALANCE) - closed;
   return startBal > 0 ? -closed / startBal * 100 : 0;
}
```

At the one place every order leaves from:

```mql5
   if(NoNewAfterLossPct > 0)
   {
      double lost = ClosedDayLossPct();
      if(lost >= NoNewAfterLossPct)
      {
         PrintFormat("%s SAFETY: closed EA trades lost %.1f%% today (limit %.1f%%), no new trade until tomorrow",
                     _Symbol, lost, NoNewAfterLossPct);
         return false;
      }
   }
```

What matters in it:

- **The check sits where the order goes out, not in `OnTick`.** Every entry path must
  pass it: the first entry, a reverse after a stop-out, a re-entry, each mode of an
  Expert Advisor that has several. If all entries already go through one `Open()`
  function, the check is its first lines. If they are sent from several places, list
  every call that sends an order and confirm each one passes the check.
- **Nothing in the guard closes anything.** The diff adds no close call. The loop does
  not filter by symbol or by this chart's own magic number: it must see the other
  charts' losses.
- **In an Expert Advisor that takes one entry a day, set the day's "done" flag before
  the check,** so that a refused entry is not retried and logged on every tick.
- The history is read only when an order is about to go out, so its cost does not
  matter. `HistorySelect` must be called before the deal functions: they read the list
  it builds.
- The sum takes exits only (`DEAL_ENTRY_IN` is skipped): the profit, swap and
  commission of each closing deal. A commission booked on the entry deal is left out.
- The starting balance is today's balance less today's closed result, so a deposit made
  during the day raises the base the percentage is taken on.
- Adding to an open position is a separate order path. Decide whether it counts as a new
  order and say which in the comment. In the worked case it was left uncovered, because
  no chart used it, and the write-up said so.
- The Expert Advisor's own emergency closes (a position found without a stop, a second
  position on a chart that should hold one) are not daily-loss logic. Leave them.

## 3. Prove it in the Strategy Tester: three bars, written before the first run

Write the bars down and date them (a commit does it), then run. Any difference means no
install.

**A. At the level the charts will carry, nothing moves.** For every chart that gets the
new build: the build it runs now with its guard off, against the new build with the
line at the production level. Same dates, same deposit, both run the same day. Compare
trade for trade on open time, close time, side, lots, entry, exit, stop and profit.

One chart on a large deposit never loses the production level in a day, so the guard
does not fire in these runs. That is what bar A is for: a recompile carries every other
edit made to the source since the last build, and this is the run that shows none of
them changed a trade.

**B. At a trip level, it blocks and never closes.** Set the line so low that one full
loss passes it (0.5% where a stop costs 1%), on a configuration with more than one
entry on a server day. If the strategy trades once a day, build a test configuration
that does not: switch on its reverse-after-stop option, or lengthen the hold so that
yesterday's trade closes a few minutes before today's entry. That close then falls in
today's server day and counts.

Run it with the guard off and at the trip level, then work out from the two trade lists
what the guard should have done:

- a trade of the guard-off run is expected in the trip run unless the trip run's own
  trades, closed earlier that server day, had already lost the trip level of the day's
  starting balance when it would have opened;
- a close in the same second as the open counts as earlier (a reverse opens in the
  second its first trade is stopped);
- compare the expected list with the trip run on open time, close time, side, entry,
  exit and stop, and not on lots or profit: fewer trades mean another balance and other
  lot sizes.

Pass means the two lists are equal, the number blocked is above zero (a run that blocks
nothing proves nothing), and the trip run's exits are only the strategy's own kinds
(stop, target, time), so no trade ended early.

**C. A chart whose build is not replaced but whose value changes** gets one run at the
new value, compared with its stored reference report.

Worked numbers, from the 21 runs: bar A on five charts, 217, 143, 193, 129 and 332
trades, each identical on both builds. Bar B on one Expert Advisor: 297 trades with the
guard off, 87 of them after the trip level, 210 run, exits 142 stops and 68 time
closes. On the other: 1,480 trades, 173 blocked, 1,307 run, exits 783 time closes and
524 stops. Bar C: six charts, each with the trades of its reference report.

**Say what the Tester cannot show.** A backtest runs one chart, so "this chart was
refused because other charts lost" is never exercised. That part rests on reading the
code (the loop that filters neither symbol nor magic). The same goes for anything that
needs the broker, such as a deal booked just after the server's midnight.

The comparison is only as good as the runs. Each config lists every input of its
Expert Advisor, because the Tester keeps the last run's value of an input a config
leaves out; both sides use the same execution-delay setting; and each report's header
is checked against its config afterwards. The skill
`business-finance.investing-and-trading.metatrader-5.strategy-tester-batch-runs` covers
that ground.

## 4. The input-name trap

A chart keeps its inputs in its own file, and an input the file does not list runs at
the build's default. So when a new build goes onto a chart saved under the old one:

- **A new input is at its default until the chart lists it.** Add it to every chart
  that should carry the line, and read each chart back after the install.
- **Never let one input name mean two kinds of guard.** If one build's
  `MaxDailyLossPct` closes positions and another's only blocks, then a chart moved
  between them, or a chart that leaves the input out, takes on the other behaviour at
  whatever the default is. Where an Expert Advisor still needs the closing kind on
  another account (a funded account with a firm's daily limit, for one), give the
  blocking kind its own name. A chart that lacks the new input can then only ever have
  no line, never the closing one.
- **Read back, per chart:** every input the chart lists is one its build declares (a
  name the build does not declare does nothing), and which declared inputs the chart
  leaves at their defaults. Both lists should be ones you expected.

## 5. Install

1. The account is flat and the market is shut for those symbols. Back up the chart
   files and the builds.
2. **Stop the terminal before editing.** It saves its charts when it closes, so an edit
   made while it runs is overwritten.
3. **If a watchdog or scheduled task restarts the terminal, stop clear of its
   schedule.** Otherwise it starts the old files between your stop and your edit. Have
   the install script check after the stop that no terminal is running, and give up
   with nothing changed if one is. Seen: a five-minute watchdog restarted the terminal
   four seconds after the stop; the script's check caught it and left everything as it
   was.
4. Copy the builds and edit the chart files. A chart file (`.chr`) is UTF-16
   little-endian with a byte-order mark, and it must stay so: one saved big-endian was
   dropped without any error and its Expert Advisor never started. The inputs are
   `name=value` lines inside the expert's `<inputs>` block; a new input is a new line
   there.
5. Start the terminal. The Experts log has one "loaded successfully" line per chart and
   no guard line. The hash of each installed `.ex5` equals the build that was tested.
6. The direct sign that a hand-added input was read comes at the terminal's next clean
   exit: the chart file it writes still lists the input with your value.

## Self-check

- [ ] The loss function sums exits only, skips magic 0, and filters neither symbol nor
      this chart's magic.
- [ ] No close call was added, and every order-sending path passes the check.
- [ ] The bars were written before the runs. A: identical. B: equal to the expected
      list, more than zero blocked, no early exit. C: equal to the references.
- [ ] The write-up says what the Tester could not show.
- [ ] After the install: every chart loaded, hashes match, each chart's listed inputs
      are declared by its build.

## Not confirmed

- The sum across charts on a live account: no day has reached the line.
- That the terminal reads a hand-added input by its name was seen for an earlier input
  added the same way, whose effect was logged on its first trade. For the input of this
  proof the chart file written at a clean exit had not been read when this was written.
- Whether a balance operation (a deposit, a credit, a correction) can carry a magic
  number other than 0 was not tested, and the reference does not say. If the account
  gets such operations during the day, filter the loop on the deal's type (buys and
  sells only) as well.
- Accounts of one broker only.
