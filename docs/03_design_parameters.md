# 3. Design Parameters

| Function | Devices | W | L |
|---|---|---|---|
| Inverter NMOS | NM0 to NM4 | 1 µm | 100 nm |
| Inverter PMOS | PM0 to PM4 | 2 µm | 100 nm |
| Limiter NMOS | NM5 to NM9 | 1 µm | 200 nm |
| Limiter PMOS | PM5 to PM9 | 2 µm | 200 nm |
| Bias NMOS | NM10 | 1 µm | 200 nm |
| Bias PMOS, diode-connected | PM10 | 2 µm | 200 nm |

All 22 devices are standard-threshold `gpdk090_nmos1v` and `gpdk090_pmos1v`.

## Reasons

- **Limiters use 200 nm.** A longer channel makes the current depend less on the drain and supply voltage.
- **Inverters use the minimum 100 nm.** They must be stronger than the limiters, so that the limiters set the current.
- **Bias devices match the limiters**, so the current is copied 1:1.
- **No extra capacitor.** The transistors are already the load. More capacitance would need more power for the same frequency.

## Why 1 µm limiters

Early ngspice check with the same models, before layout:

| Limiter NMOS width | PVT points that cannot reach 1 GHz |
|---|---|
| 0.5 µm | 6 of 45 |
| 0.6 µm | 6 of 45 |
| 0.8 µm | 0 of 45, but 6 of 45 with 3 fF of wire per stage |
| **1 µm** | None of the critical points tested, with 1.5 fF of wire per stage |

Spectre later confirmed 45 of 45 for 1 µm, before and after layout.
