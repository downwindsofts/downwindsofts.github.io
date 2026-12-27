---
layout: supercrew
lang: en
title: SuperCrew — First flight in 10 minutes
---

# First flight in 10 minutes

The easiest way to discover SuperCrew: a short flight, at the gate, aircraft cold and dark.

## Before you connect

1. **Prepare your flight in the MSFS 2024 EFB**: departure, arrival, runways, **cruise level** and flight rules
   (IFR or VFR, in Flight Details), then **send it** with **Send to ATC + Avionics**. SuperCrew works hand in hand
   with the built-in EFB: as in real life, where you file your flight plan, it only takes a plan that has been sent
   (the controller uses it for your clearance, your departure and your arrival). A plan changed afterwards only counts
   once sent again. With no plan sent at clearance time, you depart VFR, whatever the aircraft; an IFR clearance is
   still possible later in flight (**Request** menu).
2. **Load the flight** and wait until you are in the cockpit.

## Start the flight

The *Your next flight* screen tells you when everything is ready, and reminds you how to send the plan and answer the
copilot. SuperCrew connects by itself and shows the aircraft it recognized. Adjust your settings if you wish: the crew
waits, saying and touching nothing. Once green, click **Start the flight**: it starts at once. Depending on the aircraft:

- **Fenix A320, FlyByWire A32NX, iniBuilds A320neo V2 and A330, Boeing 737 MAX 8, ATR 42-600**: dedicated profiles, the
  copilot works their controls and reads their own checklists.
- **Other aircraft**: the copilot reads the aircraft's checklists (those of its EFB), makes the callouts and handles
  the radio, but only touches the standard controls. You work the rest.

See [Aircraft](avions.md).

> **You have hardware (flaps, lights, radios…)?** First tell the copilot what you keep:
> [Your hardware: who does what](installation.md#5-your-hardware-who-does-what).

Nothing starts without this button. If you start the engines without having pressed it, the copilot reminds you once.

The flight ends with its last checklist (securing the aircraft). The crew then waits for the next one, the same way:
**Start the flight**.

## The mode

**Full copilot** is chosen from the start: nothing to do if that is what you want. To change it: **Settings › Crew**. The
other settings follow: those your mode doesn't use are hidden.

| Mode | The copilot… |
|---|---|
| **Full copilot** | does his flows, reads the checklists, makes the callouts and talks to SuperCrew's ATC. |
| **Hands-off copilot** | touches nothing in the cockpit, but reads the checklists, makes the callouts and talks to ATC. |
| **Radio copilot** | only does the radio: calls, readbacks, frequencies, ATIS. |
| **Copilot, with another ATC** | does everything but the radio, left to your other ATC. |

In detail:

| | Full | Hands-off | Radio | With another ATC |
|---|:---:|:---:|:---:|:---:|
| Does his flows on the cockpit controls | ✓ | — | — | ✓ |
| Asks you for the controls you keep | ✓ | — | — | ✓ |
| Reads the checklists | ✓ | ✓ | — | ✓ |
| Makes the callouts (takeoff, speed, approach…) | ✓ | ✓ | — | ✓ |
| Talks to SuperCrew's ATC (calls, readbacks) | ✓ | ✓ | ✓ | — |
| Tunes the COM frequencies | ✓ ¹ | — | ✓ | — |
| Tunes the NAV frequencies and the course | ✓ ¹ | — | ✓ | ✓ ¹ |
| Sums up the ATIS | ✓ | ✓ | ✓ | — |
| SuperCrew's pushback and taxi chevrons | ✓ | ✓ | ✓ | — |
| The crew waits for you on board (**Start the flight**) | ✓ | ✓ | ✓ | ✓ |

¹ Unless you keep your radios (**Settings › Crew › Who does what?**).

In **Hands-off copilot**, the copilot touches nothing, radios included: you set the frequencies the controller
gives.

When not **Full copilot**, the mode is shown in the title bar: a click on it opens **Settings › Crew**.
On the ground with the engines off, a change of mode applies at once.

## From the gate to the runway

Let yourself be guided: the copilot announces each step and asks you for what he can't do himself.

1. **Power up and preparation** — the copilot prepares the cockpit (or reads the preparation checklist).
2. **ATIS and clearance** — he listens to the ATIS, then asks the controller for your clearance and reads it back.
   Check your transponder and your cleared altitude: he reminds you of them.
3. **Before start checklist** — "Before start checklist?": answer with your button.
4. **Push and start** — he asks ground for the push. The tug pushes you back; start the engines when he tells you.
5. **After start, taxi** — he asks for taxi. The route shows as **green chevrons** on the ground and on the map of
   the *Taxi* tab.
6. **Before takeoff** — at the holding point, last checklist, then he reports ready. The controller clears you to
   line up, then for takeoff.

At each question, your **respond button** says yes. Not ready yet? **Standby** (long press, or the **Pause** button
in the title bar): the crew waits, an amber banner shows it, and **Resume** starts everything again.

## In flight and at arrival

The copilot makes the takeoff callouts, the frequency changes and the in-flight checklists. The controller gives you
the climb, then the descent and the approach; the copilot reads back and checks that you have set your autopilot.
To ask for something (a level, a direct, an approach): the **Request** menu, at the top.

After landing: runway exit, taxi to a free parking stand, checklists, and the flight ends at the gate.

## What next

- A recorded flight can be replayed in the **debrief** (the chart icon in the title bar).
- Something doesn't work: [Troubleshooting](faq.md).

<nav class="guide-nav"><a href="./">← Guide contents</a></nav>
