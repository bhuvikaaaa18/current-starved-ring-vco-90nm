# 2. Equations

## Frequency

A ring of N stages has a period of 2N stage delays.

```
f  = 1 / (2 × N × td)
td = 1 / (2 × 5 × 1 GHz) = 100 ps
```

Each stage charges its load C to VDD with a limited current I:

```
f = I / (N × C × VDD)
```

## Load per stage

| Part | Estimate |
|---|---|
| Gates of the next inverter | 4.5 fF |
| Gate overlap | 1.8 fF |
| Drains | 3 fF |
| **Total** | **about 9 fF** |

A first simulation gave about 10.2 fF, which is used below.

## Current and limiter width

```
I     = 5 × 10.2 fF × 1.2 V × 1 GHz = 61 µA
W(NS) = 61 µA / (60 µA per µm)      = 1 µm
W(PS) = 2 × W(NS)                   = 2 µm, because the PMOS is weaker
```

60 µA is the drain current of a 1 µm / 200 nm NMOS at a gate voltage of 0.5 V, from the gpdk090 model (typical, 27 °C, drain at 0.6 V). The 2 µm PMOS gives 47 µA under the same conditions.

## Power

```
Ring = 5 × 10.2 fF × (1.2 V)² × 1 GHz = 73 µW
Bias = 60 µA × 1.2 V                  = 72 µW
Total                                 = 145 µW
```

Simulation gives 180 µW. The equation leaves out the current that flows when both transistors of an inverter conduct at the same time.

## Gain

```
Kvco = change in frequency / change in vctrl
     = (1.277 - 0.973) GHz / 0.05 V = 6.1 GHz/V above 0.5 V
     = (0.973 - 0.697) GHz / 0.05 V = 5.5 GHz/V below 0.5 V
```

The average is 5.8 GHz/V before layout.
