---
slug: painel-telegram
titulo: Telegram on the canvas
resumo: Your Telegram chats in a panel, with your real account, and a chat pinned next to your work.
area: paineis
nivel: basico
---

Opens with `⌘K` (type "telegram"). It is your real account: the same chats, groups and channels as on
your phone.

## Signing in

The first time, the panel shows a QR code. On your phone, open Telegram, go to **Settings › Devices ›
Link Desktop Device**, and point the camera at the code. CanvasCode then shows up there as one more
device, and that is where you disconnect it from your phone.

- **Sign in with your phone number**: asks for the number with the country code, then the code
  Telegram sends and, if the account has one, the two-step password.
- **Secret chats** do not show up: they only exist on the device where they were created.

There is a single login in the app. Signing in from one panel signs in everywhere, in any project.

## As many panels as you want

Each Telegram panel keeps its own open chat, and you can have several, in any project and workspace.
Two windows on the same chat show the same history.

- **Detach a chat**: the button in the corner of the chat header, or right-click a chat in the list.
  It opens in a panel of its own, without the list, to sit next to what you are doing. Detaching the
  same chat again takes you to the panel that already exists.
- **Saved Messages**: the bookmark at the top of the list.
- **Groups with topics**: opening the group shows its topics (General and the others), each with its
  own history. The arrow in the topic header goes back to the list. Detaching a topic takes only that
  topic to the new panel.

## The drawer

The Telegram icon in the toolbar (with the unread count on it) and the **⌘⇧T** shortcut open the
drawer: the chat list docked on the left, over the canvas. Pick a chat and it opens next to the list.
There is a single drawer and it follows you from one project to another. It and the branches bar don't
open together: opening one closes the other. The shortcut can be changed in Settings › Shortcuts.

## Folders

Your Telegram folders show up as tabs at the top of the list, in the same order as on your phone, with
**All** and **Archived**. The number on a tab counts chats with unread messages. Each panel remembers
its tab.

## Media

- **Photos**: clicking opens the photo large in the viewer, a panel next to the chat.
- **Videos and GIFs**: play inside the message. GIFs play on their own, looping and muted. The expand
  button (with the mouse over the video) or a double-click takes the video to the viewer, from where it
  was playing.
- **The viewer**: nothing sits on top of the picture. Below it, a bar with the arrows (which go
  through the chat's other photos and videos), who sent it, when, the caption and the save button. For
  videos, the bar also has skip back and forward 15 seconds, play and pause, the time, sound and
  **picture-in-picture** (the video in a small window on top of everything). Clicking the video pauses
  and resumes. To see it bigger, maximize the panel. There's one viewer per chat: opening another
  media from the same chat changes what it shows. A viewer that comes back with the canvas when the
  app opens waits for play instead of starting on its own.
- **Voice messages**: the button plays and pauses, and dragging over the waveform seeks. While one
  plays, a bar at the top of the chat pauses or stops it, even after you scroll away. Only one plays
  at a time.
- **Files**: the button downloads; once downloaded, it opens. Images and text open in a canvas panel;
  the rest in the Mac's default app. Right-click has **Show in Finder** and **Save to Downloads**.
- **Albums**: photos and videos sent together show up in a grid.
- **Stickers**: static ones show in full; animated ones show their thumbnail.

## Reply, react, forward

Right-clicking a message offers:

- **Reply**: the message shows up above the text box, and the reply quotes it. Clicking the quote in a
  reply takes you to the original message.
- **React**: the usual Telegram reactions. Reactions show up below the message, and clicking one adds
  or removes yours.
- **Copy text**.
- **Forward**: pick the destination chat; the other side sees "forwarded from".
- **Edit**: only your text messages, within the first 48 hours. The text goes back into the box, and
  Enter changes the message instead of sending a new one.
- **Delete**: just for you, or for everyone (your messages and private chats).

## Search

With two letters or more, the list search asks Telegram: the **chats** with that name show up,
archived ones included, and the **messages** with the term across all chats. Clicking a message opens
its chat.

## Notifications

A new message shows a notice in the corner when the app is in front, and a macOS notification when
it is in the background. Clicking the notice opens the chat in the drawer. Chats muted in Telegram
don't notify, and neither does the chat already open on screen.

## Links

- **Websites** open in the canvas browser.
- **Telegram links** (`t.me/...`), **@mentions** and message links open the chat in the panel itself.
  In a detached chat, they open in a new panel.
- **Group invite**: the app asks before joining.
- Message text can't be selected with the mouse: **Copy text** is in the right-click menu.

## Writing

- **Enter** sends and **⇧Enter** adds a line break. You can swap this in Settings › Telegram; then
  **⌘Enter** sends.
- Messages you send show one tick when delivered and two when read.
- **Sending files**: the paperclip next to the text box, or drag files onto the chat. They wait above
  the box, and whatever is typed becomes the caption. Photos and videos are compressed by Telegram;
  **Send as a file, uncompressed** sends the original.
- **Voice messages**: with the box empty, the button next to it becomes a microphone. While
  recording, the trash discards and the plane sends. It goes out as a Telegram voice message, with
  the waveform.
- **Dictation**: with the panel selected, dictation (⌥D) writes into the chat's box, without
  sending. See [dictation](ditado).

## Agents and Nina

The canvas agents and Nina read your chats, listen to voice messages and reply for you, within what
each chat allows.

- **The button next to the chat's name** chooses what they can do in it: **Hands off** (the chat
  doesn't show up for them), **Read only**, **Propose the reply** (the reply sits in your message box
  and is only sent when you send it) or **Send directly** (they send in your name). **Follow the
  default from Settings** goes back to the default.
- **The default is Propose the reply**: nothing goes out in your name without your Enter. The
  official Telegram chat, which receives login codes, stays closed until you open it with that button.
- **An agent's draft**: a strip above the message box says who wrote it. Review, edit and send; the x
  discards it.
- **Who sent it**: under each message an agent wrote, you see **sent by** (the agent sent it) or
  **written by** (the agent wrote it and you sent it), with the agent's name. The record stays on this
  Mac only; on the other side, the message is yours.
- **Send to an agent** (right-click a message): sends the message as a task to an existing agent or a
  new one.
- By voice: "what came in on Telegram?", "read the Lumos group", "what did Wesley say in the voice
  message?", "reply to Wesley that I'm coming".

## From the canvas to Telegram

Right-clicking an open file, a gallery image or an item in the file drawer gives you **Send to
Telegram**: Saved Messages first (to send something from your Mac to your phone), then your recent
chats.

## Command your agents through Saved Messages

Away from your Mac, write in your Saved Messages, from any device: **@Apolo run the tests**. The
message reaches the agent with that name, in any open project, and a reply confirms delivery. When
the agent finishes, its answer comes back to Saved Messages as a reminder, so your phone notifies you.

It's off by default. Turn it on in Settings › Telegram › **Command your agents through Saved
Messages**: anyone with access to your Telegram account will be able to ask your agents for things.

## Settings › Telegram

- **Connect when the app opens**: with the account connected from launch, messages arrive with no
  panel open. When off, Telegram only connects when you open one of its panels.
- **Enter sends the message**: when off, Enter adds a line break and ⌘Enter sends.
- **Mark as read when opened**: when off, reading a chat does not tell the sender.
- **Show that I am typing**: when off, the other side does not see "typing…".
- **Notify me of new messages**, **Show the text in the notice** and **Sound in the macOS notification**.
- **Show folders**: when off, the list always shows every chat.
- **Download profile photos**: when off, chats show initials.
- **Download photos automatically**: when off, each photo waits for a click.
- **Videos download automatically up to**: larger videos wait for a click on play. The default is 15 MB.
- **Play GIFs automatically**: when off, GIFs wait for a click.
- **Agents and Nina use Telegram**: when off, they don't see Telegram at all.
- **In each chat, by default**: what they can do in chats without their own choice. Below, the chats
  with their own choice, with **Default** to send them back to the default.
- **Command your agents through Saved Messages**: see above. Off by default.
- **Sign out**: disconnects this Mac. Your chats stay on Telegram.
- **Advanced › The app's own credentials**: your own `api_id` and `api_hash`, created at
  my.telegram.org. They take effect on the next sign-in.
