# 8. Post-layout Simulation

Wire resistance and capacitance were extracted with Assura RCX, and the simulations were repeated on the extracted view.

## Tuning curve, typical corner

| `vctrl` | Before layout | After layout | Change | Power after layout |
|---|---|---|---|---|
| 0.40 V | 0.460 GHz | 0.399 GHz | -13.2% | 88.6 µW |
| 0.50 V | 0.973 GHz | 0.832 GHz | -14.5% | 171.2 µW |
| 0.60 V | 1.596 GHz | 1.352 GHz | -15.3% | 265.8 µW |
| 0.70 V | 2.219 GHz | 1.872 GHz | -15.6% | 361.3 µW |
| 0.80 V | 2.726 GHz | 2.298 GHz | -15.7% | 444.9 µW |
| 0.90 V | 3.074 GHz | 2.588 GHz | -15.8% | 504.5 µW |

All 11 points are in [tuning_post_layout.csv](../results/tuning_post_layout.csv).

## 45 PVT points, at 1 GHz

| Quantity | Typical | Lowest | Highest |
|---|---|---|---|
| `vctrl` | 0.533 V | 0.420 V (FF, 1.08 V, -40 °C) | 0.812 V (SS, 1.08 V, 125 °C) |
| Power | 202 µW | 147 µW (SS, 1.08 V, -40 °C) | 275 µW (FF, 1.32 V, 125 °C) |
| Kvco | 5.1 GHz/V | 1.0 GHz/V (SS, 1.08 V, 125 °C) | 9.2 GHz/V (FF, 1.08 V, -40 °C) |

All 45 points reach 1 GHz. The slowest one, SS at 1.08 V and 125 °C, gets to 1.09 GHz at 0.9 V.

Raw data: [pvt_post_layout.csv](../results/pvt_post_layout.csv). One line per point: [pvt_summary_post_layout.csv](../results/pvt_summary_post_layout.csv).

## Phase noise

| Condition | At 1 MHz offset |
|---|---|
| Before layout, `vctrl` = 0.504 V (1 GHz) | -86.0 dBc/Hz |
| After layout, `vctrl` = 0.533 V (1 GHz) | **-86.7 dBc/Hz** |

![Phase noise after layout](../img/post_layout/phase_noise_post_layout.png)

This was simulated at the typical corner only.
