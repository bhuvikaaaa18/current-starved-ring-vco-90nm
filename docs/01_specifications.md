# 1. Specifications

The VCO is meant as the oscillator of a 1 GHz PLL.

| Quantity | Target | Reason |
|---|---|---|
| Technology and supply | gpdk090, 1.2 V | Standard-threshold 1 V devices |
| Centre frequency | 1 GHz | Common PLL clock speed |
| Control voltage | 0.4 to 0.9 V | Keeps the limiters on and leaves room for a charge pump |
| Tuning | 1 GHz reachable at all 45 PVT points | A PLL can only lock inside the tuning range |
| Power at 1 GHz | < 500 µW | Low power |
| Phase noise at 1 MHz offset | < -85 dBc/Hz | Realistic for a small ring |

## Change made during the design

The first plan was a range of 0.6 to 1.4 GHz with Kvco of about 1.6 GHz/V. With the simple bias used here, narrow limiters did not reach 1 GHz in the slow corners. The limiters were therefore made wider, and the tuning target became "1 GHz at every PVT point". The cost is a higher Kvco of about 5 to 6 GHz/V.
