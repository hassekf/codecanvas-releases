---
slug: worktrees-e-isolamento
titulo: Each agent in its own copy
resumo: Isolation by worktree, the text that instructs the agents, the workstreams sidebar and handing off a finished workstream.
area: agentes
nivel: avancado
---

## The isolation

In **Settings → Agents → Isolation by worktree**, on by default.

- **Isolation by worktree**: instructs each agent to create its own worktree of the repository and to
  commit on its own branch before writing any file. When off, every agent writes in the same
  directory.
- **The instruction applies to the next agents.** It goes into the system prompt when the process is
  born, and no agent already running changes behaviour when you save.
- **It is an instruction, not a lock in the app.** An agent chooses to follow it, and the protocol
  skips the worktree for read-only tasks and for projects with no Git repository.

## The text the agents read

- **Customize instructions…**: opens the protocol editor, right below the switch. Once edited, the
  button reads **Edit instructions…**.
- **{nome}**: the marker that becomes each agent's identifier, and therefore its branch and its
  folder. Without it the editor warns you and still allows saving, and the agents fight over the
  same branch.
- **Restore default**: puts the factory text back in the editor, and is unavailable when what is
  there is already the default.
- **Complete** with the text empty, or identical to the default, undoes the customization: the
  project goes back to following the default text instead of keeping a copy of it.

Each project can disagree with the app-wide setting, in **Edit the project → Agents → Isolation by
worktree**:

- **Follow the global setting**, **On in this project** or **Off in this project**.
- **This project's own instructions**: appears with the isolation on, and replaces the global text on
  this canvas only.

## The workstreams sidebar

`⌘⇧F` opens and closes the sidebar on the left. The key is changed in Settings → Shortcuts.

- **At the top of the list** is what needs you: a question from the agent, a permission, a PR that is
  ready, or a problem it could not solve. The button on each card is the next step.
- **Below the line** is what moves on its own, with a word on where it stands: *working*, *waiting on
  tests*, *checks 5 of 8*, *waiting on the team*.
- **Waiting on tests**, **waiting on the build** and the like: the agent ended its turn but left
  something running, and comes back when it finishes. Until then its work is not merged. Only Claude Code
  reports what was left running.
- **Clicking a workstream** opens its detail.
- **The button beside the three dots** switches between a single list and one block per work area.
- **The three-dot menu** docks the sidebar, re-reads the repository from scratch and cleans up the
  folders of delivered work.
- **A workstream's context menu** goes to its agent or calls one, copies the branch name and the worktree
  path, and opens the folder in Finder.

At the end of the list, collapsed: **Same file in two workstreams**, **Your PRs without an agent**,
**Idle** and **Delivered today**. In a large repository, branches with a worktree and the most recent ones
come in; the sidebar says how many were left out.

## What the detail shows

- **What was checked**, item by item: the agent, the checks, the review, the comments and the conflicts,
  with the time since GitHub was last asked.
- **Merge**: only appears when every item is right. An optional check that failed shows in the list and
  does not block. On click, the app asks GitHub again; if another commit came in, it does not merge and
  asks you to check.
- **See what changed** opens the file review, and **Open PR** opens its page on the canvas.

## PRs without an agent

**Your PRs without an agent** lists the PRs you opened in this project that nobody is working on, even
when the branch does not exist on this computer.

**Call an agent** opens an agent responsible for that PR. It reads where the PR stands, carries on with
what is missing and asks when the decision is yours. The arrow next to it hands
the PR to an agent that is already open.

When you open a PR in the sidebar, the start of its description appears below the title. **Read the
description** shows the full text.


## What the sidebar lists

In **Settings → Interface → Workstreams sidebar**.

- **Split by workspace area**: the same as the button at the top of the sidebar.
- **Show my PRs without an agent**, on.
- **Show branches without a worktree**, on: Idle also lists the branches whose folder has already been
  removed.
- **Show everything delivered**, off: only today's stay in the list.
- **Hide the area tabs while it's docked**, off: the tabs at the top disappear and the sidebar takes
  over switching areas, renaming and creating. It only applies with the sidebar docked and split by area.
- **Group the agents into tabs**: in an area with more than one agent, they share a panel with tabs
  at the top. Each area's context menu can decide on its own.

## Handing off work without a PR

When the agent has finished and there is no PR yet, the card says *Finished, needs delivering*.

- **The button merges nothing**: it sends a message to the agent inside that worktree.
- **The detail** names the destination and lets you change the mode: merge, pull request or just notify.
  The choice applies to that destination and is remembered.

In **Settings → Interface**:

- **How to hand off finished work**: the default mode for every destination of every project. Infer from
  each destination looks at how work entered that branch before and suggests the same.
- **Edit the message…**: rewrites the text the button sends. The three markers become the branch
  name, the destination and the verb of the chosen mode, and without the action marker the message
  does not say what to do.

## Cleaning up what is finished

The folder of delivered work stays on disk. **Clean up folder and branch…**, in the context menu, deletes
both and tells you first what would be lost. The three-dot menu cleans up at once the ones that lose
nothing.

The canvas never forces it: work with uncommitted files, or that never reached the base, is not deleted,
and the reason shows on screen.

## Cleaning up every so often

In **Settings → Agents → Clean up idle worktrees**, on by default, asking first. The app searches every
project for the worktrees the agents left behind, and only shows the list when there is something to
clean up.

- **Frequency**: every day, or every 3, 7, 14 or 30 days. It comes set to 7, and the first search
  happens right after you turn it on.
- **How to clean up**: **Ask first** shows the list and only cleans up what you confirm. **Without
  asking, safe ones only** cleans up the safe ones on its own and tells you how many went.
- **Manual check → Search now**: searches right away and shows the list, even with the cleanup off.

The list never includes the main worktree, locked ones, the ones you created by hand (only `agente/…`
branches count), the ones with an open agent panel in any project, and the ones someone touched in the
last 24 hours.

In the list:

- **Safe** ones come checked: there are no uncommitted files, and the commits are in another branch,
  on a remote or in a tag.
- **With unintegrated work** ones come unchecked, each saying what it holds: the commits that only
  exist there, the last of them, the uncommitted files and the agent's subject. Before deleting one of
  them, the app saves a copy of everything in the repository itself, under `refs/codecanvas/guardadas/`.
  To bring it back: `git branch recovered <copy>`.
- **The size** of each one shows on the right, including its Xcode build folder, and the foot of the
  list says how much the checked ones free.
- **Clean up** deletes the folder, the branch and that worktree's Xcode build folder, when there is
  one. Whatever git refuses stays as it is, and the reason shows at the end.
- **Configure the cleanup**, at the foot of the list, opens this setting.

## When several finish at the same time

An agent that has just merged can pass the turn to the next one in line, and the next one gets a
notice in its panel that its turn has come. This only reaches agents alive on this canvas: one that
was dismissed or is on another canvas is not woken.

## Configured elsewhere

- The work areas that become the sidebar's sections: [work areas](areas-de-trabalho).
- The state of each agent: [knowing what they're doing](saber-o-que-fazem).
- The repository on the canvas: [the agent and the repository](o-agente-e-o-git).
