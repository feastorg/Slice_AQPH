---
title: "Testing"
description: "First power-up and results."
---

# Testing

The board is not built, so nothing has been measured. If a step fails, switch off, do what it says, and
repeat it before you go on. The simulation of the front end: [README](../README.md#ph-front-end).

- **You need** a Nano with the test sketch; a bench supply for 12 V with a current limit and an output
  switch; a meter; an oscilloscope; 1 kΩ on two clip leads, the **stop lead**; a BNC lead with two clips;
  a 1.5 V AA cell with 10 kΩ and another 1 kΩ, the **test cell**; and for the last section a pH electrode
  with a BNC plug, buffers of pH 7 and pH 4 in two beakers, and a thermometer.
- **The test sketch** is in `firmware/`. Load it with the Nano on the desk, from the repo's root:
  `pio run -d firmware -t upload`, then `pio device monitor -d firmware`, 115200 baud. It takes no
  commands. Once a second it prints a line such as `A0:407 D2:0`: one raw reading of A0 in ADC counts, not
  averaged, and D2, where 0 is stop. On the desk both inputs are open, so any values are right there. On
  the board D1 is blue for a second after a reset, then red while D2 is 0 and green while it is 1.
  **Without the stop lead `D2:0` and red are right.** Opening the monitor usually resets the Nano. It has
  not run on a board.
- **What can hurt.** This board has no dangerous voltage and no hot part. The board itself can be
  destroyed: nothing protects U1 against reversed polarity, and 12 V on a signal pin destroys the Nano.
  J2's centre goes to an input that static charge can upset: touch J2's shell first.
- **The electrode goes on last,** in a beaker. No step here puts it in a tank, least of all in one with
  fish: the input is not isolated, and the electrode's reference is this board's ground.
- **"Switch off"** means: take the USB cable out, switch the 12 V off, and wait until +5V reads under 0.5
  V. **If something smokes or gets hot: the 12 V first, at the supply's output switch, then USB.**
- **Where to clip.** Ground is J2's shell. Oscilloscope ground only there, never on J2's centre: an
  earthed oscilloscope or a PC earths the board, which is harmless until an electrode stands in earthed
  water. "+12V" is the bare pad of D3, which is not fitted, nearer the bus socket J1, "+5V" the Nano's 5V
  pin (with the Nano out: the 4th hole from the end away from "USB", on the side away from the bus
  socket), "−5V" the end of C11 nearer the board's title, "A0" the end of R7 nearer D2.

## Before power

1. **Look.** Lay the board on something that does not conduct, with the Nano out and J2 empty. D3, C19 and
   C20 stay empty. Wash the flux off J2, R1, C5 and U2 as the README says ("Clean"), and let them dry:
   step 8 fails on a dirty board.
2. **Measure,** meter on ohms. A climbing reading can take a minute.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | +12V | GND | climbs above 10 kΩ | near 0: a short, or C1 |
   | +5V (socket, 5V) | GND | climbs above 1 kΩ | near 0: a short near U1, L1 or D1 |
   | GND | −5V | climbs above 1 kΩ | near 0: a short near U3, C10 or C16 |
   | U1 pin 1 (back, at `*`), on the pin itself | +5V | under 1 Ω | open: solder it. Without it +5V follows the 12 V and destroys D1, U2 and U4 |
   | J2's centre | J2's shell | no reading, above 20 MΩ | 4.7 MΩ: C5 is shorted. Less: wash again. If it stays the same, go on: step 8 decides |

## First power

Supply minus to J1 pin 1 ("GND", at the end toward the OSHW logo), plus to J1 pin 2 ("12V"), **limit 0.2
A**. Check the polarity at the wire ends with the meter first. Pin 3, beside the plus, is the bus clock
SCL: 12 V must not touch it. Use the output switch, not a live plug. J2 empty.

3. Nano out. Set 6 V and switch on: +5V stays near 0 V. Raise it slowly to 12 V: +5V comes at 7.1 to 8.1 V
   and reads 4.95 to 5.10 V, −5V reads −4.8 to −5.1 V (calculated), and under 0.05 A flows. Lower the
   supply: +5V goes at 6.1 to 7.4 V.
   - +5V above 5.2 V: the 12 V off at once, then check U1's pin 1. From 5.1 to 5.2 V: write it down and go
     on. Supply at its limit: back to step 2.
   - +5V missing, or at other voltages: check R10, R11, U1 and L1. −5V missing: U3 and C12.

## USB and 12 V together

4. Switch off and put the Nano in, its USB socket over the word "USB". No Loaf, limit 0.3 A. USB in, 12 V
   off: +5V reads 4.3 to 4.9 V (calculated), and +12V about 4 V, or less with the supply connected. D1 is
   blue for a second, then red: the stop line is open.
   - +5V outside 4 to 5.3 V: USB out, back to step 2. D1 dark: check D1, and that the sketch runs.
5. Oscilloscope on +5V, single shot, trigger at 5.3 V. Switch the 12 V on with USB in: the peak stays
   under 5.5 V, and +5V then reads 4.95 to 5.10 V. This once: normally the 12 V comes first. Switch the 12
   V off, wait 10 s, and repeat with the trigger halfway between the two readings of +5V: it must fire, or
   the first result proves nothing.
   - Above 5.5 V: check R10 and R11, and until then never have USB and 12 V on together.

## The front end, without an electrode

From here on: 12 V on first, then USB. Meter on A0 and J2's shell.

6. **Input shorted.** The two clips of the BNC lead together, the lead in J2: A0 reads 1.8 to 2.2 V (1.99
   V nominal, calculated with the parts' tolerances), steady within 5 mV. Write it down as **S**. The
   sketch prints 1023 × A0 / (+5V) after `A0:`, within 5 counts, with A0 and +5V as the meter reads them.
   - Below 0.1 V or above 4.5 V: check −5V, then U2, U4, R1 and R5. Right at A0 but the counts are wrong:
     the Nano's seat, or its A0.
7. **Test cell.** 10 kΩ and 1 kΩ in series across the AA cell. Clips across the 1 kΩ, the centre's clip on
   the side of the cell's plus. Measure the voltage **V** on the 1 kΩ, about 0.14 V. A0 falls: (S − A0) /
   V lies between 3.6 and 4.4. Turn RV1 until it is 3.99; clockwise raises it. Then swap the clips: A0
   rises above S, and (A0 − S) / V is 3.95 to 4.03. Then take the test cell apart, or it runs down.
   - A0 at −0.3 V: the whole cell is on J2. Outside 3.6 to 4.4: check R2 to R6 and RV1. The two ways
     differ: check −5V.
8. **Leakage, the step that finds a dirty board.** Clips together, wait for S, then pull the BNC lead out
   of J2 and keep your hands away. A0 may jump as the plug comes out. Time the walk after that. A0 walks
   off slowly, up or down: about 18 mV per second, and 90 at most (calculated from U2's input current, 10
   pA typical, 50 pA at most). After some minutes it stays near −0.3 V or near +5 V. Both are right.
   - Faster than 90 mV per second: wash and dry J2, R1, C5 and U2 again. At one end within a second: check
     C5.

## E-stop

This Slice drives nothing, so a stop has nothing to switch off here. It must read the line.

9. J1 pin 6 ("ESTOP") open: it reads 0 V, the sketch prints `D2:0`, and D1 is red. Switch off, clip the
   stop lead from the Nano's 5V pin through its 1 kΩ to J1 pin 6, and check that it touches neither pin 5,
   which is GND, nor pin 7. Never leave the 1 kΩ out. Switch on: pin 6 reads about 4.9 V, `D2:1`, and D1 is
   green. Take the clip off pin 6: `D2:0`, red.
   - Always `D2:0`: check R8, R12 and U5. Always `D2:1`: check R9 and U5. In both cases switch off and take
     the stop lead off before you go on.
10. **On a Loaf** with its e-stop wired and no other Slice in it. Switch off and take the supply wires
    off. The BNC lead in J2, clips together. Seat the Slice with the Loaf off. Loaf on, then USB: A0 is S,
    within 50 mV. Stop released: `D2:1`, green. Pressed: `D2:0`, red. Released: `D2:1`, green. Then USB out
    **first**, and the Loaf off.
    - D2 wrong only here: check the Slice's seat and the Loaf's e-stop.

## An hour in the case

11. Back on the bench supply: everything off, the supply's wires as under First power, polarity checked
    with the meter again, limit 0.3 A. Clips together, the case closed as far as the leads allow. Note A0,
    +5V and −5V at the start and after one hour. Read them with the case open, then close it. A0 has moved
    by less than 30 mV (my own limit), and nothing on the board is too hot to touch.
    - If it moved more, but by 0.4 of what −5V moved: look at U1 and U3. If not: at U2, U4 and RV1.

## Electrode

Only a combination glass electrode of at most 500 MΩ. Never an ORP, oxygen or conductivity probe: they fit
J2 and can read as a normal pH. The beakers stand on wood or plastic, with no earthed heater, stirrer or
thermocouple in them.

12. Switch off, take the BNC lead out, put the electrode in, its glass in pH 7 at 20 to 25 °C. Switch on
    and wait until A0 moves by less than 5 mV in 10 s: S ± 0.15 V (calculated for an electrode within 30
    mV of zero). Rinse, then pH 4: A0 falls by 0.63 to 0.75 V (calculated).
    - A0 stays at S in both: the electrode, its plug or its cable is shorted. A0 walks to one end: the
      electrode or its cable is open. It falls by less: an old electrode, or it was not left long enough.
13. Leave it in pH 4 and pull the USB cable out: A0 moves by less than 20 mV (my own limit). If it jumps,
    a current flows through the electrode to earth: find what earths the beaker. In both cases switch off,
    take the electrode out, rinse it, and put its cap back on with storage solution.

**A board that passes this page is still not ready for** a tank: read "Probes in one tank" in the README
first. The test sketch has no calibration and no temperature correction, and the bus lines SDA, SCL, INT
and SYNC have not been tested.

## Results

| What | Expected | Read | Date |
| --- | --- | --- | --- |
| Board number, sketch, instruments, electrode | | | |
| 3: +5V comes, reads, goes | 7.1 to 8.1 V, 4.95 to 5.10 V, 6.1 to 7.4 V | | |
| 3: −5V | −4.8 to −5.1 V | | |
| 5: peak on +5V | under 5.5 V | | |
| 6: S, input shorted | 1.8 to 2.2 V | | |
| 7: gain before and after RV1 | 3.6 to 4.4, 3.99 | | |
| 8: walk with the input open | under 90 mV/s | | |
| 11: A0 after an hour | within 30 mV | | |
| 12: pH 7, and the fall to pH 4 | S ± 0.15 V, 0.63 to 0.75 V | | |
| 9, 10 and 13: as written | yes | | |
