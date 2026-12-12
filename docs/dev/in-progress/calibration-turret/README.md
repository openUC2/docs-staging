---
sidebar_position: 12
sidebar_label: Calibration turret
---

# Calibration turret: check the FRAME's camera

**Status (December 2026):** designed and checked in the CAD model. Not tested in a microscope yet.

The calibration turret is a small insert that stays inside the FRAME. A motor moves it between three positions: the
microscope works as usual, the camera sees nothing, or the camera sees a weak, steady light. With the last two you can
calibrate the camera at any time, without taking anything apart.

![The calibration turret with its lid lifted](./img/hero.webp)

Want to build one? Go to [Build the calibration turret](./build.md).

## At a glance

| what | value |
| --- | --- |
| Place in the FRAME | under the stage, where the [focus-lock module](../../../usage/pro/frame/addons/focus-lock/README.md) would sit |
| Fits | FRAME [revision FR110](../../../usage/pro/frame/reference/hardware-id10-id20/README.md#what-differs-inside-the-range), checked with the CAD model of unit 10 |
| Positions | open, dark, beta light |
| Opening for the light | 21 mm wide |
| Beta light | a sealed vial with tritium, 2 × 6 mm |
| Motor | a small gear motor; it holds its position without power |
| Housing | four parts printed in black resin |
| Size | 178 × 78 × 29 mm |

## What it is for

A camera does not tell you how much light it has seen. It gives you numbers, called counts. Three values connect the two:

| value | what it tells you | measured with |
| --- | --- | --- |
| Offset | the number the camera shows without any light | dark position |
| Read noise | how much this number changes from picture to picture | dark position |
| Gain | how many electrons one count stands for (one electron is one detected photon) | dark position and beta light |

With these values you can convert every picture: **electrons = (counts − offset) × gain**. Then you can compare pictures
from different cameras, settings or days.

## The three positions

![The paddle in its three positions, seen from above without the lid](./img/positions.webp)

The motor swings the paddle. In *open* and *dark* it runs against a fixed stop. These two positions are always exact, and
they need no sensor. *Beta light* is 24° away from the dark stop. The motor gets there by time, and it may be off by up to 6°.

The beta light shines only when you want it. In the other two positions it lies above the closed floor of the housing.

We checked this in the CAD model with straight rays:

- *Dark*: no ray gets through.
- *Open* and *dark*: of 400,000 rays from the vial, none leaves the turret.
- *Beta light*: all rays that leave the turret go down, towards the camera.

## The beta light

![Section through the turret in the beta light position](./img/section.webp)

The beta light is a small glass vial filled with tritium, a radioactive gas. It glows on its own, without any power. It fades
slowly, by about 5 to 8 % per year.

The vial lies in a small holder, the cartridge. The cartridge is closed on top, so no light gets to the sample. At the bottom
the light leaves through two narrow slits.

### Why two slits?

To find the gain, you need many different brightness levels. Without the slits there would be only one: the light would fill
the whole picture evenly.

![Left: why the slits make a ramp, not to scale. Right: the calculated picture](./img/ramp.webp)

The lower slit is shifted by 0.4 mm. It hides more of the vial from one side of the camera than from the other. So the picture
gets a smooth ramp from dark to bright.

The light is very weak. We expect about 0.6 to 4 electrons per second in the brightest pixels, with the HIK camera and a 180 mm
tube lens.

## Where it sits

![The turret slides into the FRAME from the left. The lower cover is left out](./img/frame.webp)

Seen from the front, the turret slides in from the left, onto the plate under the stage. There it lies between the objective
and the tube lens. One screw holds it.

- To install it, you first have to unscrew the lower cover of the FRAME.
- The turret takes the place of the focus-lock module. Only one of them fits.
- It does not fit the next revision of the FRAME (FR120). There, a light tube is in the way.

## How the motor moves it

The electronics are not built yet. The plan:

| to get to | the motor |
| --- | --- |
| Open | runs to the open stop, for a little longer than needed |
| Dark | runs to the dark stop, for a little longer than needed |
| Beta light | goes to dark first, then runs back until the paddle has turned by 24° |

Running against a stop resets the position every time. The motor driver has to limit the current, so that the motor survives
this.

A slow motor makes it easier to hit *beta light*. At 30 turns per minute the time may be off by 33 ms, at 100 turns per minute
by only 10 ms.

The motor will be connected to the CAN bus of the FRAME, like the other motors.

## Calibrate a camera

ImSwitch can already do the calculation: open *FRAME Settings* and choose the tab *Read Noise Calibration*. ImSwitch cannot
move the turret yet, so for now you have to power its motor yourself.

1. Switch off all lights of the FRAME.
2. *Setup*: choose the camera. Keep 20 bright and 20 dark frames.
3. *Bright frames*: move the turret to *beta light*. Set a long exposure time (1 s) and a high gain, and take the pictures.
4. *Dark frames*: move the turret to *dark* and take the pictures with the same settings.
5. *Compute*: ImSwitch shows the gain, the read noise and the offset.
6. Move the turret back to *open*.

The values belong to one gain setting of the camera. Repeat the calibration for every gain you use.

How does it work without knowing how bright the vial is? Light arrives in single photons. So a pixel that gets more light also
changes more from picture to picture. ImSwitch compares the two. The method is described in
[McFadden et al. 2022](https://doi.org/10.1098/rsta.2021.0130).

## Why it looks like this

| choice | reason |
| --- | --- |
| Paddle instead of a wheel | a wheel with three holes is too wide for this place |
| Stops at *open* and *dark* | a stop is exact, without any sensor |
| Two slits instead of a lens | a lens would not make this light brighter, and it would give no ramp |
| Motor with a worm gear | the paddle stays where it is when the power is off |

## Next steps

- [ ] Make three holes in the body deeper ([details](./build.md#before-you-print)).
- [ ] Try how the lower cover of the FRAME comes off, and test the turret in a microscope.
- [ ] Find a way out for the cable: the lower cover has no hole on this side.
- [ ] Choose the motor and its driver, and add the turret to ImSwitch.
- [ ] Measure how bright the beta light is, and whether the ramp is right.
- [ ] Check whether the black resin also blocks infrared light.
- [ ] Design a version for the FR120.

## Files

The CAD files, print files and design notes are in the private repository `openuc2-frame-opm`, in the folder
`calibration_turret` (assembly `ASS - 9453 - CALTUR`). The pictures on these two pages come from the same CAD model.

The idea to calibrate cameras with a beta light comes from the paper above. Its authors share their own design:
[betalight-calibration](https://github.com/mcfaddendavid/betalight-calibration).
