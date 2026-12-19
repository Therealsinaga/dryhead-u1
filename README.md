# DryHead U1 — per-toolhead filament moisture guard for tropical makers

DryHead U1 is a per-toolhead filament moisture guard built specifically around the Snapmaker U1's four-toolhead workflow.

## The problem

In Batam, Indonesia, indoor relative humidity regularly sits at 80-90% RH, and filament left loaded quietly absorbs that moisture. This matters especially on the Snapmaker U1: in a multicolor or multi-material print, a toolhead can sit parked for long stretches while the other heads print, and the filament loaded in that idle head keeps taking up moisture the whole time. When that head is finally called, the result can be stringing, popping, a rough surface and weak layer adhesion — and the maker often blames slicer settings instead of moisture.

## What it does

- Per-material sorption model covering PLA, PETG, ABS, ASA, TPU, PA, PC and PVA, estimating how much moisture each loaded filament has taken up from ambient humidity, exposure time and idle-head time.
- A simple T0-T3 board with a clear PRINT / DRY FIRST verdict for every toolhead.
- A concrete drying plan when drying is needed, plus a projection of how much worse an idle head will get if the print continues.
- A CLI for quick checks and scripting.
- An offline HTML report you can open anywhere, with no network needed.
- An MCP-style server so AI assistants and other tools can query moisture status programmatically.
- Zero dependencies.

The test suite currently passes 17/17.

## Honest status

This is software-only today. I do not own a U1 yet, so the model has not been validated on real hardware, and the moisture estimates should be treated as approximations (about ±40%). Support would fund hardware validation against real U1 toolheads and printed test parts, calibration of the sorption model with measured data, and community testers in humid and tropical climates who can report results from real prints.

## License

MIT. Free and open source.
