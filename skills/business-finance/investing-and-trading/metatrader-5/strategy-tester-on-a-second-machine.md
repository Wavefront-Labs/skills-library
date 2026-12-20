---
id: business-finance.investing-and-trading.metatrader-5.strategy-tester-on-a-second-machine
name: strategy-tester-on-a-second-machine
category: business-finance
field: investing-and-trading
product: metatrader-5
tags: [metatrader-5, mt5, metatrader, strategy-tester, backtest, backtesting, second-machine, second-pc, another-computer, two-machines, spare-pc, trading-box, vps, portable-mode, portable-terminal, backtest-only-terminal, copy-terminal, headless, unattended, remote, ssh, scheduled-task, task-scheduler, interactive-session, desktop-session, no-report, report-not-saved, missing-report, tester-not-started, account-not-specified, unconnected, offline, not-logged-in, slow-start, waiting-for-symbol, history-files, hcc, tkc, tick-data, bar-history, copy-history, sha256, trading-conditions, spread-markup, commission, raw-spread, account-type, results-differ, different-results, cross-machine, comparable-results, backtest-queue, memory-guard, low-memory, weekend, windows, powershell, robocopy, expert-advisor, ea, mql5]
level: practitioner
status: draft
description: "Stand up a backtest-only MetaTrader 5 on a second Windows machine, run Strategy Tester configs on it unattended, and know which of its results can be compared with the first machine's."
sources:
  - "MetaTrader 5 Help, Platform Start: the /portable and /config keys and the [Common], [Experts] and [Tester] sections of the configuration file, https://www.metatrader5.com/en/terminal/help/start_advanced/start"
  - "Own measurements, December 2026: a backtest-only copy of a terminal on a second Windows machine (8 GB of memory, three trading terminals running beside it), single tests on real ticks from 2017 to 2026, the same configs run on both machines"
licence: Apache-2.0
version: 1
updated: 2026-12-20
---

# Strategy Tester on a second machine

**Goal:** add a second Windows machine to your MetaTrader 5 backtesting without putting anything on
that machine at risk and without mixing results that do not mean the same thing. Use it when the
first machine's Tester queue is the bottleneck and another machine sits idle for part of the week: a
spare PC, or a trading box while its markets are shut.

Running the queue itself, the config file and the check that each run used the inputs you meant are
in `business-finance.investing-and-trading.metatrader-5.strategy-tester-batch-runs`. This skill is
what changes when the terminal is a copy on another machine.

Three things go wrong there without an error message:

1. **A test started from an SSH session runs to the end and saves no report.**
2. **A terminal that is not signed in waits minutes for every symbol before it tests.** It looks hung.
3. **The same config gives different money on two machines.** The Tester takes its costs from the
   account whose settings the terminal holds, not from the price files.

## 1. Build a terminal that can only backtest

Copy an existing terminal on that machine into a new folder, without its charts. No chart means no
Expert Advisor is attached to anything, so the copy cannot trade whatever else goes wrong.

```powershell
$src = '<MAIN_TERMINAL_DIR>'      # a portable terminal already on this machine: program files and data in one folder
$dst = '<TEST_TERMINAL_DIR>'
New-Item -ItemType Directory -Force "$dst\MQL5\Experts", "$dst\run" | Out-Null
Copy-Item "$src\terminal64.exe", "$src\metatester64.exe" $dst
robocopy "$src\Config" "$dst\Config" /E
$b = 'bases\<server name>'
robocopy "$src\$b" "$dst\$b" /E /XD history ticks mail news
foreach ($s in 'SYMBOL1', 'SYMBOL2') {                       # only the symbols you will test
    foreach ($k in 'history', 'ticks') { robocopy "$src\$b\$k\$s" "$dst\$b\$k\$s" /E }
}
if (@(Get-ChildItem $dst -Recurse -Filter *.chr).Count) { throw 'chart files were copied: delete the copy and look' }
```

- Nothing under `MQL5\Profiles` is copied. The last line proves it: no `.chr` file anywhere in the
  copy.
- The symbol list is every symbol a test names **and the pair that turns its profit into the deposit
  currency** (a EUR-quoted index on an AUD account also needs EURAUD).
- `Config` holds the terminal's settings and its saved accounts. Copy it only between folders of the
  same machine, and never into a repository, a share or another machine.
- Start the copy only ever with `/portable`, so its data stays in its own folder.
- The source here was a portable terminal. Copying from an installed terminal, whose data folder
  lives under the user profile, was not exercised.
- The source terminal was left running during the copy and was not changed by it.

## 2. The run config

Put these lines in front of the usual `[Tester]` and `[TesterInputs]` sections:

```ini
[Common]
Login=<demo account number>
Server=<server name>
[Experts]
AllowLiveTrading=0
AllowDllImport=0
Enabled=0
```

- **The Tester does not start without an account.** With no `Login` the journal says "tester not
  started because the account is not specified" and nothing runs. Name the demo account whose settings
  the copy holds.
- **No `Password` line.** A config file is plain text that gets copied between machines. The terminal
  uses what it has saved, or runs unconnected (part 5), and both work.
- The three `[Experts]` lines switch automated trading off in the terminal itself. The Tester still
  runs the Expert Advisor: every test for this skill ran with them.
- `Report=<name>` with a bare name writes `<name>.htm` into the terminal's own folder under
  `/portable`. Keep `ReplaceReport=1` and `ShutdownTerminal=1`: the terminal then exits when the test
  ends, and the queue waits on the process.

## 3. Start it in the desktop session, not from SSH

`terminal64.exe /portable /config:...` started from an SSH session ran the whole test (trades and a
final balance in the agent's log) and left no report file. The same command run in the signed-in
desktop session saves it.

So SSH only hands the work over. Register a scheduled task with no trigger that runs in the desktop
session, and start it on demand:

```powershell
$p   = (Get-ScheduledTask -TaskName '<a task that already runs in the desktop session>').Principal
$act = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File <TEST_TERMINAL_DIR>\queue.ps1 -Names a,b,c'
$set = New-ScheduledTaskSettingsSet -ExecutionTimeLimit (New-TimeSpan -Hours 44) -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName 'MT5 tester' -Action $act -Principal $p -Settings $set -Force | Out-Null
Start-ScheduledTask -TaskName 'MT5 tester'
```

- The user must be signed in to a desktop on that machine (a trading box normally signs in by itself
  at start-up).
- The task has no trigger, so nothing ever starts a test by itself.
- The queue then goes on if the SSH session, or the machine that sent it, goes away. The sender reads
  the queue's log file and waits for its end marker.
- Refuse to register a new list while the task is running or a test terminal is still up.

## 4. The queue, and the guards a shared machine needs

```powershell
$t = '<TEST_TERMINAL_DIR>'
function Mine($name) { @(Get-Process $name -ErrorAction SilentlyContinue | Where-Object { $_.Path -like "$t\*" }) }
foreach ($n in $names) {
    for ($i = 0; $i -lt 30 -and (Mine metatester64).Count; $i++) { Start-Sleep 2 }
    if ((Mine terminal64).Count -or (Mine metatester64).Count) { Log "STOP before ${n}: still running"; break }
    Remove-Item "$t\$n.htm" -ErrorAction SilentlyContinue
    Start-Process "$t\terminal64.exe" -ArgumentList '/portable', "/config:`"$t\run\$n.ini`"" -WindowStyle Minimized
    Start-Sleep 20
    $end = (Get-Date).AddHours($MaxHours); $tight = 0
    while ((Mine terminal64).Count -and (Get-Date) -lt $end -and $tight -lt 6) {
        if ((FreeGB) -lt 0.3) { $tight++ } else { $tight = 0 }
        Start-Sleep 10
    }
    if ((Mine terminal64).Count) { Mine terminal64 | Stop-Process -Force; Mine metatester64 | Stop-Process -Force }
    if (Test-Path "$t\$n.htm") { Log "done $n" } else { Log "NO REPORT $n" }
    if ($tight -ge 6) { break }
}
Log 'RESULT: queue finished'
```

`Log` appends a time-stamped line to the queue's log file and `FreeGB` returns the physical memory still
free; both are a line or two of your own.

- **Match processes by their path, never by name.** Every terminal on the machine is
  `terminal64.exe`. `Mine` only ever sees the copy, so the queue cannot wait on, or stop, a terminal
  that trades.
- **One test at a time, and wait for the last run's agent.** `metatester64.exe` exits a little after
  its terminal.
- **A time limit for each test**, logged as a timeout when it is hit.
- **A memory guard.** Under 0.3 GB free for a minute stops the test and ends the queue: whatever else
  the machine runs comes first. Measured: one multi-year test of one symbol on real ticks held about
  2 GB in the agent, and on an 8 GB machine with three other terminals running free memory fell to
  0.5 GB. That is room for one test and no more.
- **A window**, if the machine trades: check the clock before each test and stop the queue outside
  the hours the markets are shut. Also check free disk space before each test.
- Delete the old report before the run, so "report exists" means this run wrote it.

## 5. Expect the unconnected wait

A terminal that is not signed in waits before it tests: 9 minutes for each symbol the test needs,
which is the tested symbol and the pair that converts its profit. Measured on tests from 2017 to 2026:
a run whose test took 2 to 3 minutes took 22 to 26 minutes in all. The first machine's Tester waited
the same way while its own demo login was invalid, and stopped waiting when it had a valid login
again.

So an unconnected copy is slow, not broken. Do not stop a run in its first twenty minutes because
nothing seems to happen, and set the time limit of part 4 with the wait in it. Judge a run by the
agent's log (`Tester\Agent-*\logs`), not by file times: the terminal writes its journals late, so a
log file's modified time does not show progress.

## 6. Give it the first machine's prices

The copy tests on whatever price history it holds. To make it test on the first machine's, copy these
for every symbol of part 1, with the copy's terminal closed:

```
bases\<server name>\history\<symbol>\<year>.hcc      one file a year of minute bars
bases\<server name>\ticks\<symbol>\*.tkc             one file a month of real ticks
```

Then empty `bases\<server name>\history\<symbol>\cache`, and hash the files on both machines:

```powershell
Get-ChildItem "$dst\bases\<server name>\history\SYMBOL1\*.hcc" | Get-FileHash -Algorithm SHA256
```

- Compare hashes only after the copy. Two machines' own downloads of the same year were the same size
  and differed in four header bytes, so their hashes never match even when the bars do.
- A symbol whose files were not copied tests on what that terminal had stored, which may start later
  or have holes. Copy first, then test.

## 7. What can be compared across the two machines

**The Tester adds the costs of the account whose settings the terminal holds.** Two terminals with
identical price files still differ if one holds a standard account's settings and the other a
raw-spread account's with commission, or two demo accounts opened at different times.

Measured, the same config on both machines after part 6:

- Two index symbols: the same trades at the same prices on both machines (1,192 and 938 trades). On
  the one quoted in another currency every profit was converted to the deposit currency at a rate 5
  points apart, so the two balances differ slightly.
- Currency pairs and gold: the copy held a raw-spread account's settings (its quote equals the stored
  tick, and it pays a commission instead), so its Tester adds no spread markup where a standard
  account's adds one. Those tests were run on the first machine only.

So use the second machine for what does not depend on the account:

- the same config on two builds of an Expert Advisor (both runs on that machine);
- a count of trades, or which days traded;
- a check that a config runs at all before it takes a slot on the first machine.

And keep to two rules:

- **A run and the run it is compared with are made on the same machine.**
- **A balance, a drawdown, or any result on a currency pair or a metal is never compared across
  machines.** The reports you publish or judge against all come from one machine.

## 8. Moving files

- Send the config and **the exact compiled Expert Advisor it names** (`.ex5`) from the first machine,
  and log the file's hash: a test of the wrong build looks like a result.
- Reports are large. Compress each one on the second machine before copying it back.
- After a queue, read its log for one "done" line a config and no "NO REPORT", timeout or stop line.
  Then run the first machine's header check on the fetched reports (the batch-runs skill, part 4).

## Self-check

- No `.chr` file anywhere in the copy, and it is only ever started with `/portable`.
- Every process the queue waits for or stops is matched by its path under the copy's folder.
- Each config names an account, carries no password, and has the three `[Experts]` lines.
- The queue log shows a report for every config, and the low-memory stop never fired.
- The price files of every symbol tested, the conversion pair included, hash the same on both
  machines.
- No table sets a balance or a drawdown from one machine beside one from the other.

## Not confirmed

- **Why an SSH-started test saves no report.** Seen once and not investigated; the desktop-session
  task was the fix, not an explanation.
- **Other ways to reach the desktop session.** Only a task that reuses the principal of an existing
  desktop-session task was exercised.
- **The length of the unconnected wait on other builds.** 9 minutes a symbol is what one build did in
  December 2026.
- **Copying from an installed (non-portable) terminal**, and more than one test at a time on a larger
  machine.
