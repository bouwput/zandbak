---
title: 12V batteries — types, voltage & state of charge
tags: [reference, motorcycle, electrical, battery]
kind: reference
date: 2026-11-29
updated: 2026-11-29
---

# 12V batteries — types, voltage & state of charge

Reference for the battery types you'll meet in the shed: flooded, AGM, gel and
LiFePO4 (lithium). Resting voltage → state of charge, plus the trade-offs of
each chemistry. Pair with the [NOCO G1100 notes](noco-g1100.md) for charging.

**Measuring rule:** voltage only means something *at rest* — no charger
connected, no load, and 30+ minutes after the last charge or ride (surface
charge inflates readings by 0.1–0.3 V). For LiFePO4 allow 2+ hours. All values
at ~20–25 °C.

## Resting voltage → state of charge

### Flooded lead-acid

| SOC | Resting voltage | Note |
|---|---|---|
| 100% | 12.70 V | fully charged |
| 90% | 12.58 V | |
| 80% | 12.46 V | good range |
| 70% | 12.34 V | |
| 60% | 12.24 V | recharge soon |
| 50% | 12.12 V | recharge recommended — don't go below for storage |
| 40% | 12.00 V | sulfation risk |
| 30% | 11.88 V | deep discharge zone |
| 20% | 11.76 V | battery at risk |
| 10% | 11.64 V | severe discharge |
| 0% | 11.50 V | fully discharged |

### AGM

| SOC | Resting voltage | Note |
|---|---|---|
| 100% | 12.90 V | rests ~0.2 V higher than flooded |
| 90% | 12.75 V | |
| 80% | 12.60 V | |
| 70% | 12.48 V | |
| 60% | 12.36 V | |
| 50% | 12.24 V | recharge recommended |
| 40% | 12.12 V | damage risk |
| 30% | 12.00 V | |
| 20% | 11.88 V | |
| 10% | 11.76 V | severe discharge |
| 0% | 11.60 V | fully discharged |

### Gel

Same curve as AGM, sitting ~0.05 V lower at each point (12.85 V at 100%,
12.19 V at 50%) — AGM values are a close approximation. Gel is the most
charge-voltage-sensitive of the lead-acid family: see the charge limits below.

### LiFePO4 (lithium)

Very flat curve — voltage barely moves from 90% to 20%, so a voltmeter is
only a rough guide (±10–15% at best).

| SOC | Resting voltage | Note |
|---|---|---|
| 100% | 13.40–13.60 V | settles here a few hours after full charge |
| 90% | 13.30–13.35 V | |
| 80% | 13.25–13.30 V | |
| 70% | 13.20–13.25 V | |
| 60% | 13.15–13.20 V | |
| 50% | 13.10–13.15 V | "half full" reads higher than AGM 100%! |
| 40% | 13.00–13.10 V | |
| 30% | 12.90–13.00 V | limit range for regular use |
| 20% | 12.75–12.90 V | steeper drop begins |
| 10% | 12.30–12.50 V | critical — charge soon |
| 0% | ~10.0–11.0 V | BMS cuts off; 0 V at terminals = protection mode, not dead (Shido: never below 9.6 V) |

Quick rules of thumb for LiFePO4: **≥13.3 V** full, **13.1–13.2 V** mid,
**<12.9 V** recharge soon.

## Chemistry comparison

| | Flooded | AGM | Gel | LiFePO4 |
|---|---|---|---|---|
| Typical price | € | €€ | €€ | €€€€ |
| Weight (same Ah) | heaviest | heavy | heavy | ~⅓ the weight |
| Cycle life | 200–500 | 300–600 | 300–600 | 2000–5000 |
| Spill/leak risk | yes (electrolyte) | no | no | no |
| Venting needed | yes | no | no | no |
| Mounting flexibility | upright only | any angle | any angle | any angle |
| Vibration tolerance | poor | good | good | excellent |
| Deep discharge tolerance | poor (sulfation below 50%) | moderate | moderate (slightly better than AGM) | good (BMS protects) |
| Self-discharge | high (5–10%/month) | low (1–3%/month) | low (1–3%/month) | very low (~2%/month) |
| Charge voltage (absorption) | 14.2–14.7 V | 14.4–14.8 V | 13.8–14.1 V (strict) | 14.2–14.6 V |
| Can the G1100 charge it? | yes (12V NORM) | yes (12V COLD/AGM) | yes (12V NORM = 14.5 V — check the battery's limit) | yes (12V LITHIUM) |

## Pros and cons

### Flooded (wet cell)

**Pros:** cheapest by far; widely available in every shop; tolerates
overcharging better than the others; recyclable.

**Cons:** must stay upright (spillable acid); needs venting (hydrogen gas);
highest self-discharge — a bike over winter needs a maintainer; loses capacity
fast if regularly discharged below 50%; check electrolyte level occasionally.

### AGM

**Pros:** sealed and spill-proof, mounts at any angle; low self-discharge
(survives winter storage much better); good vibration tolerance — well suited
to motorcycles; higher cranking amps for its size; no maintenance.

**Cons:** roughly double the price of flooded; doesn't like overcharging
(keep charging voltage ≤14.8 V); poor deep-discycle cycle life — same "never
store below ~50%" rule as flooded; heavier than lithium.

### Gel

**Pros:** sealed like AGM; very vibration tolerant; very low self-discharge;
can recover from deep discharge slightly better than AGM.

**Cons:** strictest charging limits — above ~14.1 V it forms irreversible gas
pockets in the gel and permanently loses capacity (many smart chargers'
"normal" 14.5 V profile is too high); most expensive lead-acid type; lower
cranking current than AGM; little real advantage over AGM for bike use, so it
has mostly fallen out of favour.

### LiFePO4

**Pros:** ~⅓ the weight; 4–10× cycle life; near-zero self-discharge; stable
voltage under load (cranks and accessories stay strong right to the end);
no sulfation; thousands of cycles even with deep discharges.

**Cons:** expensive; capacity drops hard in freezing cold, and **charging
below 0 °C damages the cells** (BMS usually blocks it); the flat discharge
curve makes voltage a poor SoC indicator — a "13.1 V, looks fine" battery can
be at 50%; needs lithium-compatible charging profiles (wrong lead-acid
profiles can trip the BMS or overcharge cells); a dead-looking battery may
just be BMS protection mode, which confuses diagnostics.

## Winter storage quick reference

- Lead-acid of any type: store **full**, ideally on a maintainer (self-discharge + sulfation is the main killer).
- Flooded discharges fastest, AGM/gel slowest of the lead-acids.
- LiFePO4: store at ~50–60% (≈13.15 V) and disconnect it — self-discharge is tiny, so months are fine. **But** if anything stays connected (alarm, clock), its usable reserve is only ~⅓ of a lead-acid battery: use a lithium maintainer (Shido: anything over a week).
- Cold lowers all voltage readings ~0.2 V at 0 °C, ~0.4 V at −20 °C — don't misread a cold-but-full battery.

## Shido LiFePO4 (e.g. the LTZ14S)

Shido publishes its own, more conservative bands, and they are lower than the
generic table above — a healthy Shido will always "look" less charged than
generic values suggest. Their rule of thumb: **fully charged ≈ 13.04 V**,
**needs charging below 12.80 V**, **12.40 V is the minimum to start**.

### Shido Connect app SOC bands

Shido's 4-colour SOC ring, as shown in the SHIDO CONNECT app (per battery):

| SOC ring | Band | Total voltage | Cell voltage |
|---|---|---|---|
| Green | 100–75% | >13.04 V | ≥3.26 V |
| Blue | 75–50% | 13.04–12.72 V | 3.18–3.26 V |
| Yellow | 50–25% | 12.72–12.40 V | 3.10–3.18 V |
| Red | 25–0% | <12.40 V | ≤3.10 V |

Below 12.40 V Shido counts the battery as discharged, but **without risk of
internal damage**. Below **9.6 V** the low-voltage alarm triggers: stop using
it and charge immediately — a battery drained under 9.6 V is difficult or
impossible to recover.

### Shido's blue-LED capacity indicator (non-Connect batteries)

These batteries have no colours, just blue LEDs on the cap — press and hold
TEST:

| Indication | Meaning |
|---|---|
| 3 blue LEDs (FUL) | ready for use (≥~13.0 V) |
| 2 blue LEDs (MED) | 12.8–13.0 V, needs charging |
| 1 blue LED (LOW) | <12.8 V, needs charging |

Give it a top-charge even at 3 LEDs when fitting a new battery; it prolongs
life. Wait **1 hour after charging** before pressing TEST, or you read surface
charge.

### Charging rules

- **Never above 15.0 V** — not from a charger, and not from the bike: never
  fit the battery to a vehicle whose regulator can exceed 15.0 V. Above 15.6 V
  the BMS stops charging, but the cells are irreparably damaged at that point.
- **No desulfation modes** — a lead-acid charger that pulses above 15.0 V will
  damage it.
- Charge at the battery's **STD** current from the SHIDO catalogue, never above
  its **MAX**. For the LTZ14S that is 2.5 A STD / 25 A MAX.
- Remove the battery from the vehicle before charging it externally.
- Optimum operating range is **−10 to +60 °C**; charging stops above 60 °C
  (over-temperature alarm).
- Cold morning trick: ignition + headlight on for 10 s, or crank 3 s / wait
  5 s / repeat — warms the cells for better cranking.

### LTZ14S (Shido catalogue data)

12 V · 5 Ah · 325 CA · 60 Wh · 150 × 87 × 110 mm · 1.12 kg (lead-acid
equivalent: ~4.2 kg) · terminals + / −.

### Reserve capacity — the catch

Start capacity is higher than lead-acid, but **reserve capacity is only ~⅓**:
anything left connected (alarm, parking light, GPS) drains a Shido roughly
**3× faster** than a lead-acid battery. Shido is explicit: if the bike has a
parasitic drain and sits for **more than a week**, put it on a lithium
maintainer. They also advise not using the parking light.

Official manual (in this repo, mirrored): [shido-lifepo4-manual.pdf](shido-lifepo4-manual.pdf)
— source: [AFAM/SHIDO — SHIDO_MANUAL_EN_2021.pdf](https://www.afam-group.com/s/SHIDO_MANUAL_EN_2021.pdf).
Model data from the [SHIDO catalogue](https://www.afam-group.com/s/20251006_SHIDO_Catalog-digital.pdf).

## Sources

- [Battery Calculators — lead-acid/AGM/gel SOC chart](https://batterycalculators.com/learn/lead-acid-voltage-chart/) (sourced from Battery University / Concorde)
- [Electronicx — LiFePO4 12V SOC table](https://electronicx.de/lifepo4-voltage-state-of-charge-table)
