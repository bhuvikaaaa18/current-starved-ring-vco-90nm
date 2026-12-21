# 5. PVT and Monte Carlo (before layout)

## PVT

5 process corners × 3 supplies × 3 temperatures = 45 points, each with 6 values of `vctrl` from 0.4 to 0.9 V. That is 270 simulations.

Values at 1 GHz are interpolated between the 0.1 V steps.

| At 1 GHz | Typical | Lowest | Highest |
|---|---|---|---|
| `vctrl` | 0.504 V | 0.404 V (FF, 1.08 V, -40 °C) | 0.728 V (SS, 1.32 V, 125 °C) |
| Power | 180 µW | 128 µW (SS, 1.08 V, -40 °C) | 250 µW (FF, 1.32 V, 125 °C) |
| Kvco | 6.2 GHz/V | 1.8 GHz/V (SS, 1.08 V, 125 °C) | 11 GHz/V (FF, 1.08 V, -40 °C) |

All 45 points reach 1 GHz. Raw data: [pvt_pre_layout.csv](../results/pvt_pre_layout.csv). One line per point: [pvt_summary_pre_layout.csv](../results/pvt_summary_pre_layout.csv).

The typical Kvco here is 6.2 GHz/V, not 5.8, because it uses the 0.5 to 0.6 V step only.

## Monte Carlo

200 samples, mismatch only, typical corner, 1.2 V, `vctrl` = 0.504 V.

| Quantity | Mean | σ | Lowest | Highest |
|---|---|---|---|---|
| Frequency | 996.3 MHz | 41.3 MHz | 869.6 MHz | 1.088 GHz |
| Power | 180.3 µW | 6.9 µW | 159 µW | 197.1 µW |

![Monte Carlo result](../img/simulation/monte_carlo.png)

The 100% yield in the picture has no meaning, because no limits were set for that run.
