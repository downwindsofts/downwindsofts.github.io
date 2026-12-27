---
layout: supercrew
lang: en
title: SuperCrew — Troubleshooting
---

# Troubleshooting and FAQ

## Connection

**"MSFS not running: start it and load a flight".** Start Microsoft Flight Simulator 2024 and load a flight:
**Start the flight** becomes available. If **"MSFS not found"** shows when you connect, the simulator was closed in
the meantime: start it again, load a flight, then try again.

**"MSFS in the menus: load a flight".** SuperCrew waits until you are in the cockpit. The career's screens, between two
missions, count as menus too.

**"Aircraft changed: reconnecting by itself".** You changed aircraft while SuperCrew was connected: it connects again
by itself within a few seconds.

**The main screen doesn't show, and SuperCrew mentions WebView2.** SuperCrew's main screen uses Microsoft
Edge WebView2, which comes with Windows 11 and almost every up-to-date Windows 10. If it is missing, SuperCrew shows
a fallback screen. Install WebView2 from
[Microsoft's page](https://go.microsoft.com/fwlink/p/?LinkId=2124703), then restart SuperCrew.

## The SuperCrew package

**"MSFS 2024 not found: start it once…".** MSFS has never been started on this Windows account, or it is installed
in an unusual folder. Start MSFS once, close it, then restart SuperCrew: the package installs. Otherwise, choose the
MSFS **Community** folder in **Settings › General**.

**The copilot moves nothing in the cockpit, or the taxi chevrons don't show.** The SuperCrew package isn't seen by
MSFS. Look at **Settings › General**:

- *SuperCrew package not in MSFS*: click **Install**, simulator closed.
- *Installed, but not linked into Community*: click **Create the link in Community**.
- *Older than the app's*: install it again, simulator closed.

Then restart MSFS.

**"SuperCrew bridge missing: no EFB route".** Same cause: MSFS doesn't load the package.

## The flight plan

**Which plan does SuperCrew use?** The 🗺 line under the phases shows it, and the copilot announces it at the start
of the flight. If the EFB still holds the previous flight's plan (the aircraft on the ground at another airport than
its departure), it is set aside and the line turns amber. On the ground, the line's button lets you **ignore** a plan
or **use it anyway**.

**The copilot says "No flight plan in the avionics, we'll go VFR".** SuperCrew only knows the plan that was **sent**:
the EFB is your tablet, what you prepare there stays private until you click **Send to ATC + Avionics** (*Send to
ATC* alone isn't enough). Send the plan before the clearance for an IFR departure; with no plan at that moment, you
depart VFR, whatever the aircraft.

**Changing rules in flight.** To go IFR, fill in the EFB properly, do **Send to ATC + Avionics**, then ask for your
IFR clearance in the **Request** menu. To go VFR, choose **Cancel IFR** in that menu (en route, in good visibility):
the controller confirms, squawk 7000 (1200 in the United States), and the rest of the flight is VFR.

**The copilot asks me for my cruise level.** Your EFB route has none: enter it in the MSFS EFB. Without a level,
SuperCrew picks one from the distance.

**The controller gives me another runway than the one in my plan.** As in real life, at departure as at arrival, he
gives the runway in use, the one most into the wind; your plan's runway is only kept in calm wind. The copilot tells
you at the gate: change the runway and the departure in the FMS, and your takeoff performance. You want another
runway? Ask for it with the **Request** menu: at the gate before taxi for the departure, with **Request approach**
for the arrival. The controller accepts it as long as the tailwind stays light.

## At the gate

**The battery runs down, or an engine won't start.** Ground power isn't connected: pressing the EXT PWR buttons isn't
enough if there's no ground power unit next to the aircraft. When the copilot asks you ("Ground power on the tablet
please"), ask for it from the aircraft's tablet (on the ATR, its own tablet: DC and AC).

## Your hardware

**The copilot moves a control I have for real (flaps, lights…).** It is still the copilot's. Set it to **Captain** in
**Settings › Crew › Who does what?**: the copilot will ask you instead of moving it.
See [Your hardware: who does what](installation.md#5-your-hardware-who-does-what).

**The copilot waits for a control I don't have (gear, flaps…).** The other way round: set it to **Copilot**, in the same
place. The gear, the flaps in flight and the engine start, he then moves on your order.

**My lever doesn't match the aircraft's.** At the gate, engines off, click **Settings › Crew › Check my controls**. If a
position isn't taken, correct it in the MSFS settings or in your hardware's software.

## The voice

**No voice.** Check that **voice callouts** are on (status bar) and the volume in **Settings › Voices**. On first
launch, the natural voice downloads: wait for the download to finish.

**The natural voice doesn't install.** Check your connection and the disk space. SuperCrew
tries again at each launch; meanwhile, it speaks with an English Windows voice.

**"No English voice".** Callouts are in English, as in real life. If the natural voice isn't available, SuperCrew uses
an English Windows voice: **Windows Settings › Time & language › Speech**, add an English voice, then restart
SuperCrew.

## Checklists

**An aircraft checklist is read at the wrong moment, or has absurd items.** The checklists of aircraft without a
SuperCrew profile come from their EFB, and some are badly made. Fix them in **Settings › C/L, joystick, keys › Edit
the checklists…**: when they are read, which items are read, the texts.

**Some items are missing (autobrakes, for example).** Raise the **EFB checklist level** to *Advanced* or *Expert*,
or tick the item in the editor.

## None of the above

Write to us: [Support page](/supercrew/support). If you can, give the time of the problem: SuperCrew records a log of
each flight.

<nav class="guide-nav"><a href="./">← Guide contents</a></nav>
