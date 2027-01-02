# Power Bank Assembly Line Simulation (JaamSim)

A discrete-event simulation of a power bank assembly line, built in [JaamSim](https://jaamsim.com/) (free and open source).

## Model

- **9 suppliers** (Bengaluru, Delhi, Gurugram, Pune, Mumbai) deliver 9 component types: battery, casing, charging cable, LED, wire, input and output ports, protection circuit and power-management board. Each has its own arrival interval (2–20 min).
- **8 workstations** with service times: power-control unit (3.5 min), PCB assembly (5 min), terminal soldering (5 min), battery-to-PCB (1.5 min), DC power testing (3 min), housing (5 min), final test (10 min) and packaging (1.5 min).
- **5 assembly (combine) points** where sub-assemblies meet, 20 buffer queues, and a conveyor to shipping.

## Results

Counted over 200 simulated hours, after a 20-hour warm-up.

| Result | Value |
|--------|-------|
| Output | 3 power banks per hour |
| What limits the output | Charging cables: one arrives every 20 minutes, and each power bank needs one |
| Utilisation of final test, the slowest station | 83% |
| Stations busy all the time | Power-control unit and terminal soldering, but they only build up stock |

Receiving cables every 10 minutes instead would raise the output to 5 per hour. The LED and port suppliers, at one delivery every 12 minutes, would then be the limit.

## Run the model

1. Open `model/power_bank_assembly_line.cfg` in JaamSim.
2. Select `Simulation` in the Object Selector. In the Input Editor, set `RunDuration`, for example `200 h`. The default is one year.
3. Switch off **Real Time** in the toolbar so the run finishes quickly, then press Run.
4. When the run ends, select `shipping` and read `NumberAdded` in the Output Viewer. Divide it by the simulated hours to get the output per hour.
5. Select each of the 8 workstations and read `Utilisation`. The highest value marks the busiest station. Multiply it by 100 to get a percentage.
6. Select the queues and read `QueueLengthAverage`. Start at `shipping` and work back along the line to the first station or assembly point where parts pile up. If it is a station that is busy all the time, that station is the limit. If it is waiting for another part, the supply of that part is the limit.

**Skills:** discrete-event simulation · production line design · bottleneck and buffer analysis
