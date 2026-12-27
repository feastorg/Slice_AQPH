# Aqua pH Sensor (AQPH)

AQPH reads a pH electrode for aquaponics and hydroponics experiments. The
electrode plugs into a BNC jack (J2); a CA3140 (U2) and a TL081H (U4)
scale its EMF onto the Nano's A0, covering pH 0-14 over 0-60 °C. Use a
combination glass electrode of at most 500 MΩ, and calibrate with two
buffers at the working temperature. The [pH front end](#ph-front-end)
section below gives the span, trim and limits; a femtoamp input stage is
planned for r2 ([#2](https://github.com/feastorg/Slice_AQPH/issues/2)).

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_AQPH/)

## Connections

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J2 | pH PROBE (BNC jack) | pH electrode: centre pin to U2's input through R1 (4.7M), shell to GND |

**Only a pH electrode goes in this jack.** The other water slices use the same BNC,
and a wrong probe can read as a normal value: an oxygen probe at 42 mV reads pH 6.3,
an ORP probe at +220 mV reads pH 3.3.

**Probes in one tank.** The probe input is not isolated, and the BNC shell is the
board's ground. Do not share a tank with an earthed pump or heater unless the
Loaf's supply floats and no USB cable is connected: a current through the water
upsets the reading and can damage the reference electrode. If AQEC
must share the water, power it off while you read pH.

Put at most one sensor without isolation in a tank. AQPH, AQOR, AQEC, AQDO and any
grounded-junction thermocouple share the Loaf's ground. For the others use
Slice_ACAR_S2L, Slice_ACAR_L2L or Slice_AOEM, which isolate each probe, and
thermocouples with insulated junctions.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop: bus pin 6, R8 (1k), R9 (100k) to GND, through the buffer U5 |
| D3 | INT | slot bus INT |
| D4 | SYNC | slot bus SYNC |
| D5 | LED | status LED D1 (WS2812B-4020) |
| A0 | pH_out | pH front-end output |
| A4 / A5 | I2C_DAT / I2C_CLK | slot bus I2C |

## Status

- Built: not yet built. The silkscreen title reads
  "BREAD Slice / Aqua pH Sensor / SLC_AQPH / G3 r1 12-2026".
- Soldered by hand: the Nano (A1), the WS2812B-4020 (D1), the bus socket (J1), the BNC
  jack (J2), the trimmer RV1 and C5.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
- Clean: after hand-soldering J2 and C5, wash J2, R1, C5 and U2 with isopropyl
  alcohol on both sides and dry them. Keep fingers and no-clean flux residue off.
  U2's input has no guard: 85 GΩ of leakage to its -5 V pin already gives an error
  of 0.1 pH with a 100 MΩ electrode.
- Tested: no bench records. The front end has a SPICE check (see below).
- Known issues: [#9](https://github.com/feastorg/Slice_AQPH/issues/9)
  (core v1 follow-ups) and [#2](https://github.com/feastorg/Slice_AQPH/issues/2)
  (femtoamp input amplifier, guard ring and amplifier re-layout, for r2).

## Use

RV1 trims U2's gain; clockwise raises it, and mid-travel is the nominal setting
(see below).

**Supply.** The Nano's ADC measures against its 5 V rail. On USB alone that rail is
near 4.7 V. The reading at pH 7 does not move, because its offset follows the rail, but
the distance from pH 7 reads about 6 % too large (0.19 pH at pH 4). Do not scale the
counts: calibrate and measure on the same supply.

**USB.** The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at
about 6.7 V (7.4 V at most), so it stays off while only USB feeds the Slice. USB still puts
about 4 V on the bus of an unpowered Loaf: do not plug USB into a Slice there. Unplug it
before you switch the Loaf off: other Slices may lack this protection.

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the raw A0 counts and the e-stop input on serial, for the steps of
[`docs/testing.md`](docs/testing.md). It computes no pH and has not run on hardware.

**The Nano's pin D2 is the stack's e-stop.** Never make it an output and never switch
its pull-up on: U5 keeps such a sketch from holding the other Slices at run, but this
Slice would no longer see a stop. Do not run example sketches that use pins 2 to 5: D3,
D4 and D5 are INT, SYNC and the status LED.
([Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input))

## pH front end

The pH electrode connects to the BNC (J2). U2 (CA3140) amplifies its EMF and
U4 (TL081H) inverts it about a 1.98 V offset taken from the -5 V rail. The
result reaches the Nano's A0 through R7 (1 kΩ); D2 (BAT54) clamps A0 to
ground if U4 swings negative.

| | |
| --- | --- |
| Span | pH 0-14 over 0-60 °C |
| U2 gain | 3.99 at RV1 mid-travel (the nominal setting) |
| Trim (RV1) | gain 3.81-4.19 (-4.6 % / +5.0 %) |
| A0 at nominal gain | 0.48-3.50 V at 0 °C, 0.34-3.64 V at 25 °C, 0.14-3.83 V at 60 °C (pH 0 is the low end) |
| Resolution | 48.3 counts/pH at 25 °C on the 10-bit 0-5 V ADC (44.2 at 0 °C, 54.0 at 60 °C) |
| Bandwidth | -3 dB at 0.53 Hz with a 100 MΩ electrode |

At maximum trim A0 reaches 0 V only past an EMF of 475 mV, beyond pH 0 at
60 °C (463 mV); pH 14 at 60 °C reads 3.92 V. These are nominal figures:
before calibration the op-amps' offsets and input current can move A0 by up
to about ±90 mV (about ±0.4 pH). The 1 % resistors add about ±40 mV of offset and
3.5 % of gain, so the worst part clips at pH 0 and 60 °C.

**Electrode.** Use a combination glass electrode of at most 500 MΩ near room
temperature. U2's input current (10 pA typical, 50 pA maximum at 25 °C in
the CA3140 data sheet) flows through the electrode's resistance: up to
25 mV of offset at 500 MΩ, and it grows with temperature, as does the
resistance of a cold electrode.
C5 (2.2 nF across U2's input) is a C0G part, KEMET C0805C222J5GACTU, with
an insulation resistance of at least 100 GΩ at 25 °C; with the electrode it
forms a divider that reads 0.1 % low on a 100 MΩ electrode and 1 % low on
1 GΩ, which the calibration takes out.
Calibrate with the slice in its closed case, after 30 minutes under power: U2's input
current depends on the board's temperature. Repeat if the case gets 10 °C warmer or cooler.
Use two buffers (pH 7 and pH 4 or 10) at the water's working temperature,
and correct the slope for temperature in firmware (0.198 mV/K per pH). This board
does not measure temperature: take it from another sensor.
Then expect about ±0.12 pH, ±0.3 pH at worst, with a 100 MΩ electrode and a case up to
20 °C warmer than at calibration: calculated, without the electrode's own error.

**Shorted electrode.** A shorted probe, a wet connector or cracked glass reads pH 7
(A0 near 1.99 V), a normal value. If A0 does not move between two buffers, the
electrode or its cable is shorted.

**No electrode.** With the BNC open, U2's input floats on C5 (2.2 nF) and its
input current walks it to one rail (about 5 mV/s at 10 pA, about 18 mV/s at
A0). A0 then sits either at about -0.3 V, held by D2 (the ADC reads 0), or
near the +5 V rail at U4's positive limit (close to full scale); which one
depends on the part. Treat readings below 0.1 V or above 4.9 V as no electrode or over-range.

The SPICE check in `hardware/sim/` (`python3 hardware/sim/check.py`)
checks the span, gain, trim cap, bandwidth and clamp figures against the
schematic.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
