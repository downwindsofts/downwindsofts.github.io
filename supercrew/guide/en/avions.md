---
layout: supercrew
lang: en
title: SuperCrew — Aircraft
---

# Aircraft

SuperCrew works with every Microsoft Flight Simulator 2024 aircraft. It recognizes the loaded aircraft by itself.

## Dedicated profiles

For the **Full copilot** mode: the copilot prepares the cockpit, does his flows on the aircraft's real switches and
reads its own checklists.

- **Fenix A320**
- **FlyByWire A32NX**
- **Airbus A320neo V2** (iniBuilds)
- **Airbus A330** (iniBuilds)
- **Boeing 737 MAX 8** (MSFS 2024)
- **ATR 42-600** (MSFS 2024): the copilot asks you for the condition levers at the right moment of the engine start.

What you keep, control by control (your physical throttles, for example), is chosen in **Settings › Crew › Who does
what?**, aircraft by aircraft: the copilot asks you, then confirms when it is in position.

## All other aircraft

Generic profile: ATC, the ground crew and the callouts work the same way. The checklists are those of the aircraft's
EFB (see [Checklists](check-lists.md)), and the copilot only acts on the standard controls the aircraft accepts. You
work the rest.

**Learning the controls**: at the gate, engines off, the copilot names each control of the aircraft's checklist; you
move it through all its positions. He can then check it during the checklists.

## Exception

**PMDG 737**: **Radio copilot** mode only (ATC and the radio, no flows or checklists). Your choice of mode comes back
with the next aircraft.

## WinCtrl (ex-WinWing) MCDU screen

With the iniBuilds **A320neo V2** and **A330**, SuperCrew shows the captain's MCDU on your WinCtrl (ex-WinWing) MCDU.
You need **MobiFlight**; the keys go through your MobiFlight profile, SuperCrew only handles the screen.

1. Plug in the MCDU and start MobiFlight.
2. Tick **Settings › General › WinCtrl (ex-WinWing) MCDU screen**.
3. In MSFS, pop out the captain's MCDU screen: **right Alt + click** on it. Do it again if you close its window.

The popped-out window may be covered by another one, but not minimized: the screen would stop updating. Under the
option, SuperCrew tells you what is missing: MobiFlight, the MCDU or the window.

For other aircraft, leave it to MobiFlight: the option has no effect.

## Check your controls

**Settings › Crew › Check my controls**: on the ground, engines off, the copilot calls each position (thrust levers,
flaps, spoilers, parking brake) and watches whether the aircraft takes it. At the end, he says what didn't respond.

<nav class="guide-nav"><a href="./">← Guide contents</a></nav>
