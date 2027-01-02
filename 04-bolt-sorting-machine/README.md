# Bolt Sorting Machine (Vibration Mechanism)

**Design of Machine Elements course project, BITS Pilani** · Team of 8 · My role: **built the complete CAD assembly and simulated its operation** · Aug – Nov 2024

![Isometric view](images/isometric.png)

## Problem

Sorting mixed bolts by hand is slow and error-prone. This machine sorts them by size with a vibrating, declining ramp.

## How it works

Bolts are fed at the top of a ramp inclined at 5°. A vibration motor shakes the ramp so bolts move down. The gap between the two plates widens linearly from 21 mm to 36 mm, so each bolt drops through when the gap matches its size. The collecting boxes sort bolts into six size classes: below M16, M16, M18, M20, M22, and above M22.

| Front | Side |
|---|---|
| ![Front](images/front.png) | ![Side](images/side.png) |

## Engineering highlights (from the [design report](docs/design-report.pdf))

- **Friction check:** static friction coefficient 0.74 vs 0.08 needed, so bolts stay put until vibration is applied.
- **Vibration:** 50 Hz at 0.5 mm amplitude gives 49.3 m/s² peak acceleration, and a peak force of about 337 N on the plate, bolts and motor.
- **Structure:** force and moment balance on the support columns; compressive stress check on 25.4 mm square hollow beams.
- **Spring design:** music wire (A228) springs sized by Shigley's method with a 1.5 safety factor, comparing wire diameters on cost.

![Free body diagram](images/free-body-diagram.png)

## Files

- `cad/` — SolidWorks parts, assembly and drawing (`DME Assembly.SLDASM`)
- `docs/design-report.pdf` — full calculations
- `media/` — screen recordings of the CAD model
- `images/drawing.png` — drawing sheet

**Tools:** SolidWorks · **Skills:** machine design, mechanism design, spring design, team CAD ownership
