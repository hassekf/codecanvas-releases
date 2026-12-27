---
slug: os-canvabots
titulo: CanvaBots
resumo: Agents with a fixed name and job in the project, which you call from the room or which step in on their own.
area: agentes
nivel: basico
---

## What a CanvaBot is

A **CanvaBot** is an agent with a fixed name, look and job: the Reviewer, the QA, the Inbox. Each one
is a file in `.codecanvas/bots/` inside the repository, and whoever clones the project gets the bots
with it.

- **Calling the same bot brings back the same agent.** If it was dismissed, it comes back with its
  conversation and notes.
- **A bot speaks in one place: the room.** Its agent does not show up on the canvas.
- **Instructions are fixed when the agent is born.** An agent that is already up only gets a change
  when it is born again.

## Create a bot

Open the room (`⌘⇧S` or the bots icon in the bar) and use **New CanvaBot**, in the `…` menu.

1. Write what it should do, in one sentence. Or tap a suggestion: PR Reviewer, Email inbox, Build
   watcher, Translator, QA, Documenter.
2. An agent prepares the card: name, look, instructions, triggers and connectors.
3. **Create** saves the bot. **Change something? Just say so** asks for an adjustment and the card is
   redone.

If you already gave a name in the sentence, that name wins.

A project without a folder on the Mac has no bots.

## The bot card

Click a bot in the room. The card has an on/off switch and four blocks.

- **When it steps in**: the triggers (below).
- **What it can access**: connectors that are only its own. The Gmail bot sees Gmail, the rest of the
  canvas does not. The secret stays in the Keychain.
- **How it works**: the program and model, the **fallback CLI**, **Read only**, the hourly limit and
  the maximum time of a run.
- **Instructions**: the full text the bot receives, and the raw file under **Show the file**.
- **Memory**: the bot's notes and learnings.

**Talk one-on-one** brings the bot's panel onto the canvas. What it says stays between you two and
does not go to the room; **Back to the room** sends it away again. **Remove from the team** deletes
the file from the project, and the agent that was up stays on the canvas as a regular agent.

- **Read only**: the app blocks this bot's file edits, commits and pushes. It is not just a request in
  the prompt.
- **Fallback CLI**: who serves when the bot's program is not installed on this Mac. On the fallback,
  the bot's model does not apply, and the project's does.
- **A different CLI from the one that called it**: good for reviewers, because another program does
  not repeat the same bias.
- **New session every time**: the bot does not carry yesterday's opinion; only the notes stay.
- **External output as a draft**: what would go to another person, like a comment or an email, waits
  for your yes.

## When a bot steps in

Being called by name, with `@Name`, always works. Under **When it steps in** you add the rest:

- **At a time**: "at 9am, weekdays". With a check command, it only wakes up if the command brings
  something new.
- **When an agent does something**: opens a PR, pushes, ends its turn, edits a path (like
  `migrations/**`), asks for help or runs a command. You can limit it to certain agents. A bot never
  wakes another bot this way.
- **When something arrives from outside**: the bot gets a local address, for a git hook, a cron job
  or a macOS Shortcut.
- **A rule for everyone**: a sentence that goes to every agent in the project ("when you think the
  feature is done, call @QA").

The app cannot see "a command failed", so that option does not exist.

A bot woken on its own has a cap per hour (12 by default). Calling by name does not count.

## Holding a command

On the **open PR**, **push** and **command** triggers, turn on **hold**: the agent's command stays
blocked until the bot gives a verdict.

- **Cleared**: the agent goes ahead.
- **Sent back**: the agent receives what to fix and tries again.
- **Called you**: the command stays blocked until you decide.

The verdict shows up in the room as a card. **Release** overrides the bot, always. If the bot cannot
wake up (turned off, no program, over the limit), the command is not left stuck. The pass is valid
once, for that agent and that command.

## Memory

- **Notes**: what the bot rewrites at the end of each run and receives on the next. You can read and
  edit them on the card.
- **Learnings**: rules you approved. When you correct the bot, it proposes one, and **Learn this?**
  appears. It only applies after your yes.

## The room

- **General** has every bot, and only whoever you call answers.
- **A group room** has a few bots, and all of them hear what you write, without `@`. Between bots,
  only the one mentioned answers. Create one with **New group room**, in the `…` menu; **Edit this
  room** changes the members.
- **The top** shows each bot with its state: free, working, asleep, off or waiting for your approval.
- **The receipt** under your message says who received it and who answered.
- **Handoffs**: when an agent talks to another, the message also appears in the General room.
- **Closed**, the room counts new messages over the icon and shows the latest in a bubble, with
  **Reply**.
- **Detach as panel** puts the conversation on the canvas, next to the agents. With the panel open,
  `⌘⇧S` and the bar icon take you to it. **Back to the drawer** closes it. **Clear the conversation**
  deletes the room's messages.
- **The brake**: above 12 bot-to-bot mentions in 5 minutes, the room holds the next ones until you
  write. Your own mentions are never held.

## The team map

A panel showing who talks to whom in the rooms. Open it with the **Team map** icon at the top of the
room or from `⌘K`. There is one map per canvas.

- **The columns**: you in the first, whoever you called in the second, whoever they called in the
  third. An arrow gets thicker with the number of messages and fades over time. A held command shows
  as a dashed arrow.
- **Last hour** and **Everything**: the stretch of conversation the map draws.
- **The number on an arrow** shows those messages. **Open in the room** takes you to the conversation.
- **A bot** shows its state and how many requests are waiting in its queue. Clicking it shows what it
  is doing right now and its actions.
- **The strip at the top** gathers what is waiting for you: an open question (**Reply**), a quiet bot
  (**View**) and the room's brake (**Release**).

### Each bot's queue

- **One request at a time**: whatever arrives while the bot is busy waits in its queue and is
  delivered when it finishes the previous one. Triggers join the same queue.
- **The receipt** of each request says whether it is queued or already answered.
- **Remove from queue** (the `x` next to the request) cancels it before it starts.
- Quitting the app empties the queues.

## A bot that arrived through the repository

A bot that came in a `git pull`, or that changed outside the app, waits for your yes **on this Mac**
before it runs. On and off also apply only here. A bot created by another bot waits for the yes the
same way.

## By voice

- *"Create a bot that reviews my PRs before I open them."*
- *"Call the Reviewer to look at the login."*
- *"Tell the QA in the room to test the checkout."*

Without the word **room**, *"send Apollo to review the login"* talks straight to the agent.

## What agents do

An agent lists, creates, turns on, turns off and calls bots, and writes and reads the room. A bot
answers in the room, keeps its own notes and proposes learnings. See [the agent calls
colleagues](o-agente-chama-colegas).
