# 6. Layout

![Layout](../img/layout/layout.png)

| Item | Value |
|---|---|
| Size | 12.54 × 8.67 µm, about 109 µm² |
| Order | Bias, then stages 1 to 5 from left to right |
| Stage spacing | 2.0 µm |
| Rows | PMOS on top in one shared n-well, NMOS below, 2 µm apart |

## Choices

- **Shared drains.** Each limiter touches its inverter transistor, and the strip between the two gates has no contacts. This keeps the capacitance of that node small.
- **Body contacts.** The limiter and bias transistors have built-in body contacts. The inverters do not need their own, because they share the same well or substrate.
- **Short ring wires.** Each output connects straight to the next gate in metal 1.
- **Feedback.** The wire from stage 5 to stage 1 runs in metal 2, because it crosses the other outputs. It is the longest ring wire, so stage 5 has slightly more capacitance than the others.
- **Pins on the edges**, so that other PLL blocks can connect directly.

## Possible improvement

The gate lines of the limiters and the supply lines are narrow (0.10 and 0.12 µm). Wider lines would lower their resistance.
