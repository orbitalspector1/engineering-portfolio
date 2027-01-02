# Trust the Mesh

**Personal study** · Dec 2026 – Jan 2027 · Full files and working: [trust-the-mesh](https://github.com/orbitalspector1/trust-the-mesh)

Two small studies that ask the same question: does the simulation match? Each one compares a hand calculation, a simulation and published measurements, then explains the difference. Other researchers did the measurements.

## Vibrating plates

- 3D-printed plates, clamped at one end, modelled in FreeCAD and simulated in CalculiX.
- The simulated frequencies are 5 to 12% below the test for all three plastic plates.
- Part of the gap probably comes from the plastic, which seems stiffer when it vibrates than in a slow pull test.

![First bending and first twisting shape of each plate](images/plate-first-shapes.png)

## Heat sink airflow

- Forced air through a heat sink with 15 fins, simulated in OpenFOAM.
- The simulation is within 6% of all 17 measured points and within 2% of the hand calculation.

![Heat sink comparison](images/heat-sink-comparison.png)

Sources and limits are listed in the [full repo](https://github.com/orbitalspector1/trust-the-mesh).

**Tools:** FreeCAD, Gmsh, CalculiX, OpenFOAM, Python, GNU Octave · **Skills:** FEA, CFD, mesh checks, hand calculation, comparison with test data
