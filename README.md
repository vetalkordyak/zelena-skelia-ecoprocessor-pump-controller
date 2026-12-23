# Zelena Skelia EcoProcessor — Pump Controller (ESPHome)

🇺🇦 **[Українська версія → README_uk.md](./README_uk.md)**

[![Code: MIT](https://img.shields.io/badge/code-MIT-yellow.svg)](./LICENSE) [![Hardware: CC BY-NC-SA 4.0](https://img.shields.io/badge/hardware-CC%20BY--NC--SA%204.0-lightgrey.svg)](./LICENSE-HARDWARE.md)

> ⚠️ Non-commercial, unofficial "as is" project — no warranty, no
> liability on the author's part for any consequences of use. Details:
> section "8. License and Disclaimer" below.

A circulation-pump controller for a biofilter, based on the **ESP32-C3**, with
smooth pulsed power control via an AC dimmer (leading-edge phase-cut). This
firmware is a copy / analog of the **EcoProcessor** controller firmware and is
fully compatible in principle of operation with **«Zelena Skelia»** biological
septic systems — the same cyclic irrigation algorithm (ramp up → run → ramp
down → rest), multi-stage pump overload protection, and automatic restart
after a fault.

The project has two hardware variants with the same firmware core (the first ESP8266 build is kept as
[legacy](#53-legacy-esp8266-wemos-d1-mini)):

| Variant | What it is | Enclosure |
|---------|------------|-----------|
| **F** — printed circuit board | one PCB assembled by **JLCPCB** and snapped into two stacked boards (ESP32-C3-WROOM-02-H4, BL0942 metering, SMD triac T1635T-8G, power supply MEAN WELL IRM-03-5) | 3D-printed DIN case, **3 modules** (52.5 mm) |
| **M** — ready-made modules | RobotDyn 8A dimmer with its heatsink, ESP32-C3 SuperMini, HLK-PM01 and ACS712-5A, connected with short wires | 3D-printed DIN case, **4 modules** (70 mm) |

Both are designed for a utility box outdoors: design ambient **+45 °C** (box in the shade), worst case
**+60 °C** (sun), with the limits listed in section 7.

## What's new

- **New firmware for the ESP32-C3**: `pump_controller_f*.yaml` and `pump_controller_m*.yaml`.
- **A printed circuit board (PCB)** for variant F, with the files for ordering it assembled.
- **Two new 3D-printed DIN-rail cases**, one for each variant.
- The old ESP8266 firmware is kept in [`legacy/`](./legacy/esp8266/).

> ⚠️ **Status: not built yet.** The new hardware is designed and checked on models, but it has **not been
> built and tested yet**, and the new firmware has not run on real hardware. The author's running
> installation uses the legacy version. If you build variant F or M, do the first start with a lamp
> ([`docs/first-start.md`](./docs/first-start.md)) and only then connect the pump.

## 3D view and pictures

### 🧊 Open in the browser: [printed circuit board (F)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) · [ready-made modules (M)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m)

Nothing to install. Every picture below opens the 3D view of its variant.

**Variant F: printed circuit board case**

| closed | inside view | exploded |
|---|---|---|
| [![Variant F: printed circuit board case, closed](./hardware/3d-view/img/f-closed.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) | [![Variant F: printed circuit board case, inside view](./hardware/3d-view/img/f-open.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) | [![Variant F: printed circuit board case, exploded](./hardware/3d-view/img/f-explode.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) |

**Variant F: the board**

| top | bottom |
|---|---|
| [![Variant F: the board, top](./hardware/kicad/f/renders/panel_top.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) | [![Variant F: the board, bottom](./hardware/kicad/f/renders/panel_bottom.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) |

| as ordered, before snapping apart | the two halves stacked |
|---|---|
| [![Variant F: the board, as ordered, before snapping apart](./hardware/kicad/f/renders/panel_iso.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) | [![Variant F: the board, the two halves stacked](./hardware/kicad/f/renders/stack_iso.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f) |

**Variant M: case for ready-made modules**

| closed | without the cover |
|---|---|
| [![Variant M: case for ready-made modules, closed](./hardware/3d-view/img/m-closed.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) | [![Variant M: case for ready-made modules, without the cover](./hardware/3d-view/img/m-open.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

| exploded | the modules |
|---|---|
| [![Variant M: case for ready-made modules, exploded](./hardware/3d-view/img/m-explode.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) | [![Variant M: case for ready-made modules, the modules](./hardware/3d-view/img/m-mods.png)](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m) |

---

## Why this controller is needed

> 📺 **Source.** The description of the EcoProcessor's principle of
> operation and its programs (P1/P2/P3, irrigation cycles, energy
> savings) was obtained from an open source — an official video on the
> «Zelena Skelia» YouTube channel:
> https://www.youtube.com/watch?v=CfAyo-JgoCA

### The «Air Ring»® / «Eco Ring» biofilter

Plastic discs **«Air Ring»®** (or **«Eco Ring»**) are the most important
element of a standalone-sewage biofilter. Made of rigid plastic, with a
usable loading surface area of **180 m² per 1 m³**.

- **Biofilm formation.** The discs' main job is to provide an optimal
  environment for beneficial bacteria — naturally present in wastewater —
  to attach and develop. Microorganisms fix themselves onto the plastic
  surface, forming a biofilm, and feed on organic contaminants in the
  wastewater, oxidizing and breaking them down.
- **Self-cleaning ability.** The discs have a unique ability to clean
  themselves of dead biofilm residue. In older generations of filters,
  it was precisely dead bacteria that caused rapid clogging of the media,
  worsened aeration, and putrefaction, which would completely stop the
  treatment process. «Air Ring»® / «Eco Ring» discs require no special
  cleaning or replacement — they are durable and do not degrade during
  operation.
- **Advantages over brush and honeycomb media:** efficiency (greater
  contact between air, water, and microorganisms), environmental
  friendliness (no fine particles released into water or soil),
  cost-effectiveness (allows air flow to be dispersed at lower pressure
  without compressors that must run continuously), practicality
  (successfully tested in over 40,000 biofilters in more than 30
  countries worldwide — from hot climates to the Arctic).

### The role of the circulation pump

1. **Intake of clarified water.** First, domestic wastewater undergoes
   thorough mechanical treatment to remove fats, insoluble matter, and
   solid debris across three sections of the septic tank.
2. **Lifting and irrigation (aeration).** The pump lifts the already
   pre-clarified water up into the biological reactor. There, it
   irrigates (sprays) the liquid over the «Air Ring»® discs several
   times. This saturates the water with oxygen and brings it into active
   contact with the biofilm on the discs, where bacteria complete the
   biological breakdown of organic matter.

Reliable pump equipment from well-known global brands is used for
this — namely **Wilo, Kärcher, or Grundfos**.

> ⚙️ **Max Power and Min Power must be calibrated manually for each
> specific septic tank.** There is no one-size-fits-all setting —
> nozzles/sprayers, lift height, and the number of «Air Ring»® discs
> differ from installation to installation. So after mounting, these two
> parameters need to be **set empirically**, by observing the actual
> irrigation inside the bioreactor: the liquid must **evenly cover and
> irrigate all the discs**, without dry spots (too little power — doesn't
> reach/cover everything) and without overshoot or spraying past the
> media (too much power). Ramp Up/Down then smoothly "swings" the flow
> between these two verified limits, rather than between arbitrary
> values.

### The role of the controller

Thanks to the intelligent **EcoProcessor** control unit, the pump is
protected from overloads through a **multi-stage protection** system.
In addition, the controller optimizes the pump's operating cycles,
reducing the system's overall energy consumption by **more than 10x**.
For example, a Wilo-brand pump in such a system consumes only **33 W of
electricity per hour**.

This ESPHome firmware implements the same idea in an open way:

- **Cyclic irrigation instead of continuous operation** (P1/P2 modes,
  run ⇄ rest) — exactly the cycle optimization that delivers the
  multi-fold energy savings.
- **Smooth phase-cut power ramp up/down** (Ramp Up/Down) instead of a
  sudden full-power switch-on — a gentler start and stop on every
  irrigation cycle, less strain on the pump.
- **Pump current monitoring and automatic restart** — the controller
  watches the current and reacts to abnormal operating conditions
  (overload, rotor jam) by shutting the pump off and trying to restart
  it after a pause; the owner sees the retry counter (`Restart Attempts`)
  in the web UI.

---

## 1. Components

### Variant M — ready-made modules (4-module DIN case)

| # | Component | Purpose | Purchase link |
|---|-----------|---------|-----------------|
| 1 | **ESP32-C3 SuperMini** | microcontroller, Wi-Fi, native USB-C, web UI | see [`docs/ordering.md`](./docs/ordering.md) |
| 2 | **AC Dimmer RobotDyn 8A (1-channel)**, the heatsink on the triac is **kept** | leading-edge phase-cut for smooth pump power control | https://www.aliexpress.com/item/32802025086.html |
| 3 | **ACS712 5A current sensor** *(0.185 V/A — the standard sensitivity of the ACS712-5A)* | measures pump current for status indication and fault detection (power terminals IP+/IP− — on the dimmer's output, before the pump) | https://www.aliexpress.com/item/1005008375334741.html |
| 4 | **HLK-PM01 power supply**, isolated AC-DC 220V→5V | powers the SuperMini and the ACS712's logic side | [`docs/ordering.md`](./docs/ordering.md) |
| 5 | 10 kΩ + 12 kΩ resistors (ACS712 OUT divider), 100 nF capacitor (filter), 3 mm LED with a 1 kΩ resistor, fuse T5 A 5×20 with a holder, varistor, snubber 100 Ω + 22 nF X2, WAGO 221-413, twin ferrules, heat-shrink, wires | protection and wiring | [`docs/ordering.md`](./docs/ordering.md) |
| 6 | Drainage/circulation pump (AC, single-phase, ~220V, ~300 W) | actuator | depends on the installation, not included |

### Variant F — printed circuit board (assembled by JLCPCB, 3-module DIN case)

| # | Component | Purpose |
|---|-----------|---------|
| 1 | **ESP32-C3-WROOM-02-H4** (−40…+105 °C) | microcontroller, Wi-Fi, native USB-C |
| 2 | **SMD triac ST T1635T-8G** (D²PAK) on a copper pour + **MOC3052** optotriac + snubber | leading-edge phase-cut; no tall heatsink |
| 3 | **BL0942** energy meter, 1 mΩ shunt in the pump N line, optically isolated UART | current (and voltage, power, energy, frequency) instead of the ACS712 |
| 4 | **MEAN WELL IRM-03-5**, isolated 230 V → 5 V | logic power |
| 5 | fuse T5 A 5×20, varistor 14D431K, zero-cross detector EL814 | protection, synchronisation |

What to buy and which files to upload to JLCPCB: [`docs/ordering.md`](./docs/ordering.md). You order the parts and the
assembled board yourself; the author does not sell or order them.

---

## 2. Wiring diagram (ASCII)

Step-by-step wiring of variant M (every wire: from, to, cross-section, length,
ferrule/solder) is in [`docs/wiring-m.md`](./docs/wiring-m.md).
Variant F is wired on the PCB.

### 2.1 220V power circuit (mains → dimmer → current sensor → pump)

The current sensor sits **on the dimmer's output** (after the phase cut) —
it measures exactly the current actually going to the pump, not the overall
mains current upstream of the dimmer. In **M** that is the ACS712 in series
with the phase conductor (L) between the dimmer and the pump; in **F** it is
the 1 mΩ shunt of the BL0942 in the pump's N line.

```
  ~220V AC MAINS
   L ●───────────────────────────────────────┐
   N ●───────────────────┐                   │
                          │                   │
                          ▼                   ▼
              ┌─────────────────────────────────────────┐
              │      dimmer: RobotDyn (M) / triac (F)     │
              │                                           │
              │   AC-IN(N)                    AC-IN(L)    │
              │                                           │
              │            (triac, phase-cut)             │
              │                                           │
              │   AC-OUT(N)                  AC-OUT(L)    │
              └───────┬───────────────────────────┬───────┘
                      │                            │
                 GATE ●│                  Z-CROSS ●│   ── signals to the ESP32-C3 (see 2.2)
                      │                            │
                      │                            ▼
                      │                  ┌───────────────────┐
                      │                  │  M: ACS712-5A      │
                      │                  │   IP+ ────── IP−    │  ── current sensor,
                      │                  └──────┬───────┬──────┘     IN SERIES WITH L,
                      │                     OUT │(analog)             AFTER the dimmer
                      │                         │       │             (F: shunt in N)
                      ▼                         │       ▼
              ┌───────────────────────────────────────────┐
              │                  PUMP                       │
              │            N                    L           │
              └───────────────────────────────────────────┘
```

A fuse **T5 A** (5×20) sits in the mains input of both variants.

### 2.2 Control signals → ESP32-C3

```
  GATE (to the triac / dimmer)  ◄───────────  GPIO10
  ZERO-CROSS (from dimmer / ZC) ───────────►  GPIO3
  M: ACS712 OUT via 10k/12k     ───────────►  GPIO1 (ADC)
  F: BL0942 UART (optocouplers) RX ◄─ GPIO20,  TX ─► GPIO21
  LED indicator                 ◄───────────  GPIO8 (active LOW)
```

### 2.3 Logic power supply (220V → 5V, isolated)

**M** — the HLK-PM01 supplies 5V/GND to **two** consumers at once: the
ESP32-C3 SuperMini (5V pin) and the ACS712's logic side (the module's own
VCC/GND pins — not to be confused with the IP+/IP− power terminals, which sit
separately in series with L, see 2.1):

```
                               ┌──► 5V/GND ──► ESP32-C3 SuperMini (5V, GND)
~220V AC MAINS ──► HLK-PM01 ──┤
   (AC-DC, isolated)           └──► 5V/GND ──► ACS712 (VCC, GND — logic side)
```

**F** — the MEAN WELL IRM-03-5 gives 5 V; the ESP32-C3-WROOM-02 is powered from
the board's 3.3 V rail. The BL0942 "hot" side is powered from the mains by a
capacitor dropper and talks to the ESP through two optocouplers.

**ESP32-C3 pin map (per `firmware/board_esp32c3.yaml`, the same for M and F):**

| Pin | Function | M | F |
|-----|----------|---|---|
| `GPIO10` | dimmer gate output (`ac_dimmer`; M `leading_pulse`, F `leading`) | PSM (DIM/PWM) on the RobotDyn | MOC3052 LED driver |
| `GPIO3` | zero-cross input | Z-C on the RobotDyn | EL814 optocoupler (`RISING` edge) |
| `GPIO1` | ADC (ACS712 via a 10 kΩ / 12 kΩ divider and a 100 nF filter, `multiply: 1.833` before the 0.185 V/A) | ACS712 OUT | — (not used) |
| `GPIO20` / `GPIO21` | UART RX / TX to the meter (4800 baud) | — (not used) | BL0942 via optocouplers |
| `GPIO8` | status LED, active LOW | SuperMini on-board LED and a 3 mm LED in the case (from 3V3 through 1 kΩ) | LED on the front |
| `GPIO4` | buzzer (passive, 4 kHz), active HIGH | optional, through a transistor | on the board |
| `GPIO2`, `GPIO9` | strapping / BOOT only — **never used as signals** | | |
| `3V3` | dimmer logic power | **VCC of the RobotDyn from 3V3**, not from 5 V | on-board |
| `5V`, `GND` | power | HLK-PM01 output (shared with ACS712 VCC/GND) | IRM-03-5 |

> ⚠️ **RobotDyn VCC — only from 3V3.** The Z-C output is pulled up to the
> module's VCC, and ESP32-C3 pins are **not 5 V tolerant**. Measure Z-C
> (≤ 3.3 V) before connecting GPIO3 — see [`docs/first-start.md`](./docs/first-start.md).

> ⚠️ **Electric shock hazard.** The dimmer, the current sensor (in series with
> the phase), the power supply and (in F) the whole power part of the board
> operate at mains voltage (220V). All wiring work must only be done with the
> panel/line fully de-energized, ideally through a breaker and RCD. The
> ESP32-C3's logic side is galvanically isolated from the mains only thanks to
> the isolated power supply (and, in F, the optocouplers) — do not use
> non-isolated power supplies.

---

## 3. Principle of operation

The firmware implements a non-blocking state machine (`interval:` every
100ms) with four states:

```
      0 = stopped
        │ (Pump: Enabled = ON)
        ▼
      1 = running ──(work phase reached Work Time)──► 2 = resting
        ▲                                                  │
        │◄────────────────(Rest Time elapsed)──────────────┘
        │
        │ (fault: no current while the dimmer is active)
        ▼
      3 = fault ──(Retry Delay elapsed)──► back to 1 = running
```

### Operating modes (`select: Operating Mode`)

Switched via a single selector in the web UI ("Pump Control" group),
no reflashing needed. Changing the mode on the fly immediately starts a
new cycle from the "running" phase (`g_state = 1`, ramp up).

#### P1 Standard — normal operating mode

- Work: **120s (2 min)**, rest: **480s (8 min)** → full cycle 10 min,
  the pump is active ≈ **20%** of the time.
- Use case: typical daily load — wastewater comes in regularly, requires
  regular circulation/discharge without excessive pump wear.
- All 4 timing parameters (Work/Rest/Ramp Up/Ramp Down Time) are
  editable separately in the "Mode P1 — Standard" group.

#### P2 Economy — economy mode

- Work: **60s (1 min)**, rest: **1740s (29 min)** → full cycle 30 min,
  the pump is active only ≈ **3.3%** of the time.
- Use case: periods of low load (night, no occupants, off-season) —
  significantly less pump run-time and power consumption, while the
  liquid still doesn't stagnate.
- Parameters are fully independent from P1 (separate "Mode P2 —
  Economy" group) — both profiles can be kept ready and switched
  between without recalculating anything.

#### P3 Constant — pump testing mode

- The pump runs at **100% power continuously**, with no "run/rest"
  cycling and no level pulsing at all — ramps (Ramp Up/Down) are not
  used here, the dimmer is effectively fully open.
- Use case: **exclusively for testing the pump at full power without
  the dimmer** — to check whether the pump itself is functional and
  draws normal current/flow, without any influence from phase control.
  This is not a normal operating mode for the biofilter.
- Fault detection still works here too, but via a separate code branch:
  it checks directly whether there is current at 100% power, with no
  dependency on the ramp up/down phase (which doesn't exist in this
  mode).

#### Power pulsing within the "run" phase (P1/P2)

Unlike simply "switch on at a fixed power," in P1/P2 modes the power
level within the run phase continuously **pulses in a triangle wave**
between **Min Power** and **Max Power** until the work time ends:

```
level (%)
 Max ─┤      ╱╲          ╱╲          ╱╲
      │     ╱  ╲        ╱  ╲        ╱  ╲
      │    ╱    ╲      ╱    ╲      ╱    ╲
 Min ─┤   ╱      ╲    ╱      ╲    ╱      ╲
      └──┴────────┴──┴────────┴──┴────────┴──► time
         Ramp Up  Ramp Down  Ramp Up  Ramp Down …
         (e.g. 0.1s)  (e.g. 14s)
```

In other words, one "tooth" = Ramp Up Time (fast rise to Max) + Ramp
Down Time (slower decay to Min), repeating in a loop until the run phase
ends. By default the ramp-up is much faster than the ramp-down (0.1s vs
14s) — an almost instant "kick" followed by a smooth fade, rather than a
symmetric sine wave. This is the same "smooth pulsing" mentioned at the
top of this README — it's gentler on the pump and pipes than holding one
fixed power level for the entire run phase.

#### Example factory settings (from the video)

In the official «Zelena Skelia» video (source — see the top of this
README), the manufacturer gives an example configuration of the
EcoProcessor control unit for three septic tank models. The original
notation (as spoken in the video) and its decoding into this firmware's
terms are shown side by side, for verification:

**Video notation:** `H` = Rest (minutes), `H.` = Work (minutes),
`h` = Ramp Down (seconds), `h.` = Ramp Up (seconds), `V` = Min Power (%),
`V.` = Max Power (%).

| Model | Mode | Original from the video | Work Time | Rest Time | Ramp Up | Ramp Down | Min Power | Max Power |
|-------|------|---------------------------|-----------|-----------|---------|-----------|-----------|-----------|
| **ZS4** | P1 (Р-1) | `H8 H.2 \ h14 h.1 \ V32 V.38` | 120s (2 min) | 480s (8 min) | 0.1s | 14s | 32% | 38% |
| **ZS4** | P2 (Р-2) | `H29 H.1 \ h14 h.1 \ V32 V.38` | 60s (1 min) | 1740s (29 min) | 0.1s | 14s | 32% | 38% |
| **ZS6** *(3 turns)* | P1 (Р-1) | `H13 H.2 \ h14 h.1 \ V37 V.55` | 120s (2 min) | 780s (13 min) | 0.1s | 14s | 37% | 55% |
| **ZS6** | P2 (Р-2) | `H29 H.1 \ h14 h.1 \ V37 V.55` | 60s (1 min) | 1740s (29 min) | 0.1s | 14s | 37% | 55% |
| **ZS8** | P1 (Р-1) | `H10 H.2 \ h14 h.1 \ V37 V.55` | 120s (2 min) | 600s (10 min) | 0.1s | 14s | 37% | 55% |
| **ZS8** | P2 (Р-2) | `H29 H.1 \ h14 h.1 \ V37 V.55` | 60s (1 min) | 1740s (29 min) | 0.1s | 14s | 37% | 55% |

Work Time, Rest Time, Ramp Up, and Ramp Down in this firmware's defaults
already match the **ZS4** row in the table above (120s/480s for P1,
60s/1740s for P2, 0.1s/14s ramp up/down). **The default Max Power and
Min Power (75%/55%) do not match the video** — this is either a
different model, or values manually tuned for a specific pump (see the
⚙️ note above about calibrating Max/Min Power for actual disc
irrigation).

### Fault protection

If the dimmer is active (`level ≥ 5%`) and the current sensor (`pump_current`: ACS712 in M, BL0942 in F)
sees no current for more than **Fault: Detection Time** seconds — the
system treats this as a fault (overload / rotor jam), shuts the pump
off, waits **Fault: Retry Delay** seconds, and tries to start again. The
retry counter (`Restart Attempts`) is visible in the web UI. This
function can be disabled via the **Fault Detection: Enabled** switch.

### Current measurement (RMS)

Because of the dimmer's phase-cut, the pump current is not a smooth sine wave
but a series of short pulses. Both variants give the same sensor
`pump_current` (A) to the fault logic:

- **M** — the ACS712 signal is read by the ADC (GPIO1) and `ct_clamp` computes
  the AC RMS over a **200 ms** window (10 whole mains periods), so the phase-cut
  averages out wherever the sampling starts; the DC offset (≈ 2.5 V) is removed
  by `ct_clamp` itself;
- **F** — the **BL0942** measures true RMS in hardware (it also provides
  voltage, power, energy and frequency).

Either way, no reading "jumps" typical of a naive single-sample measurement
under phase control.

### LED indication (LED, GPIO8)

A single onboard LED shows the system's current state without needing
to open the web UI. The "tick" logic (`g_led_tick`) generates a cycle of
20 ticks at 100ms each = **2 seconds per full pattern cycle**, and all
the patterns below are built on that cycle length.

| State | What the LED shows | Pattern (1 cell = 100ms, 2s total) |
|-------|----------------------|--------------------------------------|
| **0 — Stopped** | Off continuously | `░░░░░░░░░░░░░░░░░░░░` |
| **1 — Running** | Solid on (no blinking) | `████████████████████` |
| **2 — Resting** | 1 short blink every 2s (100ms on / 1900ms off) | `█░░░░░░░░░░░░░░░░░░░` |
| **3 — Fault** | Double blink every 2s (2×200ms on with a gap, then a long pause) | `██░░██░░░░░░░░░░░░░░` |

*(`█` = LED on, `░` = off; read left to right as 20 consecutive 100ms
segments)*

So, just by looking at the indicator, you can tell the state at a
glance:
- **not blinking, not lit** → pump stopped (Pump: Enabled = OFF, or P3
  hasn't started yet);
- **solidly lit, no blinking** → currently in the "running" phase;
- **one short "blip" every ~2s** → the "rest" phase between cycles
  (Resting) — everything is normal, just waiting;
- **two short blinks in a row every ~2s** → fault, the system is
  waiting before retrying — worth checking the pump/pipe if this
  repeats (see the `Restart Attempts` counter).

> Note: in **P3 Constant** mode, the LED behaves as in the Running
> state (solid on) until a fault occurs — there is no separate pattern
> for P3, since for the controller it's just another kind of "running."

---

## 4. Web interface (`web_server`, port 80)

Settings are grouped on the device's page:

| Group | Contains |
|-------|----------|
| **Pump Control** | operating mode (P1/P2/P3), pump on/off |
| **Power Settings** | Max Power / Min Power (%) — shared between P1 and P2, calibrated empirically for the specific septic tank (see "The role of the circulation pump" above) |
| **Status & Monitoring** | current phase, time remaining (M:SS), power, current, running status |
| **Mode P1 — Standard** | work/rest/ramp-up/ramp-down time + a text minute-hint under each parameter |
| **Mode P2 — Economy** | the same for the economy mode |
| **Fault & Recovery** | fault detection time, retry delay, retry counter |

---

## 5. Installation / flashing

### 5.1 ESPHome and secrets

1. Install ESPHome (the configs were checked with version 2026.12.2):
   ```bash
   python3 -m venv .venv-esphome
   .venv-esphome/bin/pip install esphome==2026.12.2
   ```
2. Create your secrets file (it is git-ignored — real Wi-Fi passwords and keys
   never go into the repository):
   ```bash
   cp secrets.example.yaml secrets.yaml
   ```
   and fill it in:

   | Key in `secrets.yaml` | What to substitute |
   |---------------------------|-----------------------|
   | `wifi_ssid` / `wifi_password` | your main Wi-Fi network |
   | `wifi_ssid_2` / `wifi_password_2` | backup Wi-Fi network |
   | `api_encryption_key` | Home Assistant API encryption key — generate with: `python3 -c "import base64,os; print(base64.b64encode(os.urandom(32)).decode())"` |
   | `ota_password` | your own OTA update password |
   | `ap_password` | fallback Access Point password (appears if Wi-Fi is unavailable) |

   > The example key in `secrets.example.yaml` only lets `esphome compile`
   > pass — replace it before flashing a real device.
3. First flash — via USB-C (native USB, no extra adapter), **only with the
   mains plug out**:
   ```bash
   .venv-esphome/bin/esphome run pump_controller_m.yaml   # variant M
   .venv-esphome/bin/esphome run pump_controller_f.yaml   # variant F
   ```
   `*_uk.yaml` — the same with Ukrainian web-UI hints.
4. **First start with a lamp instead of the pump** —
   [`docs/first-start.md`](./docs/first-start.md). Connect the pump only after all its steps pass.
5. All subsequent updates — over the network (OTA), no cable needed
   (`esphome run <file>` and pick the network address).
6. Device web UI: `http://<device-ip>/` (the IP is on your router's client list).
7. Home Assistant: add the device through the **ESPHome** integration and enter the
   `api_encryption_key` from your `secrets.yaml`.

### 5.2 Firmware layout

| File | Purpose |
|------|---------|
| `pump_controller_{m,f}.yaml`, `pump_controller_{m,f}_uk.yaml` | entry points: `substitutions` + `packages` only (EN / UA web-UI hints) |
| `firmware/core.yaml`, `firmware/core_uk.yaml` | the pump logic (modes P1/P2/P3, ramps, fault protection, web UI) — ported unchanged from the legacy build |
| `firmware/board_esp32c3.yaml` | ESP32-C3, esp-idf, logger on the native USB, `wifi.output_power: 10dB`, LED GPIO8, `ac_dimmer` gate GPIO10 / zero-cross GPIO3, `method: leading_pulse` |
| `firmware/zero_cross_f.yaml` | **F**: `method: leading` + `zero_cross_interrupt_type: RISING` |
| `firmware/buzzer.yaml`, `firmware/buzzer_uk.yaml` | buzzer on GPIO4: on a fault a double beep every 2 s for one minute, then once every 10 min; "Buzzer" switch. On in **F**, commented out in **M** |
| `firmware/current_acs712.yaml` | **M**: ACS712 on GPIO1 → sensor `pump_current` |
| `firmware/current_bl0942.yaml` | **F**: BL0942 over UART GPIO20/GPIO21 → sensor `pump_current` (+ voltage, power, energy, frequency) |

**M** keeps the `leading_pulse` method of the legacy build with the same RobotDyn module.
**F** uses `leading` together with the `RISING` zero-cross edge; the two belong together.
Neither has been confirmed on real hardware yet.

### 5.3 Legacy: ESP8266 (Wemos D1 mini)

The first build — Wemos D1 mini V4 + RobotDyn dimmer + ACS712 + HLK-5M05 —
is kept unchanged in [`legacy/esp8266/`](./legacy/esp8266/): configs
`pump_controller.yaml` / `pump_controller_uk.yaml` and a short README. Use it
only for the old build. Its pins: dimmer gate `GPIO4` (D2), zero-cross `GPIO5` (D1), LED
`GPIO2` (D4, active LOW), ACS712 on `A0`; dimmer logic from 3V3, the
Wemos D1 mini and ACS712 from the HLK-5M05 5 V.

---

## 6. Safety

- **Mains 230 V / 50 Hz.** All 220V wiring work must be done only by a
  qualified person with the power off, through a circuit breaker and **RCD
  (30 mA)**. In both variants the dimmer/triac side is at mains potential.
- **Lamp first.** The first power-up of a new unit — with an incandescent
  lamp (60–100 W) as the load, ideally through an extension with a 6 A
  breaker and an RCD ([`docs/first-start.md`](./docs/first-start.md)).
  Only then the pump.
- **Before the first power-up of both variants:** continuity check and an
  insulation test (megohmmeter, 500 V DC) mains ↔ low-voltage, plug out
  ([`docs/assembly-m.md`](./docs/assembly-m.md), [`docs/assembly-f.md`](./docs/assembly-f.md)).
- **USB rule:** flash over USB only with the mains plug out; the USB cable is
  disconnected while mains is on (logs and updates over Wi-Fi).
- Fuse **T5 A** is in the mains input of both variants; the pump's inrush
  current is several times the nominal — measure it before the final choice.
- The enclosure is printed from **ASA** and **PETG** (which part from which: section 7; PLA softens at ~55–60 °C) and must
  keep its vent slots open; the design ambient is +45 °C, +60 °C is a
  documented accepted risk for the M power supply (section 7).
- Once you've filled in `secrets.yaml` with real Wi-Fi passwords, an API key
  and an OTA password, **do not publish or commit it** — it is git-ignored on
  purpose.

---

## 7. Enclosure (3D printing)

Both enclosures are printed
without supports with heat-set brass M3 inserts (no self-tapping screws), clip
onto a DIN rail (TS35) and fit the utility box profile (height ≤ 90 mm, 45 mm
front step). Vent slots (2 mm with louvres) at the top and bottom are
**mandatory**: do not cover them.

**Material.** Variant F: base from **ASA**, the rest from PETG (above +50 °C in the box also the deck, trays
and cover from ASA). Variant M: base, wall, tray and cover from **ASA**; latch and gauge may be PETG. Not PLA.

| | Variant M | Variant F |
|---|---|---|
| Size | 4 modules (70 mm) | 3 modules (52.5 mm) |
| Contents | modules in printed seats: removable, no glue | two boards one above the other, barrier deck between them, screw terminals in the case; no soldering |
| STL | [`base_m.stl`](./hardware/enclosure/output/m/base_m.stl), [`wall_m.stl`](./hardware/enclosure/output/m/wall_m.stl), [`tray_m.stl`](./hardware/enclosure/output/m/tray_m.stl), [`cover_m.stl`](./hardware/enclosure/output/m/cover_m.stl), [`latch_m.stl`](./hardware/enclosure/output/m/latch_m.stl), fit gauge [`gauge_m.stl`](./hardware/enclosure/output/m/gauge_m.stl) | [`base_f.stl`](./hardware/enclosure/output/f/base_f.stl), [`cover_f.stl`](./hardware/enclosure/output/f/cover_f.stl), [`deck_f.stl`](./hardware/enclosure/output/f/deck_f.stl), [`tray_in_f.stl`](./hardware/enclosure/output/f/tray_in_f.stl), [`tray_out_f.stl`](./hardware/enclosure/output/f/tray_out_f.stl), [`latch_f.stl`](./hardware/enclosure/output/f/latch_f.stl), [`spacer_f.stl`](./hardware/enclosure/output/f/spacer_f.stl) |
| To edit | [`enclosure_m.step`](./hardware/enclosure/output/m/enclosure_m.step), [`enclosure_m.FCStd`](./hardware/enclosure/output/m/enclosure_m.FCStd) | [`enclosure_f.step`](./hardware/enclosure/output/f/enclosure_f.step), [`enclosure_f.FCStd`](./hardware/enclosure/output/f/enclosure_f.FCStd) |
| Assembly | [`docs/assembly-m.md`](./docs/assembly-m.md), wiring [`docs/wiring-m.md`](./docs/wiring-m.md) | [`docs/assembly-f.md`](./docs/assembly-f.md) |

3D view in the browser: [variant F](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#f), [variant M](https://vetalkordyak.github.io/zelena-skelia-ecoprocessor-pump-controller/hardware/3d-view/viewer.html#m).

> ⚠️ **Accepted thermal risk (M).** The HLK-PM01 is rated to +60 °C; with the
> design ambient +45 °C the air in the 4-module case is ≈ 59 °C, so there is almost no
> margin (accepted by the author). At +60 °C ambient (direct
> sun) the limits of some parts are exceeded in both variants — shade the box.
> The cooler-running MEAN WELL IRM-03-5 does not fit the current M case.

> ℹ️ The [`3d-print/legacy/`](./3d-print/legacy/) folder contains the **first, "as is"
> example enclosure** (hot-glued Wemos, dimmer, ACS712, HLK) — kept only for
> history. New builds use the enclosures above.

---

## 8. License and Disclaimer

**License:** the code in this project (the ESPHome configs `pump_controller_*.yaml`, `firmware/`) is
distributed under the **MIT License** — see the [`LICENSE`](./LICENSE)
file. You are free to use, copy, modify, and distribute it, with no
warranty. The board, the enclosures and the documents are under
**CC BY-NC-SA 4.0**: build and change them for yourself, credit the author, **no
commercial use** — see [`LICENSE-HARDWARE.md`](./LICENSE-HARDWARE.md).

**Non-commercial, unofficial project.** This is a hobbyist project
built for personal home use. The project is **not affiliated or
associated** with the «EcoProcessor» manufacturer, the **«Zelena
Skelia»** brand, the owners of the «Air Ring»® / «Eco Ring» trademarks,
or the pump manufacturers (Wilo, Kärcher, Grundfos), and is not their
official or licensed firmware or product. All mentioned names are the
property of their respective rights holders, referenced here solely to
explain compatibility and the principle of operation.

**Patents and underlying technology.** The original systems mentioned
in this README (biofilters, pump control algorithms, etc.) may be
protected by patents or other intellectual property rights of their
manufacturers. The description of the EcoProcessor's principle of
operation and its programs in this README is based solely on an **open
source** — an official video on the «Zelena Skelia» YouTube channel
(https://www.youtube.com/watch?v=CfAyo-JgoCA), without access to any
internal/proprietary manufacturer documentation. This project makes no
claim to rights over such technology — the implementation in
the ESPHome configs is an independent, self-made development by the
author for their own equipment.

**Disclaimer.** The firmware and documentation are provided **"AS IS"**,
without any warranty. You install and use this controller **entirely at
your own risk**. The work involves wiring under mains voltage (220V —
electric shock hazard) and controlling the pump of a wastewater
treatment system (risk of equipment damage, overflow, or septic system
failure from incorrect configuration or malfunction). The author
**bears no liability** for any damages, injuries, property damage,
failure of the biological treatment process, or other consequences,
direct or indirect, related to using, assembling, or modifying this
project. Installing the 220V power section is recommended to be
entrusted to a qualified electrician.

**Hardware.** The PCB, the enclosures and the wiring instructions are provided
"as is" too: they are not certified (no CE/EMC testing) and are not a
substitute for the work of a qualified electrician.

---

## 9. Project files

| File | Purpose |
|------|---------|
| `pump_controller_m.yaml` / `pump_controller_f.yaml` | ESPHome entry points for variants M and F, English web-UI hints (`substitutions` + `packages`) |
| `pump_controller_m_uk.yaml` / `pump_controller_f_uk.yaml` | the same, Ukrainian |
| `secrets.example.yaml` | template for `secrets.yaml` (git-ignored) |
| `firmware/` | the shared core, the ESP32-C3 board and the two current-sensor packages (section 5.2) |
| `legacy/esp8266/` | the first ESP8266 configs, unchanged |
| `hardware/` | printed circuit board (`kicad/f/`), enclosures (`enclosure/output/`), 3D view (`3d-view/`); see [`hardware/README.md`](./hardware/README.md) |
| `docs/ordering.md` | what to order for M and F, JLCPCB options |
| `docs/assembly-m.md`, `docs/wiring-m.md` | assembly and the wire table of variant M |
| `docs/assembly-f.md` | check, varnish, enclosure, first flash of variant F |
| `docs/first-start.md` | the mandatory first start with a lamp |
| `3d-print/legacy/*.stl` | the first "as is" enclosure (history) |
| `LICENSE` | MIT license text (code) |
| `LICENSE-HARDWARE.md` | CC BY-NC-SA 4.0 (board, enclosures, documents) |
| `README.md` | this file (English) |
| `README_uk.md` | Ukrainian version of this README |
