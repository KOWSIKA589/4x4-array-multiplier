# 4 × 4-Bit Array Multiplier

A 4-bit by 4-bit unsigned multiplier with an 8-bit product, simulated and studied in DSCH as a VLSI Design Laboratory experiment.

![Simulation](Simulation_result.gif)

## Circuit
The circuit is a 4 × 4 array of 16 identical cells. Each cell uses an AND gate to form one partial product and a full adder to add it to the incoming sum and carry.

Total: 112 gates (16 AND, 32 XOR, 64 NAND).

| Signal | Direction | Description |
|---|---|---|
| Ai3–Ai0 | Input | First 4-bit number |
| Bi3–Bi0 | Input | Second 4-bit number |
| display17–display10 | Output | 8-bit product, P7–P0 |

## Tools
- DSCH 2.6c: schematic, logic simulation and Verilog export
- Microwind 2.6a: layout view and timing simulation

## Files
| File | Description |
|---|---|
| `Multiplier_sch.sch` | DSCH schematic |
| `Mul44.v` | Verilog netlist exported from DSCH |
| `Mul44.MSK` | Microwind layout |
| `Simulation_result.gif`, `waveform.jpg` | Simulation recording and waveform |

## Waveform
![Waveform](waveform.jpg)

In this run, Ai2, Ai3, Bi2 and Bi3 are held at 0, so both inputs range from 0 to 3.

| Time (ns) | A | B | Product |
|---|---|---|---|
| 3–4 | 3 | 1 | 3 |
| 5–6 | 1 | 3 | 3 |
| 7–8 | 3 | 2 | 6 |
| 15–16 | 3 | 3 | 9 |

## How to Run
Open `Multiplier_sch.sch` in DSCH, start the simulation and change the input switches.
