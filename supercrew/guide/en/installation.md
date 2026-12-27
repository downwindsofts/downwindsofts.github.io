---
layout: supercrew
lang: en
title: SuperCrew — Installation
---

# Installation

You need **Microsoft Flight Simulator 2024** (Microsoft Store or Steam edition) on a 64-bit Windows 10 or 11 PC.

## 1. The app

Install SuperCrew from the **Microsoft Store**, then start it. It opens in a small window, to place next to the
simulator or on a second screen (the pin in the title bar keeps it on top).

When a new version is out, the *Your next flight* screen offers it: **Install**, then start SuperCrew again.

## 2. The SuperCrew package in MSFS

SuperCrew needs its own package in the simulator. It contains:

- the **bridge**, which lets the copilot work the cockpit controls and read your route from the EFB;
- the **SuperCrew EFB app**, on the cockpit tablet (handy in VR);
- the green **taxi chevrons**, which show on the ground the route given by the controller.

On first launch, SuperCrew installs it by itself in the MSFS **Community** folder.
**Do it with the simulator closed**: MSFS only sees a new package when it starts. If it was running, SuperCrew asks you to
restart it.

SuperCrew shows **"MSFS 2024 not found"**? MSFS has never been started on this Windows account yet: start it once,
close it, then restart SuperCrew.

To check: **Settings › General › SuperCrew package in MSFS**. It should say "SuperCrew package installed".

> **You keep your add-ons elsewhere (Addons Linker, another drive)?** Choose that folder as the *Install folder*,
> click **Install**, then **Create the link in Community** (or link it with your usual tool).

## 3. The voice

The copilot and the controllers speak with synthetic voices that run on your PC (no online service).
On first launch, SuperCrew downloads its **natural voice** (334 MB, once; about 370 MB on disk) from github.com,
without asking: the status bar shows the progress. The file is checked before it is installed. While it downloads,
the copilot already speaks with a Windows voice; the natural voice takes over as soon as it is ready. No connection that day?
SuperCrew tries again on the next launch.

Sentences already spoken are kept on disk to be replayed at once (500 MB at most; the oldest are deleted by
themselves).

You choose the voices in **Settings › Voices** and **Settings › ATC, GND**, with a button to listen to them.

## 4. The respond button (recommended)

The copilot asks you questions ("Before start checklist?"): you answer with **the respond button**.
**Ctrl+Shift+Space** works right away, even when the SuperCrew window is not in front. Handier in flight: a joystick
button, with **Assign to my joystick** on the *Your next flight* screen.

## 5. Your hardware: who does what

Throttle quadrant, flap lever, light panel… Set up your hardware in MSFS or in its own software, as usual: SuperCrew
changes nothing there. Then tell it what you keep.

> **The rule: what you have for real at your fingertips is yours. The rest is the copilot's.**

| Controls | Who takes care of them? |
|---|---|
| Thrust, parking brake, FCU or MCP, EFIS (QNH, STD), MCDU, transponder code, engine shutdown | **Always you.** Nothing to set. |
| Gear, flaps in flight, engine start | **You** from the start. Choose **Copilot** if you don't have these levers: he moves them **on your order**. |
| Flaps on the ground, spoilers, lights, panels, COM radio… | **The copilot** from the start. Choose **Captain** for those you have for real. |

A flap lever on your desk, but left to the copilot? On the ground, the aircraft's lever will move, and yours will no
longer match. Set to **Captain**, the copilot asks you at the right moment, then confirms when it is in position.

To choose, once per aircraft:

1. Load your aircraft and wait until SuperCrew shows it: each aircraft has its own choices.
2. In **Settings › Crew › Who does what?**, set to **Captain** what you have for real: a whole group (the lights, the
   panels…), or one control at a time with **One by one**.
3. At the gate, engines off, click **Check my controls**, just above. The copilot calls each position of the thrust, the
   flaps, the spoilers and the parking brake, then tells you what did not answer.

No hardware, everything with the mouse? Skip this step. On an aircraft without a dedicated profile, the copilot touches
little: see [Aircraft](avions.md).

### Giving the copilot an order

Gear, flaps in flight or engines given to the copilot: he moves nothing without your order. When the time comes, the
respond button shows the order ("Gear up", "Flaps 2", "Start the engines"): one press is enough. At any other time in
flight, the **Crew** menu offers the gear and the flaps. Too fast for the flaps or the gear? He won't do it.

A physical knob imposes its position on the aircraft: if you have **ENG MODE** for real, leave it on **Captain**. You
turn it, and the copilot sets the **ENG MASTER** switches. The same goes for the gear and the flaps: if the lever doesn't
follow, the copilot asks you for it.

## Ready

On to the [first flight](premier-vol.md).

<nav class="guide-nav"><a href="./">← Guide contents</a></nav>
