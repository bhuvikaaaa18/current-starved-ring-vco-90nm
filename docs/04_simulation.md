# 4. Simulation

## Testbench

| Item | Setting |
|---|---|
| Supply | `vdd`, 1.2 V |
| Control | `vctrl` |
| Load | None. The output is a ring node |
| Start | Initial condition of 0 V on `vout`, so the ring does not stay at its balance point |
| Transient | 30 ns for the first nominal runs, 60 ns for the PVT and post-layout runs, conservative accuracy |

## Measurements

| Quantity | Expression |
|---|---|
| Frequency | `frequency(clip(VT("/vout") 20n 60n))` |
| Power | `-VAR("vdd")*average(clip(IT("/V0/PLUS") 20n 60n))` |

The 30 ns runs use the window from 10 to 30 ns.

## Phase noise

PSS with the shooting engine in oscillator mode (guess 1 GHz, 10 harmonics, 20 ns stabilisation), then Pnoise from 1 kHz to 100 MHz with 20 sidebands.

![Phase noise before layout](../img/simulation/phase_noise_pre_layout.png)

Before layout the result is -86.0 dBc/Hz at 1 MHz offset, with `vctrl` = 0.504 V (1 GHz).

## Tuning curve before layout

| `vctrl` | Frequency | Power |
|---|---|---|
| 0.40 V | 0.460 GHz | 90.9 µW |
| 0.50 V | 0.973 GHz | 176.0 µW |
| 0.60 V | 1.596 GHz | 273.2 µW |
| 0.70 V | 2.219 GHz | 370.7 µW |
| 0.80 V | 2.726 GHz | 455.5 µW |
| 0.90 V | 3.074 GHz | 516.1 µW |

All 11 points are in [tuning_pre_layout.csv](../results/tuning_pre_layout.csv).
