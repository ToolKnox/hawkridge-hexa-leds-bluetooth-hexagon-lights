# HEXA LEDs - Bluetooth Hexagon Wall and Ceiling Lights

![A lit HEXA LEDs pattern: glowing white hexagon outlines on a wall](images/cover.jpg)

Glowing hexagon lights you design yourself. Each Y-shaped printed support carries 18 addressable LEDs under a clip-on white diffuser, and the supports glue together with small tenons into any pattern you like: one hexagon, a honeycomb across a wall, or a shape that turns the corner onto the ceiling. An Arduino Nano Every with an HC-06 Bluetooth module runs nine patterns (solid, fire, rainbow, beats, dots, hexa, hexa+, split and noise) that you control from an Android app, with sliders for colour, saturation, speed and brightness. It runs from a plug-in 5 V adapter and hangs with foam tape.

Remix of [HEXA LEDs - Bluetooth Controlled Glowing Hexagons](https://www.instructables.com/HEXA-LEDs-Bluetooth-Controlled-Glowing-Hexagons/) by Etienne Leroy (etiennemure), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository: the two sketches `HexaTestCode.ino` and `HEXA_LEDS.ino` and the Android app `HEXA_LEDS.apk` in `source/upstream/files/`, the author's photos (including the blank pattern sheet) in `source/upstream/images/`, and the 9 print files in `print-files/`.

Modular hexagon lights for a wall, a ceiling or both. Every printed Y-shaped support carries 18 WS2812B LEDs under a
clip-on white diffuser. Supports join with small printed tenons, so you can build one hexagon or a whole honeycomb and
even turn a corner onto the ceiling. An Arduino Nano Every with an HC-06 Bluetooth module drives the LEDs, and an Android
app picks one of nine patterns (solid, fire, rainbow, beats, dots, hexa, hexa+, split, noise) and sets colour,
saturation, speed and brightness.

Design: HEXA LEDs - Bluetooth Controlled Glowing Hexagons by Etienne Leroy, CC BY-NC-SA 4.0 —
https://www.instructables.com/HEXA-LEDs-Bluetooth-Controlled-Glowing-Hexagons/ . This guide and parts list were written by
Hawkridge; the print files and sketches are unchanged (you edit a few numbers in the sketch for your own pattern, and
this guide adds one power-limit line). This remix has not been built and tested by Hawkridge yet.

### Power: read this before you plan the size

The original build has 342 LEDs on a 5 V 20 A open-frame supply. This remix uses a plug-in 5 V 4 A adapter and needs no
mains wiring. Each WS2812B LED can draw up to 60 mA at full white, so:

- The power-limit line in step 6 keeps the total current under **1700 mA** (1.7 A). That suits patterns of up to
  **72 LEDs** (4 supports at 18 LEDs each, one hexagon outline) at full brightness in coloured and animated patterns;
  full white at full brightness is dimmed by the limit.
- Bigger patterns still run safely with the same line, only dimmer overall. For a big wall at full brightness, build it as
  two or more sections, each with its own controller, its own adapter and its own DC jack.
- The DC jack sets the limit, not the adapter: neither jack listing prints a current rating, so this guide treats the
  jack as a 2 A part and keeps the limit at 85 % of that. A bigger adapter does not give more light: keep the line at
  1700 mA with any adapter.
- There is no power switch in this remix: the small slide switch of the original would carry the whole LED current,
  which is far above its rating. Switch the lights off with the OFF button in the app, or unplug the adapter (a switched
  power strip works too).

### What you need

The Bill of Material lists every part with a link. In short:

- An Arduino Nano Every (ATmega4809) with headers. It has to be the Every: the sketch talks to the Bluetooth module on
  the second serial port (`Serial1`), which the classic Nano does not have.
- An HC-06 Bluetooth serial module (4 pins: VCC, GND, TXD, RXD).
- WS2812B LED strip, 60 LEDs per metre, 10 mm wide, 5 V. One 5 m reel has 300 LEDs.
- A 5 V 4 A plug-in adapter with a 5.5 x 2.1 mm plug and a panel-mount DC jack with nut for it (5.5 x 2.1 mm, 8 mm
  thread).
- A 1000 uF 16 V (or higher) electrolytic capacitor, resistors (1 kOhm, 2 kOhm, 330 Ohm), a half-size solderable
  breadboard PCB, a female header strip, 4-core 22 AWG cable, 22 AWG solid hookup wire and heat shrink tubing.
- White PLA (about 2 kg for 19 supports), super glue (cyanoacrylate) and 19 mm double-sided foam tape.
- Tools: a 3D printer, a soldering iron, side cutters, sandpaper, a hot glue gun, a multimeter, an Android phone, and a
  computer with the Arduino IDE.

### 1. Plan your pattern and count the parts

Draw your pattern from Y-shaped branches first; the article's blank pattern sheet is in the GitHub repository
(`source/upstream/images/step01-00-FYO0GSFLELEJ1FU.jpg`). One full hexagon outline takes 72 LEDs. Then count:

- One **support**, one **diffuser** and 18 LEDs per Y piece. The two supports that meet at a wall-to-ceiling corner get a
  **corner diffuser** instead, and the corner itself gets one **corner piece**.
- One **tenon** per joint between two supports.
- One **start cap** where the cable enters the first support, and one **end cap** on every open branch end.
- One **housing** and one **lid** for the electronics.

The upstream example (9 supports on the wall, 10 on the ceiling) used 19 supports, 19 tenons, 17 diffusers, 2 corner
diffusers, 1 corner piece, 1 start cap, 16 end caps, the housing and the lid.

### 2. Print the parts

Print everything in the same white PLA, from one batch if you can, so all diffusers glow the same. The diffuser walls are
1 mm thick on purpose: thin enough to let light through, flexible enough to clip on.

- Layer height 0.2 mm, infill 10 %, smooth build plate.
- Supports needed for: diffuser, support, corner diffuser, corner piece, housing and lid.
- Print the diffusers, corner diffusers and the lid upside down.
- Times on the upstream printer: about 2 h per support, 3 h per diffuser, 5 h for housing and lid, 30 min for the corner
  piece and a few minutes for each cap or tenon. A support and a diffuser are about 188 mm wide, so most beds fit one
  part at a time.

### 3. Glue the supports together

1. Sand the ends of the supports so they sit flat against each other; lightly sand the three ends of each diffuser too.
2. Put a drop of super glue in the holes of two supports, push a tenon in between and hold for a minute. Use a straight
   edge to keep them in line. Work on a big table, or build a large pattern in two or three sections.
3. Glue the start cap onto the first support.
4. For a wall-plus-ceiling pattern, glue the corner piece onto one of the two halves only; the other half meets it on the
   wall at the end.

### 4. Cut, place and connect the LED strip

1. Cut the strip on the copper pads, right through the middle of each pad. The upstream pattern uses:
   - 5 LEDs on the first strip (one LED less, to leave room for the cable joint),
   - 6 LEDs on each dead-end branch,
   - 12 LEDs on each run that joins two supports,
   - 7 LEDs on the strip next to the corner piece (one extra LED fills the corner).
2. Tin the copper pads at both ends of each piece before you stick it down, so you do not melt the PLA later.
3. Check that pieces do not overlap in the middle of a support, then peel the backing and stick them on. Every strip has
   arrows: data must always run from **DOut** of one piece to **DIn** of the next, all the way along your pattern.
   Branch ends run inwards in the upstream build.
4. Draw the data path on your pattern sketch and write the number of the first and last LED of each piece. The first LED
   is number 0. You need these numbers for the sketch in step 6.
5. Solder short tinned wires between the pieces: +5V to +5V, GND to GND, and DOut to DIn. Use longer wires to bring the
   data line back from the dead-end branches. If a wire is too thick for the small channel in the support, widen the
   channel with a small flat screwdriver.

### 5. The controller board

Wiring (the article's breadboard diagram, plus three resistors added by this guide). The LED current goes straight from
the DC jack into the cable at two solder joints; only the Nano and the HC-06 take their small current from the board.

| From | To | Note |
|---|---|---|
| DC jack centre (+) | cable +5 V conductor and capacitor + | + joint, carries the LED current |
| DC jack sleeve (-) | cable GND conductor and capacitor - | - joint (stripe side), LED current |
| Nano Every 5V | + joint | short wire |
| Nano Every GND | - joint | short wire |
| HC-06 VCC / GND | Nano Every 5V / GND | |
| HC-06 TXD | Nano Every RX (D0) | |
| Nano Every TX (D1) | 1 kOhm, then HC-06 RXD | divider top |
| HC-06 RXD | 2 kOhm to GND | divider bottom, 5 V to 3.3 V |
| Nano Every D3 | 330 Ohm, then cable data conductor | LED data |
| Cable second +5 V conductor | + joint | second feed, see step 7 |

The cable has four conductors, and their colours depend on the cable you buy (the Amazon cable in the Bill of Material
is red, black, white and yellow). Use red for +5 V and black for GND if your cable has them, one of the other two for
data and the last one as the second +5 V feed. Write down which colour does what.

The HC-06 input is a 3.3 V pin; the 1 kOhm / 2 kOhm divider brings the Nano's 5 V signal down to about 3.3 V. The
330 Ohm resistor on the data line protects the first LED.

1. Solder the Nano Every, the capacitor and the resistors onto the breadboard PCB. Put the HC-06 in a 4-pin female header
   socket so you can unplug it.
2. Fit the DC jack in the 8.2 mm hole of the housing and tighten its nut. Both jack listings in the Bill of Material
   have an 8 mm (M8) thread, which fits this hole; if it binds, ease the hole with a round file. Do not use a DC-022 or
   DC-099 jack: those need an 11 to 12 mm hole. Solder a short 22 AWG wire to the centre (+) lug and one to the sleeve
   (-) lug; find them with the multimeter's continuity test and a plug. The third lug is a switch contact; leave it
   free. The rectangular switch slot in the housing is not used in this remix (see the power section); leave it open or
   cover it with tape.
3. Pass the 4-core cable through the 5.2 mm hole of the housing (drill it out a little if your cable is thicker). Upstream
   used 75 cm between the housing and the first support; cut yours to suit. Make the two power joints from the table:
   twist the jack's + wire, the cable's +5 V conductor and its second +5 V conductor together and solder them to the
   capacitor's + leg, then run a short wire from that joint to the Nano Every 5V pin. Do the same on the GND side with
   the capacitor's - leg (stripe side) and the Nano Every GND pin. Solder the data conductor to the 330 Ohm resistor.
4. At the start cap, solder the cable to the first strip: +5 V conductor to +5V, GND conductor to GND, data conductor to
   DIn. Insulate the end of the second +5 V conductor with heat shrink until you need it (step 7). Slide heat shrink over
   each wire before you solder. Secure the cable with hot glue inside the housing and inside the start cap.
5. Put hot glue under the board and press it into the housing with the Nano's USB socket at the 12 x 7 mm opening.

Before any power: check with the multimeter that the + joint is not shorted to the - joint, and that the capacitor's
stripe faces GND.

### 6. Upload the sketches

1. Install the Arduino IDE (2.x). In Boards Manager install **Arduino megaAVR Boards** (for the Nano Every) and select
   **Arduino Nano Every**. In Library Manager install **FastLED**.
2. Unplug the adapter before you connect USB, and keep it unplugged while USB is connected.
3. Open `HexaTestCode.ino` from the GitHub repository (`source/upstream/files/`). Set `NUM_LEDS` to the number of LEDs in
   your pattern (and `LED_PIN` if you did not use D3). Add this line directly below the `FastLED.addLeds` line:
   `FastLED.setMaxPowerInVoltsAndMilliamps(5, 1700);`
4. Upload. Disconnect USB, then plug the adapter in: the LEDs light red one by one from the first to the last. If they
   stop part way, check the DOut-to-DIn joint at that point.
5. Open `HEXA_LEDS.ino` and edit:
   - `NUM_LEDS`: the number of LEDs in your pattern.
   - `LED_PIN`: 3, unless you wired another pin.
   - `endwall`: the number of the last LED on the wall part (the app can colour the wall and ceiling differently). For a
     single-wall pattern, choose the LED where you want that colour split.
   - `int hexa[...]`: set the size to the number of LEDs that form complete hexagons (72 per hexagon) and list their
     numbers from your sketch. The Hexa and Hexa+ patterns use this list.
6. Add the same power-limit line below `FastLED.addLeds` in `setup()`:
   `FastLED.setMaxPowerInVoltsAndMilliamps(5, 1700);`
7. Upload, disconnect USB and plug the adapter in. All LEDs fade up in orange.

The HC-06 sits on the Nano Every's second serial port, so it can stay plugged in during uploads. (The article says to
unplug it; that is needed on the classic Nano, where the module shares the USB serial pins.)

### 7. More than 150 LEDs

Long strips lose voltage along their length, and the far end turns yellow or dim. Above 150 LEDs, solder the second
+5 V conductor of the cable to the +5V pad of the strip near LED 150 (on a wall-plus-ceiling pattern, at the ceiling
joint). Keep the power limit line at 1700 mA with the 4 A adapter, whatever the LED count.

### 8. The Android app

1. Download `HEXA_LEDS.apk` from the GitHub repository (`source/upstream/files/`). It was built in 2023 with MIT App
   Inventor and is not in an app store, so Android asks you to allow installing apps from this source; recent Android
   versions may show extra warnings. There is no iPhone version.
2. Pair the phone with the module in the Bluetooth settings: it is called **HC-06**, PIN **1234** or **0000**.
3. Open the app, tap **BT CONNECT** and pick HC-06. Choose a pattern and use the sliders and palette buttons.

How it talks to the Nano: the app sends 7 bytes: a start byte 255, the pattern number (0 to 11), four slider positions
(0 to 254) and the palette (1 to 3). Slider 4 is the brightness. This lets you write your own app or patterns later.

### 9. Mount it

1. Put pieces of double-sided foam tape on the back of each support, 3 to 4 cm per branch. Test the tape on your wall or
   ceiling paint first, and use more on the ceiling.
2. Stick up the half with the corner piece first, then the other half, with a helper and a level.
3. For a wall-plus-ceiling pattern, make the last joint at the corner: +5V to +5V, GND to GND, DOut of the wall to DIn of
   the ceiling. Above 150 LEDs, the second +5 V conductor goes to this ceiling +5V pad.
4. Stick the housing to the wall with foam tape.
5. Clip on the diffusers (corner diffusers on the two supports at the corner piece), sanding an end lightly if one does not
   sit flat. Fit the end caps; a drop of glue holds a loose one.

### Troubleshooting

- **No LEDs at all:** check the adapter and the jack polarity (centre +). Check that the data
  conductor goes to DIn of the first strip, not DOut.
- **LEDs stop at one point:** a bad joint or a reversed strip piece (arrow pointing the wrong way) just after the last lit
  LED.
- **Random colours or flicker:** check the GND joint between the board and the strip, and that the 330 Ohm resistor is in
  the data line.
- **Far end dim or yellow:** add the second +5 V feed (step 7).
- **App connects but nothing changes:** the Nano Every must run `HEXA_LEDS.ino`, the HC-06 TXD must go to RX (D0), and the
  divider output to RXD. HC-06 modules use 9600 baud by default, as the sketch does.
- **Upload fails with "Serial1 was not declared":** the board is set to the classic Nano. Select Arduino Nano Every.
- **Sketch too big or crashes with many LEDs:** you are on a classic Nano; use the Nano Every (6 KB RAM).
- **DC jack or adapter gets warm, or the lights reset:** the power-limit line is missing or set above 1700 mA. Add it
  with 1700 and upload again.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-hexa-leds-bluetooth-hexagon-lights/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=hexa-leds-bluetooth-hexagon-lights)
- [Bill of Material (PDF)](docs/HEXA%20LEDs%20-%20Bluetooth%20Hexagon%20Wall%20and%20Ceiling%20Lights%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/HEXA%20LEDs%20-%20Bluetooth%20Hexagon%20Wall%20and%20Ceiling%20Lights%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 9 print files (STL): support, tenon, diffuser, corner diffuser, corner piece, start cap, end cap, electronics housing and lid, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2023-03-01`): the STL files, both sketches and the Android app `HEXA_LEDS.apk` in `files/` (the intro copies in `files/_intro/`), and the author's photos in `images/`. Unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Etienne Leroy (etiennemure), HEXA LEDs - Bluetooth Controlled Glowing Hexagons - https://www.instructables.com/HEXA-LEDs-Bluetooth-Controlled-Glowing-Hexagons/ (Instructable `Instructable, published 2023-03-01`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, sketches, app and photos were published by Etienne Leroy (etiennemure) under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The Fire pattern credits Mark Kriegsman (FastLED example code). The FastLED library is installed from the Arduino Library Manager and is not included.

Changes in this repository: a new build guide (power planning with a 1700 mA FastLED power limit, pattern planning, printing, gluing, strip wiring, a controller board with a 3.3 V divider for the Bluetooth module, uploading, the Android app, mounting, troubleshooting) and a Bill of Material with current US-available parts: a Nano Every, a plug-in 5 V adapter and an 8 mm-thread DC jack that fits the housing hole. Print files, sketches and app unchanged.
