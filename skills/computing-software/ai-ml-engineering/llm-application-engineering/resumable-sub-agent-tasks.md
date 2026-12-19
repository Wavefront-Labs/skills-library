---
id: computing-software.ai-ml-engineering.llm-application-engineering.resumable-sub-agent-tasks
name: resumable-sub-agent-tasks
category: computing-software
field: ai-ml-engineering
product: llm-application-engineering
tags: [agents, sub-agents, subagents, multi-agent, orchestrator, delegation, background-agents, long-running-agents, checkpoint, checkpointing, resume, restart, recover, usage-limit, rate-limit, session-limit, context-reset, compaction, crash-recovery, progress-file, state-file, handoff, brief, ledger, idempotent, restartable, claude-code, agent-sdk]
level: practitioner
status: draft
description: "Make delegated agent tasks survive a usage limit, crash or context reset: a brief and a progress file on disk, restartable runs, a gate between design and run, a ledger."
sources:
  - "Own practice, December 2026: an orchestrating Claude Code session running up to three background sub-agents at a time on multi-hour research tasks; all running agents stopped together by a usage limit twice in one evening"
  - "Anthropic, Effective context engineering for AI agents (structured note-taking, sub-agents), https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents"
licence: Apache-2.0
version: 1
updated: 2026-12-20
---

# Resumable sub-agent tasks

**Goal:** when an orchestrating agent hands multi-hour tasks to sub-agents, make every task
restartable from files, so that a usage limit, a crash, a reboot or a context reset costs the
minutes in flight and not the task.

Use it whenever a delegated task runs longer than a few minutes, and always when several agents run
at once: a limit stops all of them in the same second.

## What goes wrong without it

A sub-agent's understanding of its task lives in its own context. The orchestrator holds the launch
prompt and, at the end, the reply. Nothing in between is on disk unless you put it there.

Observed: three agents, each one to two hours into design work, were stopped together by a usage
limit, twice in one evening. The only record of each task outside the agents was a launch prompt
inside the orchestrator's transcript, and that transcript is itself summarised when it grows. All
three could be brought back by a message, because the harness had kept their transcripts. Had it
not, everything they had read, decided and half built was gone. The five pieces below were put in
place that night so that the next stop does not depend on that luck.

## The five pieces

**1. The brief is a file, written by the orchestrator before the agent starts.**
`<tasks>/<task>/BRIEF.md` holds the whole task: the question, what to read first, the data, the
exact cells or steps, the pass and fail bars, the outputs, what must not be touched. The launch
prompt is then three lines: where the brief is, the standing rules, which phase to do now. A task
that exists only in a prompt cannot be handed to a second agent.

**2. The agent keeps a progress file beside the brief.** `PROGRESS.md` is rewritten, not appended
to, before the first long step and after every step that produced something. It must be enough for
an agent that never saw the conversation. It holds:

- the task in two lines and the phase (designing, waiting for the go-ahead, running, done);
- a checklist of steps: done, in progress, not started;
- for each finished step, the file it wrote and the one result later steps depend on (a baseline
  that was confirmed, a file that was chosen and why, a deviation from the brief);
- for the step in progress, the exact command, where its output goes, and whether it is safe to run
  again;
- anything started that outlives the agent (a background process and its log), so that a resumed
  agent does not start a second copy;
- blocks and questions for the orchestrator.

Write it before the long step, not after. An agent stopped in the middle of a two-hour run has
otherwise recorded nothing about it.

**3. Long runs restart for free.** Each finished unit of work (a cell of a grid, a symbol, a file)
is appended to a results file with a key, and the script skips keys already there. "Resume" is then
the same command again. Output goes to a log file, not only to the agent's terminal. One long
process per agent at a time, so that the progress file can name it.

**4. A gate between design and run.** Phase 1: the agent writes its script with the criteria in it,
runs only a count mode and a baseline that reproduces a known number, replies and stops. The
orchestrator reviews, commits the design, and answers "go". Phase 2 is the run. The gate is a
natural checkpoint (everything up to it is in files and in version control), it keeps an agent from
spending two hours on a wrong design, and the baseline shows that a resumed agent has not quietly
changed method.

**5. The orchestrator keeps a ledger.** One file, rewritten after every change of state:

| Task | Agent handle | State | Files | Next |
|---|---|---|---|---|
| prices-by-hour | (id) | phase 2 running since 23:00, about 90 min | script, output folder | read its draft, write up |
| docs-audit | (id) | done, report written | report path | review the diff, commit |

Below the table: the tasks not started yet with their start prompt, the orchestrator's own
background jobs and how to restart each, and what is waiting on the human. The ledger is for the
orchestrator's own context loss: over a long programme its conversation is summarised several
times, and after each time the ledger says which agent is in which phase and what to do when it
replies. Agent handles belong in the ledger, not in messages to the user.

## Resuming a stopped task

1. Read the ledger, then the task's `PROGRESS.md`. Check that what it names as running is running
   (or is not), by process and by log, before anything is started.
2. If the harness keeps a stopped agent's transcript, message the same agent: "You were cut off.
   Read your PROGRESS.md and carry on from it; do not redo finished steps." In Claude Code a message
   to a finished or stopped sub-agent resumes it with its context intact. That is how all three
   agents above were brought back; each then wrote its progress file and carried on.
3. Otherwise start a fresh agent with the ordinary launch prompt: the brief, the progress file, the
   phase.
4. Update the ledger.

## Rules that make it hold

- Agents do not commit, push or touch shared machines. The orchestrator reviews each diff and
  commits, so a half-finished agent never leaves a half-finished commit.
- Cap the number of agents running at once (three here). A limit then costs three resumes, and the
  orchestrator can still review what comes back.
- Put the progress-file rule in the standing rule sheet every agent reads, not in each prompt.
- A brief names every output path. An agent that writes outside its own folder cannot be resumed
  or cleaned up safely.

## Self-check

- Stop one agent on purpose in the middle of a run and resume it. Its first action is reading
  `PROGRESS.md`; the count of finished keys in the results file does not go down and no key is
  computed twice.
- Give a second agent only the brief and the progress file of a half-done task and ask it what it
  would do next. If it asks a question the files should answer, the progress file is too thin.
- After the orchestrator's context is summarised, it can say from the ledger alone what each agent
  is doing and what is owed on each reply.

## What was confirmed, and what was not

Confirmed over the night that followed, on five tasks of one to three hours each: the agents kept
their progress files current when the rule sat in their rule sheet (files of up to about a hundred
lines, rewritten five to fifteen times a task, each naming the running command and its log); three
tasks went through the gate, each design reviewed and committed before its run; and the
orchestrator's own conversation was summarised several times and went on from the ledger each
time.

Not confirmed:

- A resume that has to rest on the files alone (the transcript lost, or a fresh agent as in step
  3) has not happened yet: every stopped agent could be resumed by message. Run the second
  self-check before relying on it.
- The token cost of the rewrites was not measured.
