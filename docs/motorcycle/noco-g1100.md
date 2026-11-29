---
title: NOCO Genius G1100 — user guide
tags: [reference, motorcycle, electrical, battery]
kind: tool
url: https://no.co/support
date: 2026-11-29
---

# NOCO Genius G1100 — user guide

Condensed user guide for the G1100 6V/12V smart battery charger (V2.0).
Original: [no.co/support](https://no.co/support). Full PDF: [noco-g1100-user-guide.pdf](noco-g1100-user-guide.pdf).

## What it charges

All 6V & 12V lead-acid and 12V lithium-ion: Wet (flooded), Gel, MF, CA (calcium),
EFB, AGM, LIB. Battery capacity 2–40 Ah; maintains any battery size once charged.

## Box contents

- G1100 smart charger
- Battery clamp connectors
- Eyelet terminal connectors
- User guide, information guide and warranty

## Charging modes

| Mode | LED | Use for | Output |
|---|---|---|---|
| Standby | orange | No power, energy save | — |
| 12V NORM | white | Wet, gel, EFB, MF, calcium | 14.5 V · 1.1 A |
| 12V COLD/AGM | blue | Below 10 °C, or AGM | 14.8 V · 1.1 A |
| 6V NORM *(press & hold 3 s)* | white | 6V lead-acid only | 7.25 V · 1.1 A |
| 12V LITHIUM *(press & hold 3 s)* | blue | 12V lithium-ion / LiFePO4 | 14.2 V · 1.1 A |

!!! warning
    The press & hold modes are advanced modes. 6V NORM is for 6-volt lead-acid
    **only**; 12V LITHIUM is for 12-volt lithium **only** — check the battery
    manufacturer's recommended charge rates and voltages first (not all lithium
    packs have a BMS, and some are unsuitable for charging).

## Connecting and charging

Negative-ground system (the common case; reverse everything for positive ground):

1. Red clamp/eyelet to positive (POS, P, +) terminal.
2. Black clamp/eyelet to negative (NEG, N, −) terminal or vehicle chassis.
3. AC plug into the outlet last — don't face the battery while doing it.
4. Disconnect in reverse order, negative first.

Never connect to carburettor, fuel lines or thin sheet metal.

To start charging: verify voltage and chemistry, plug in (charger boots into
Standby/orange), press the mode button to select the right mode (hold 3 s for
advanced modes). The charger can stay connected indefinitely for maintenance.

## Charge LEDs

| LED | Pulsing | Solid |
|---|---|---|
| 25% (red) | < 25% charged | 25% charged |
| 50% (red) | < 50% charged | 50% charged |
| 75% (orange) | < 75% charged | 75% charged |
| 100% (green) | < 100% / maintenance topping up | Fully charged (others off) |

During maintenance the 100% LED pulses as the battery is topped off.

## Error diagnostics

Errors show as the Error LED and Standby LED flashing back and forth.

| Signal | Meaning |
|---|---|
| 1 flash | Battery won't hold a charge — have it checked |
| 2 flashes | Possible battery short — have it checked |
| 3 flashes | Battery voltage too high for selected mode — check battery & mode |
| Error LED solid red | Reverse polarity — swap the connections |
| Standby LED solid orange | Voltage too low to detect — jump-start the battery first |

## Charging steps (8-step smart charge)

1. **Analyze** — initial condition check
2. **Diagnose** — voltage, state-of-charge, health; only stable batteries charge
3. **Recovery** — high-voltage pulse desulfation for deeply discharged batteries
4. **Initialize** — gentle soft charge
5. **Bulk** — returns ~80% of capacity
6. **Absorption** — to ~90%, small current, limits gassing
7. **Optimization** — multi-layered profiles recapture full capacity
8. **Maintenance** — keeps the battery topped up; cycle 7↔8 repeats forever

## Charging times (approx., from 50% discharge)

| Battery size | Hours |
|---|---|
| 8 Ah | 3.6 |
| 12 Ah | 5.5 |
| 18 Ah | 8.2 |
| 24 Ah | 10.9 |
| 40 Ah | 18.2 |

## Specifications

- Input: 110–120 VAC, 50–60 Hz (working 85–130 VAC); 30 W max, ~85% efficiency
- Charge current: 1.1 A (6V and 12V); low-voltage detection 2 V; back drain < 5 mA
- Ambient: 0 °C to +40 °C; housing IP65; natural convection cooling
- Dimensions 6.02 × 2.5 × 1.5 in; weight 0.81 lb
- Features: CANBUS support, thermal monitor, load tracking, spark protection,
  reverse-polarity/overcurrent/short-circuit/overheat protection, memory of last mode

Support: 1.800.456.6626 · support@no.co · 30339 Diamond Parkway #102, Glenwillow, OH 44139, USA
