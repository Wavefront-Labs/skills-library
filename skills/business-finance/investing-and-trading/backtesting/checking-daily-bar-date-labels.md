---
id: business-finance.investing-and-trading.backtesting.checking-daily-bar-date-labels
name: checking-daily-bar-date-labels
category: business-finance
field: investing-and-trading
product: backtesting
tags: [backtesting, market-data, daily-bars, ohlc, data-quality, date-labels, timezone, utc, daylight-saving, look-ahead-bias, yahoo-finance, yahoo-chart-api, pandas, asx, australian-shares, forex, currency-pairs, event-study, ex-dividend, cross-market, data-migration, data-audit]
level: practitioner
status: draft
description: "Check which date a vendor stamps on a daily bar (UTC date of the open or the exchange's own) and what its close holds, before joining markets by date."
sources:
  - "Observed on Yahoo's public chart endpoint (v8/finance/chart, interval=1d), responses read 2026-12-20 for BHP.AX, ^AXJO, EURUSD=X and AAPL"
  - "pandas: Timestamp.tz_convert and tz_localize, https://pandas.pydata.org/docs/user_guide/timeseries.html#time-zone-handling"
licence: Apache-2.0
version: 1
updated: 2026-12-20
aliases: []
---

# Checking a vendor's daily-bar date labels

**Goal:** know, before a test joins two daily series by date, that a row's date is the
exchange's own trading date and that its `close` is the price at the end of that day.
Both can be wrong in a file that looks clean, and both produce results that look like
an edge.

**Use it when** a test joins daily series by date (one market as a signal for another,
an event calendar against prices, ex-dividend dates against another feed's bars, a
currency conversion), or reads the weekday, the month or the turn of the month off a
row's date. Work inside one file (returns, indicators) is not affected by a label that
is a day early, only its calendar features are.

## 1. The fault: the UTC date of the open

A chart API returns each daily bar's time as an instant, usually Unix seconds at the
session's open. The obvious conversion keeps the UTC date of that instant:

```python
date = pd.to_datetime(ts, unit='s').normalize()        # the UTC date of the open: WRONG for some exchanges
```

That is the exchange's own date only if the open falls on the same date in UTC.

| Series | Open in local time | In UTC | Label |
|---|---|---|---|
| New York shares | 09:30 | 14:30 or 13:30, same date | right all year |
| Sydney shares, standard time (UTC+10) | 10:00 | 00:00, same date | right |
| Sydney shares, daylight time (UTC+11) | 10:00 | 23:00 the day BEFORE | a day early, October to April |
| Yahoo currency pairs (`EURUSD=X`), GMT | 00:00 London | 00:00, same date | right |
| Yahoo currency pairs, British summer time | 00:00 London | 23:00 the day BEFORE | a day early, late March to late October |

The fault is seasonal. A check on a few rows from the wrong season finds nothing.

## 2. Finding it without a second source

Run these on every file of every exchange, not on a sample.

1. **Weekday count of the labels.** A daily file of an exchange that trades Monday to
   Friday has no Saturday or Sunday. A file with Sunday labels and no Saturday is the
   signature: Monday's session stamped on Sunday. Observed: all 174 Australian share
   files of one store, 765 Sunday labels in the index file, 697 in `EURUSD=X`. Crypto trades seven days: leave it out of this test.
2. **Fixed holidays.** Count real sessions (a range, a new close, volume) labelled
   1 January. A file a day early holds 2 January's session under 1 January. Observed:
   1,842 such rows across the Australian files, none after the correction. Flat,
   zero-volume rows on a holiday are the vendor's placeholders and are not evidence.
3. **By season.** Tabulate weekdays separately for the exchange's summer and winter.
   In the faulty season a fifth of the labels are Sundays and none is a Friday.

Then confirm against a fact from outside the file, because a rule you wrote can be
wrong in the same way as the data:

- known ex-dividend dates of a few large names (8 of 8 landed on the right date only
  after the correction);
- the cash index against a futures or CFD price at the local close: 5 basis points
  apart on the right date, 52 on the label, in the faulty season;
- for an Asia-Pacific market, which US session each row moves with: the one dated the day before, not the same date.

## 3. The fix at the writer

Use the exchange's own zone, which the response carries
(`meta.exchangeTimezoneName`: `Australia/Sydney`, `Europe/London`,
`America/New_York` were read from live responses):

```python
tz = j['meta']['exchangeTimezoneName']
day = lambda ts: pd.to_datetime(ts, unit='s', utc=True).tz_convert(tz).tz_localize(None).normalize()
d = pd.DataFrame({'date': day(j['timestamp']), ...})
events = {day(int(k)): v for k, v in j['events']['dividends'].items()}   # event keys are instants too
```

Dividend and split keys need the same conversion or they land on the wrong row.
Keep one function that turns a response into the stored frame and call it from every
writer; two copies of the date line is how one store gets fixed and the other does not.
Give it a self-test on made-up instants: a summer and a winter open in Sydney, London
and New York.

## 4. The second trap: what `close` holds

In Yahoo's currency files the `close` of a row dated 4 August 2010 or later (labelled
3 August as downloaded) is the row's first quote, not the last. Measured on three pairs:
the close sits a median 0.55 to 1.00 basis points from the row's own open after that date
and 35 to 46 before it,
while the next row's open sits 29 to 38 basis points from that close after and 1.4 to
2.5 before. The price at the end of a currency day is the next row's open.

Check any vendor the same way: the median distance of `close` from the row's own `open`
against the day's range, by era. A close that hugs the open is not a close. A one-day
fade tested on such a file buys and sells at the same print.

## 5. Correcting files already on disk

- Rule: the local date is the label plus one day when the open of (label + 1 day) in
  the exchange's zone falls on the label's UTC date, otherwise the label.
- The rule is not idempotent. Guard it: skip a file that no longer shows the fault (no
  weekend label), so a second run changes nothing.
- The last row of a file can be stamped at the moment of the download, not at an open.
  Treat it apart or drop it.
- Back up each file first, write through a temporary file and a rename, then read back:
  same rows, every other column identical, dates strictly rising, no weekend date, and
  the fault re-applied to the new dates gives back the old labels.
- Correct the writer first, or the next download writes the fault back.

## 6. What it does to results, and the order of the clean-up

A label a day early turns a one-day lag between two markets into none or into two,
moves an event to the wrong night, and drops sessions that fall on a "Sunday" from any
join with a five-day calendar. One study's ex-dividend edge on share CFDs (+36 basis
points a trade after costs, t 4.0, 449 events) was this fault: on the right nights the
events lost 41 (574 events, t -7.1).

1. Map every script that reads an affected file and what it joins the dates to.
2. Rerun each exposed study twice: on the files as they were, which must reproduce the
   published output exactly, then on corrected copies. Only then is a difference the
   fault's and not a changed input.
3. Put a dated correction note under the title of each published result that moves.
4. Rebuild the derived files that store the old labels: event tables, pooled panels,
   cached model predictions.
5. A script that already re-dated the labels inside itself must not add a second day
   once the files are right. If it also restates the fault from the old labels, pin
   it to a frozen copy of the files as they stood instead of switching its correction off.

## Self-check

- [ ] Weekday counts by season on every file: no Sunday-without-Saturday file.
- [ ] No real session on 1 January.
- [ ] One outside fact per exchange agrees with the dates.
- [ ] `close` is far from the row's own open by about a day's move, in every era.
- [ ] One writer function, with a self-test, used by every store.
- [ ] A second run of the migration changes nothing, and a backup exists.

## Not confirmed

Other vendors and other Yahoo endpoints were not examined. The date of the currency
close change (4 August 2010) was read from fourteen pair files of one download.
Exchanges other than Sydney whose open can fall on the previous UTC date (Wellington,
for one) were not in the data and are expected to behave the same way.
