# Design and Analysis of a 1 GHz Current-Starved Ring VCO in 90 nm CMOS

A voltage-controlled oscillator (VCO) makes a clock whose frequency is set by a control voltage. It is one of the main blocks of a PLL, the circuit that generates clocks inside a chip.

This project designs a **1 GHz current-starved ring VCO** in gpdk090 at 1.2 V, from specification to post-layout simulation, in Cadence Virtuoso.

## Main results

All values are after layout, with extracted wire resistance and capacitance.

| Quantity | Target | Result |
|---|---|---|
| Tuning range, `vctrl` 0.4 to 0.9 V | Includes 1 GHz | **0.40 to 2.59 GHz** |
| Reaches 1 GHz over PVT | All 45 points | **45 of 45** |
| Power at 1 GHz | < 500 µW | **202 µW**, worst point 275 µW |
| Phase noise at 1 MHz offset | < -85 dBc/Hz | **-86.7 dBc/Hz** |
| DRC and LVS | Clean | **No errors, match** |

**Main limitation:** the gain (Kvco) changes from about 1 to 9 GHz/V over process, voltage and temperature. See [section 9](#9-conclusion).

## 1. Specification

| Quantity | Target | Why it matters |
|---|---|---|
| Supply | 1.2 V | Standard for this process |
| Centre frequency | 1 GHz | A common PLL clock speed |
| Tuning | 1 GHz reachable at all 45 PVT points | Otherwise a PLL could not lock |
| Power at 1 GHz | < 500 µW | Low power |
| Phase noise at 1 MHz offset | < -85 dBc/Hz | Sets how steady the clock is |

## 2. Calculations

The full derivation is in [docs/02_equations.md](docs/02_equations.md).

```
Delay per stage    = 1 / (2 × 5 × 1 GHz)             = 100 ps
Load per stage     = about 10 fF (gates, overlap and drains)
Current for 1 GHz  = 5 × 10.2 fF × 1.2 V × 1 GHz     = 61 µA
NMOS current       = 60 µA for W/L = 1 µm / 200 nm at 0.5 V gate voltage
Limiter width      = 61 µA / (60 µA per µm)          = 1 µm, and 2 µm for the PMOS
```

| Transistors | W / L | Copies |
|---|---|---|
| Inverter NMOS / PMOS | 1 µm / 100 nm, 2 µm / 100 nm | 5 each |
| Current limiter NMOS / PMOS | 1 µm / 200 nm, 2 µm / 200 nm | 5 each |
| Bias NMOS / PMOS | 1 µm / 200 nm, 2 µm / 200 nm | 1 each |

## 3. Schematic and how it works

![Schematic](img/schematic/schematic.png)

Five inverters are connected in a ring. An odd number of inversions can never settle, so the ring oscillates. Each inverter gets its current through two limiter transistors. A higher `vctrl` allows more current, so each stage switches faster and the frequency rises.

| Transistors | Job |
|---|---|
| PM0 to PM4, NM0 to NM4 | Ring inverters |
| PM5 to PM9, NM5 to NM9 | Current limiters |
| NM10, PM10 | Bias: turn `vctrl` into a current and copy it to the PMOS limiters |

## 4. Tuning curve

![Tuning curve](img/simulation/tuning_curve.svg)

| Typical corner | Before layout | After layout |
|---|---|---|
| Frequency at 0.5 V | 0.973 GHz | 0.832 GHz |
| `vctrl` for 1 GHz | 0.504 V | 0.533 V |
| Kvco near 1 GHz | 5.8 GHz/V | 5.1 GHz/V |
| Power at 1 GHz | 180 µW | 202 µW |

The wires add capacitance, which slows the ring by 13 to 16%. A slightly higher `vctrl` recovers it.

## 5. Process, voltage and temperature

The curve was repeated at 45 points: 5 process corners, 3 supplies (1.08, 1.2, 1.32 V) and 3 temperatures (-40, 27, 125 °C).

| Over 45 points | Before layout | After layout |
|---|---|---|
| Points that reach 1 GHz | 45 | **45** |
| `vctrl` for 1 GHz | 0.404 to 0.728 V | 0.420 to 0.812 V |
| Highest power at 1 GHz | 250 µW | 275 µW |
| Slowest point at 0.9 V | 1.29 GHz | 1.09 GHz |
| Fastest point at 0.4 V | 0.957 GHz | 0.819 GHz |

The slowest point after layout is SS, 1.08 V, 125 °C. It passes with 9% to spare.

## 6. Mismatch

A 200-sample Monte Carlo simulation before layout, with `vctrl` fixed at 0.504 V, gives a mean of 996 MHz and σ = 41.3 MHz (4.1%). A PLL can correct this: a 3σ error needs only about 20 mV of `vctrl`.

![Monte Carlo](img/simulation/monte_carlo.png)

## 7. Layout, DRC and LVS

![Layout](img/layout/layout.png)

The size is 12.54 × 8.67 µm, about 109 µm². The five stages are identical and equally spaced. Each limiter shares its drain with the inverter next to it, which keeps the capacitance low. The feedback wire from stage 5 to stage 1 uses metal 2.

| Check | Question it answers | Result |
|---|---|---|
| DRC | Does the layout follow the manufacturing rules? | **No errors** |
| LVS | Is the layout the same circuit as the schematic? | **Match** |

![LVS result](img/verification/lvs_match.png)

## 8. Phase noise after layout

![Phase noise after layout](img/post_layout/phase_noise_post_layout.png)

At 1 GHz (`vctrl` = 0.533 V) the phase noise is **-86.7 dBc/Hz** at 1 MHz offset. Before layout it was -86.0 dBc/Hz. Below 1 MHz the curve falls by almost 30 dB per decade, which shows that flicker noise dominates there.

## 9. Conclusion

The VCO meets all its targets after layout and can be tuned to 1 GHz at every PVT point.

**Limitations**

- Kvco varies from about 1 to 9 GHz/V over PVT. This would make a PLL loop harder to design.
- Phase noise was simulated only at the typical corner.
- Monte Carlo was run only before layout.
- There is no output buffer, so an external load would lower the frequency.

**Future work:** a bias circuit that makes Kvco smaller and more constant, an output buffer, and then the rest of the PLL.

## 10. Files in this folder

| Folder | What is inside |
|---|---|
| [docs](docs) | Detailed notes for each design step, numbered 01 to 08 |
| [img](img) | Schematic, layout and result pictures |
| [results](results) | Measured numbers as CSV tables |
| [netlist](netlist) | Spectre netlists exported from Cadence |

| Netlist | What it simulates |
|---|---|
| [vco_tran.scs](netlist/vco_tran.scs) | Frequency and power at `vctrl` = 0.5 V |
| [vco_monte_carlo.scs](netlist/vco_monte_carlo.scs) | Mismatch, 200 samples |
| [vco_phase_noise.scs](netlist/vco_phase_noise.scs) | Phase noise before layout |
| [vco_post_layout_tran.scs](netlist/vco_post_layout_tran.scs) | Frequency and power with extracted wires |
| [vco_post_layout_phase_noise.scs](netlist/vco_post_layout_phase_noise.scs) | Phase noise with extracted wires |

All netlists are set to typical devices, 1.2 V and 27 °C. To run them, change the `include` line to the location of `gpdk090.scs` on your system. Change `vctrl` to get the other points of the tuning curve.

**Tools:** Cadence Virtuoso IC 6.1.5, Spectre, Assura and the gpdk090 PDK. Early sizing checks used ngspice. PDK files and the layout GDS are not included because the PDK is licensed.
