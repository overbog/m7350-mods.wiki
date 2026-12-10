# Disassembly of the M7350(EU) v5.2

This is a photographic record of a partial teardown on 7 November 2026.
The intermediate steps below marked **Open** lack a verified procedure
for this revision.

## Rear cover and battery

**Confirmed on device.** A photo shows the battery compartment exposed
and the battery absent. The inner housing still covers most of the PCB.
A separate recovery observation confirmed that the battery can be
removed and the unit powered on again.

**Safety.** Shut the unit down and disconnect USB and the battery before
working on the enclosure or PCB. USB can supply power with the battery
removed. Keep metal tools away from battery terminals and use a grounded
ESD work surface. Stop if the battery is swollen, hot or damaged.

**Open.** Which edge or notch released the battery cover? In which
direction did the battery lift? Were the SIM and microSD removed first?

## Opening the main housing

**Open.** The photo sequence jumps from the battery compartment to the
exposed PCB. It does not show fastener count or length, hidden fasteners,
the first clip to release or the direction the housing separates.
Which screws and clips were released, with what tool and in what order?
Stop if an edge resists. Force can break a clip, bend the PCB or damage
the display.

## Board and connectors

**Confirmed on device.** Photographs show both PCB faces, an attached
display on the display side, and miniature RF connectors on the other
face. These views establish the layout after exposure.

| Component side | Display side |
| --- | --- |
| ![Component side, identifiers covered](images/board-component-side.jpg) | ![Display side, identifiers covered](images/board-display-side.jpg) |

**Open.** The pictures do not establish which PCB edge lifted first,
how the board was held in the frame, or whether a display flex, antenna
lead or button assembly was disconnected. Which connections stayed
attached? If any were released, which latch or connector type was present?

**Safety.** Do not pull on a flex cable or coax lead. Stop before lifting
a board if an attached cable or assembly cannot be identified and
supported.

## Shields

**Confirmed on device.** Component-side shield covers were removed for
visual inspection. The photographs show frames still in place around the
RF, SoC and memory regions. See [[Board and Test Pads|Board-and-Test-Pads]]
for the pad views.

**Open.** The photographs do not show whether the covers unclipped or
required other work, or how they were refitted. Which covers came off
and how? Leave the frames and covers in place unless their retention
and removal method are established for the specimen.

## Reassembly

**Open.** This teardown record does not show the board being refitted,
the order of covers or fasteners, or a functional check after reassembly.
Which pieces, insulating layers, cables and shields were refitted first?
Was normal startup verified after closing the unit?

**Safety.** Keep USB and the battery disconnected while checking
connector seating, insulation and trapped cables. Check that the housing
closes without pressure on the display or controls before restoring power.
