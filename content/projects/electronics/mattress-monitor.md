---
title: "Mattress Monitor: Dual Bed Occupancy for Home Assistant"
date: 2026-12-07
categories: [electronics, home-assistant, 3d-printing]
tags: [esphome, esp32, esd, fusion-360, sensors]
status: in-progress
cover: /images/projects/mattress-monitor-splash.jpg
summary: "Two off-the-shelf medical bed-alarm pads, an ESP32 D1 mini, a little ESD armour and a magnet-mounted printed case: bed occupancy for both sides of the bed in Home Assistant."
---

## The short version

Hospitals use cheap vinyl pressure pads to tell nurses when a patient gets out of bed. They're a plain switch on a phone-style RJ9 plug, which makes them perfect bed-occupancy sensors. This build plugs two of them into an ESP32 D1 mini running ESPHome, adds proper ESD protection (these pads *will* zap you), and puts everything in a printed case that snaps onto the steel bed frame with magnets.

**What Home Assistant gets, per side of the bed:**

- **Occupied**: someone is on the bed.
- **Pad connected**: the pad is plugged in and the cable isn't cut.
- **Pad voltage**: an analog reading that shows contact quality over time.

## Parts

| Qty | Part | Notes |
|---|---|---|
| 2 | Sammons Preston bed sensor pad | 1-year version. 10"×30" is cat. 81561562, 20"×30" is 81561596. |
| 1 | ESP32 D1 mini (Wemos form factor) | |
| 2 | RJ9 / 4P4C jack | |
| 4 | SMAJ5.0A TVS diode | Unidirectional, SMA, marked "AE" |
| 4 | 10 kΩ ¼ W resistor | Pull-ups |
| 4 | 1 kΩ ¼ W resistor | Series |
| 4 | 100 nF ceramic disc capacitor | |
| 1 | Perfboard, 14 × 11 holes | About 36 × 28 mm |
| several | 6 mm magnets | Embedded in the case base for frame mounting |
| — | 30 AWG magnet wire, bare tinned bus wire | |

## Reverse-engineering the pad

Sammons Preston doesn't publish a pinout, so this is measured. With standard handset colours:

| Pin | Colour | Inside the pad |
|---|---|---|
| 1 | Black | Tied to red |
| 2 | Red | One side of the switch |
| 3 | Green | Other side of the switch |
| 4 | Yellow | Tied to green |

The switch sits between the red/black pair and the green/yellow pair. That's the trick that makes these pads "universal": the switch appears on both the centre pair *and* the outer pair, so the pad works with any monitor whichever pair it reads.

The always-on green–yellow short gives you a bonus signal for free. Ground yellow, pull green up, and green reads low whenever a pad is plugged in. Now *pad unplugged* and *bed empty* are two different states.

**Electrical behaviour:** normally open. About 10 Ω when you kneel on it, and about 140 Ω with a person lying on a 10" Tempur-Pedic that sits on top of the pad.

### Under the mattress? Surprisingly, yes

These pads are meant to go *on* the mattress, under the sheet. Memory foam spreads load, so I expected under-mattress placement to fail. It didn't: open when empty and about 140 Ω occupied. The higher resistance shows only part of the membrane is making contact, which is why occupancy is read on the ADC. If the contacts start to degrade, you'll see the voltage creep up long before detection fails.

### "1-year" isn't a timer

The 90-day / 180-day / 1-year labels are replacement guarantees sized to clinical use. Some short-life pads in this market really are timed (they have a battery circuit), but a plain switch that measures open/closed isn't one of them. These do eventually wear out, as the spacer crushes and the contacts oxidise. The voltage graph is your early warning for both.

## The zap: ESD protection

Slide a PVC pad across the floor and it charges up. Touch the plug and it discharges through whatever it's connected to. That's several kV, against an ESP32 GPIO rated for about 2 kV. Every line gets three layers of protection:

1. **SMAJ5.0A TVS at the jack**: takes the kV-level hit and clamps it to about 9 V.
2. **1 kΩ series resistor**: limits what gets past the TVS to a few mA.
3. **100 nF to ground at the GPIO**: soaks up the fast edge.

![Schematic of the ESD protection on one channel](/images/projects/mattress-monitor-schematic.svg)

### Why a 5 V TVS on a 3.3 V line?

It's counter-intuitive, but sub-5 V TVS parts leak heavily near their standoff voltage, often hundreds of µA at 3.3 V. The occupancy line sits at about 3.2 V when the bed is empty, and a 10 k pull-up only supplies about 330 µA, so a 3.3 V TVS would drag the reading around with temperature. A 5 V-standoff part leaks only a few µA. The series resistor covers the gap between the 9 V clamp and what the GPIO can take.

### Put the pull-up on the jack side

The 10 k pull-up connects *before* the 1 k series resistor. The GPIO draws no current, so the 1 k drops no voltage, and the low level is set only by the 10 k against the pad: about 46 mV at 140 Ω. Detection stays reliable up to about 3 kΩ of contact resistance.

### Checking the diodes

The Amazon bag only had a warehouse label, so the parts were identified by marking: "AE" on an SMA body is the standard SMAJ5.0A code. A Fluke 76 in diode mode read 0.89 V forward with red on the unbanded end, and open in reverse. That confirms the part is unidirectional and the band is the cathode. (A cheap meter read open both ways because its diode-test drive is too weak to forward-bias a large TVS junction.)

## Pin map

| Signal | Jack | ESP32 |
|---|---|---|
| Bed A occupied | J1 red | GPIO34 (ADC1) |
| Bed A connected | J1 green | GPIO35 |
| Bed B occupied | J2 red | GPIO32 (ADC1) |
| Bed B connected | J2 green | GPIO33 |
| Ground | J1/J2 yellow | GND |
| — | Black | Not connected |

GPIO32–35 are all on ADC1, which still works while Wi-Fi is on. None of them are strapping pins, so a plugged-in pad can't stop the board from booting.

| Condition | Connected (green) | Occupied (red) |
|---|---|---|
| Unplugged / cable cut | High | High |
| Empty | Low | High (~3.1 V+) |
| Occupied | Low | Low (~0.05 V) |

## Perfboard

![Perfboard layout](/images/projects/mattress-monitor-perfboard-layout.svg)

Four identical channels sit in column pairs, with ground buses on rows 1 and 11 and a 3V3 bus on row 7, all on the underside. Each SMA TVS gets converted to through-hole: tin the end caps and solder on clipped resistor leads to make a 0.2"-pitch axial part. Resistors lie flat and the disc caps fold down, for a total stack of about 6 mm. Point-to-point wiring uses 30 AWG magnet wire with burned-and-tinned ends.

**Build order:** buses → TVS (band toward the signal) → 10 k → 1 k → caps → solder bridges → jack wires → ESP wires → Kapton on the underside.

**Before powering up**, check with an ohmmeter: each ESP pad reads about 11 k to 3V3, open to GND with the bed empty, about 1.1 k to GND when occupied, and about 1.0 k to GND on a "connected" line with the pad plugged in.

## The case

Designed in Fusion 360 ("Mattress Monitor"), adapted from earlier Furnace Monitor and ESP32-with-HX711 cases.

- Holds the D1 mini, the protection board, and both RJ9 jacks with their latches facing away from each other.
- There's a dedicated bay behind the jacks for the perfboard (about 40 × 30 mm, about 10.6 mm clear height).
- **Embedded 6 mm magnets** in the base let it snap onto the steel bed frame. There are no screws or zip ties, and it comes off in a second for reflashing or swapping a pad.

## ESPHome

The first version used 500 ms ADC sampling, a 5-sample median, and 1 s / 3 s on/off delays. It worked, but took 3–4 seconds to react. The RC filter wasn't the cause; its time constant is 0.1 ms. The delay came entirely from the software filtering. The fast version samples at 10 Hz, keeps the raw reading internal, and sends a throttled copy to Home Assistant for graphing:

```yaml
sensor:
  - platform: adc
    pin: GPIO34
    id: bed_a_v
    internal: true
    attenuation: 12db
    update_interval: 100ms
    filters:
      - median:
          window_size: 3
          send_every: 1
  - platform: copy
    source_id: bed_a_v
    name: "Bed A Pad Voltage"
    filters:
      - throttle: 10s
  # Bed B: same on GPIO32

binary_sensor:
  - platform: template
    name: "Bed A Occupied"
    lambda: 'return id(bed_a_v).state < 1.0;'
    filters:
      - delayed_on: 200ms
      - delayed_off: 300ms
  - platform: gpio
    name: "Bed A Pad Connected"
    pin:
      number: GPIO35
      inverted: true
    filters:
      - delayed_off: 1s
  # Bed B: template on bed_b_v, connected on GPIO33 (pullup: false)
```

That gives about 0.5 s response. Rollover protection (don't report "left bed" when someone just shifts their weight) belongs in Home Assistant automations, for example `for: "00:00:05"` on the off transition. Each automation can then pick its own trade-off.

## Home Assistant

- Entities: occupied ×2, connected ×2, pad voltage ×2
- Suggested health alerts: occupied voltage trending above 0.5 V (contacts wearing) or empty voltage dropping below 3.0 V (spacer crushing)

## Lessons

- Medical "universal" accessories are often simple, well-built switches in disguise.
- Check the pad's internal shorts. One of them can double as a presence-detect line for free.
- Anything you drag across a floor and then plug in needs ESD protection.
- When choosing a TVS for a high-impedance line, leakage matters as much as clamp voltage.
- If a sensor is slow, look at the software filters before the hardware.
