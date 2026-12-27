---
slug: painel-simulador
titulo: The iPhone simulator
resumo: An iPhone running inside the canvas, with touch and keyboard, next to the agent writing the app.
area: paineis
nivel: basico
---

Opens with `⌘K` (type "simulator" or "iphone"). It needs **Xcode** installed: the simulator ships
with it.

The panel opens showing this Mac's devices, with a green dot next to the ones already running.
Picking a device that is off takes a few seconds (it boots completely, as it would from Xcode); one
that is already running shows up immediately.

## Using the device

- **Tap**: click the screen.
- **Drag and swipe**: click and drag. System gestures work: swiping up from the bottom goes back to
  the Home Screen, down from the top opens Notification Center, in from the side edge goes back one
  screen.
- **Type**: click the screen once and type. What you type goes to the device, not to the canvas.
  Shortcuts with `⌘` still belong to the app.
- **Move the panel**: drag it by the **black bezel** around the screen. The screen belongs to the
  device; the bezel is the handle.

The right-click menu has the hardware buttons (**Home**, **Lock screen**), the device picker, **Open
in Xcode Simulator** and **Shut down device**.

## The device stays on afterwards

Closing the panel shuts nothing down — the device keeps running, exactly as it would if you had
opened it from Xcode. You shut it down yourself, from the panel menu.

The same goes the other way: a device you had already booted from Xcode shows up here with the green
dot and opens instantly.

## Inside or outside

**Open in Xcode Simulator** hands that device to the usual window. Both show the same device, so it
is not a copy: it is the same phone, seen from somewhere else.

### Where an agent opens an iOS app

Ask an agent to run an iOS app and it uses the **Xcode Simulator**, outside the canvas. This panel
comes in when you ask for the simulator **in here**.

To flip it: **Settings › Simulator › The device opens**, with the options *In the Xcode Simulator*
(the default) and *In a canvas panel*. The choice only decides what the agent does when you did not
say — asking for the other one always works, in both modes.

## Off the grid, only the phone is left

With the canvas in automatic layout, the header has a **Detach from grid** button. Off the grid and
unselected, the panel drops its header and border, leaving just the device sitting on the canvas
with the background showing around it.

## Who is touching it

Next to the device name, at the top of the panel, is the name of whoever touched it last. The agents
in this canvas can see the screen and tap it on their own — this is how you know whose hand is moving
the device while you watch. See [the agent works the canvas](o-agente-mexe-no-canvas).

## When nothing shows up

- **Xcode isn't installed**: the command line tools alone are not enough; the simulator comes with
  full Xcode.
- **No simulators found**: create a device in Xcode, under Window › Devices and Simulators.
- **Couldn't reach the simulator engine**: happens when a new Xcode version moves something
  internally. The **Open in Xcode Simulator** button keeps working.
