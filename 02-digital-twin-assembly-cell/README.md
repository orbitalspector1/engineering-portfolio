# Digital Twin of a Laser-Engraving Assembly Cell

**BITS Pilani WILP, SMCC Lab** · Aug 2026 – present

> Model code and machine data are kept internal; this page describes the project.

## The cell

A five-station lab cell. A magazine feeds wooden blocks onto 3 conveyors, pneumatic cylinders transfer them, a platform lifts each block for laser engraving, and the block is ejected to a bin. It runs on a Siemens S7 PLC with Janatics pneumatics and a SCADA PC.

## What I did

- Wrote the 42-step operating sequence that the model reproduces, covering two routes (engrave and bypass).
- Measured the cell: conveyor lengths, all 10 proximity-sensor positions, workpiece size and mass, and platform travel. Documented cylinder and valve nameplates and converted vendor CAD to STEP.
- Extracted the machine-history database from the SCADA PC and measured operator dwell (n = 7, mean 14.0 s, range 6–29 s).
- Made the scope decisions: fidelity to the real machine over runtime, and Siemens NX MCD as the final twin platform. Specified operator-in-the-loop input (engrave/skip, then "engraving done").
- Built a MATLAB/Simulink/Stateflow physics model: 11 pneumatic actuators on 13 solenoid coils, 3 conveyors, contact, and a 44-state PLC sequencer.
- Carried the model into Siemens NX Mechatronics Concept Designer, linking 373 parameters and 27 PLC signals (via NX Open).

## Results

- **Cycle time within 0.3%** of the real 60.2 s cycle.
- **Validated segment by segment:** every segment within ±0.3 s of the real cell on all 39 recorded cycles.
- **Live digital shadow:** run over OPC UA, the NX MCD twin tracked real cycles as they happened and exposed sensor and PLC faults.
- Cycle time modelled as a distribution with a Monte Carlo operator model, not a constant.
- A sensitivity sweep showed only 4 of 78 unmeasured parameters moved cycle time by more than 1%, which set the measurement priorities.
- All 373 parameters tagged by source (measured, vendor, assumed).

**Tools:** MATLAB, Simulink, Stateflow, Simulink Test, Python, SQLite, Git, Siemens TIA Portal (read-only), OPC UA, Siemens NX MCD, NX Open
