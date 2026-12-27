---
slug: painel-rotinas
titulo: Routines and the inbox
resumo: Orders with a set time that the app hands to an agent, to a command or as a reminder, and the inbox of what they found.
area: paineis
nivel: basico
---

Open it from `⌘K` with `rotinas`. The panel shows the routines of every open project and the inbox
with what they found. A routine is an order of yours with a set time: when the time comes, CanvasCode
hands it to an agent, runs a command or shows a reminder.

The top has two tabs. **Inbox** shows how many things need you; **Routines** shows how many routines
are waiting for your approval.

## Creating a routine

Ask any agent ("create a routine that plans the day every weekday at 8:30am") or ask Nina.
**New routine** opens the agent picker; the agent asks what the routine does and when, and creates it.

Each routine's file lives in `.codecanvas/rotinas/` inside the project, and can go into git.

- **When**: in plain language, such as "weekdays at 8:30am", "every 15 minutes, weekdays from 9am to
  7pm", "every monday at 10am", "on the 5th of every month at 9am" or "tomorrow at 3pm". Portuguese and
  Spanish work too. Without a when, the routine only runs when someone asks.
- **Check**: a command that runs before the agent. The agent is only called when the check finds
  something new. If the command prints a JSON list, each item is handed to the agent only once.
- **Always the same agent**: the routine can use a new agent on every run or keep the same agent
  between runs.
- **Memory**: the agent keeps what the next run needs to know, and the next run receives it when it
  starts.

A routine with a fixed date ("tomorrow at 3pm") leaves the project after it runs.

## The inbox

Cards are grouped in three: **Needs you** (drafts, questions, new routines), **Unread** (summaries,
reminders and failures not yet read) and **Resolved**, collapsed at the end. A run with nothing to say
creates no card: it becomes a line in the routine's history.

- **The routine's name, on the card**: opens the routine.
- **Draft**: something that would go to another person (a message, a comment), with the recipient on
  top. **Approve and send** hands the text back to the routine's agent, which sends it; **Edit** lets
  you change the text first; **Discard** closes it without sending. Nothing goes to another person
  without your approval, except in a routine written to send directly.
- **Question**: the agent's options become buttons, and the field below accepts a written reply.
- **New routine**: a summary of what it does and when. See [Approval](#approval).
- **Failure**: the run went past its time limit, the agent stopped without finishing, or the check or
  the command failed. **Run again** repeats the run.
- **View agent**: brings that run's agent to the area you are in.
- **Mark as read** and **Mark all as read**: remove cards from the count.

## The routines

The list groups routines by project. Each line shows the when, the result of the last run and, on the
right, the next run or the status: running, queued, waiting for your yes, off, paused, already ran or
file has problems. Clicking the line opens the details. With a wide panel, the details open next to
the list.

In the details:

- **Run now**: runs outside the schedule, including the check. It is also the way to test. While the
  routine runs, the button becomes **Watch the agent working**.
- **Edit**: changes the name, the when and the instruction. The when is checked as you type.
- **The switch**: turns the routine on or off on this Mac. The file in the project does not change.
- **What it does**: the instruction and the agent, the mode, the time limit and the alerts.
- **Before running**: the check, when there is one.
- **What it remembers**: the routine's memory. **View all** opens it in a panel; **Forget** erases it,
  along with what the check had already seen.
- **History**: the runs, with the time, the result and the agent's summary.
- **The `⋯` menu**: **Edit…**, **Copy the command that triggers it from outside**, **Open the file**
  and **Delete…**. Deleting removes the file; the history and the memory stay on this Mac.

## Approval

A routine that reaches the project outside the app (a `git pull`, a hand-written file), or that
changes on disk, only runs after **Activate on this Mac**. Routines created by Nina, by the panel or by
one of your agents are active from the start. Those created by another routine's agent wait for
approval.

## With the app closed

Routines run in every open project, visible or not. With the app closed or the Mac asleep, that
time's run counts as missed. A routine set to run on opening runs a single time, for the most recent
time.

## The footer and the limits

The footer shows what is running now, or the next run.

- **Pause all**: no routine fires on its own. **Run now** keeps working. **Resume all** undoes the
  pause.
- **"2 at a time · 20 per hour"**: opens the two limits. **At the same time** is how many routines
  with an agent run together, across all projects (default 2); the one over the limit waits its turn.
  **Agents per hour** is how many agents routines call on their own in an hour (default 20); the one
  over the limit is skipped.

Each run has a time limit, 30 minutes by default. The same routine never runs twice at once: the
second one is recorded as skipped in the history.

## Alerts

When a card arrives, CanvasCode shows a notification. A routine can also alert through Telegram (in
your Saved Messages) or out loud. Nina's greeting mentions what the routines brought since the
previous evening.

## Triggering from outside

**Copy the command that triggers it from outside** copies a `curl` command that runs the routine from
a `cron`, a git hook or a macOS Shortcut. The text sent to the command reaches the agent as
information to handle, never as an order.
