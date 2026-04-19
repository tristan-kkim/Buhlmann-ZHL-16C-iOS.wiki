# Algorithm Reference — Bühlmann ZHL-16C GF

## Background

The **Bühlmann ZHL-16C** model is a parallel multi-tissue decompression model published by Prof. Albert Bühlmann (ETH Zürich) in 1995. It is the basis for virtually all modern recreational and technical dive computers, including Shearwater, Suunto Eon Core/Steel, Garmin Descent, and Divetools.

---

## Tissue Compartments

The model tracks **16 parallel tissue compartments**. Each compartment represents a hypothetical body tissue with a characteristic nitrogen (and helium) half-time. Tissues with short half-times (e.g., compartment 1 at 5 min) equilibrate quickly with ambient pressure, while slow tissues (compartment 16 at 635 min) take many hours to off-gas.

### Standard ZHL-16C Table (Bühlmann 1995)

| # | N₂ t½ (min) | N₂ a (bar) | N₂ b | He t½ (min) | He a (bar) | He b |
|---|------------|-----------|------|------------|-----------|------|
| 1 | 5.0 | 1.1696 | 0.5578 | 1.88 | 1.6189 | 0.4770 |
| 2 | 8.0 | 1.0000 | 0.6514 | 3.02 | 1.3830 | 0.5747 |
| 3 | 12.5 | 0.8618 | 0.7222 | 4.72 | 1.1919 | 0.6527 |
| 4 | 18.5 | 0.7562 | 0.7825 | 6.99 | 1.0458 | 0.7223 |
| 5 | 27.0 | 0.6200 | 0.8126 | 10.21 | 0.9220 | 0.7582 |
| 6 | 38.3 | 0.5043 | 0.8434 | 14.48 | 0.8205 | 0.7957 |
| 7 | 54.3 | 0.4410 | 0.8693 | 20.53 | 0.7305 | 0.8279 |
| 8 | 77.0 | 0.4000 | 0.8910 | 29.11 | 0.6502 | 0.8553 |
| 9 | 109.0 | 0.3750 | 0.9092 | 41.20 | 0.5950 | 0.8757 |
| 10 | 146.0 | 0.3500 | 0.9222 | 55.19 | 0.5545 | 0.8903 |
| 11 | 187.0 | 0.3295 | 0.9319 | 70.69 | 0.5333 | 0.8997 |
| 12 | 239.0 | 0.3065 | 0.9403 | 90.34 | 0.5189 | 0.9073 |
| 13 | 305.0 | 0.2835 | 0.9477 | 115.29 | 0.5181 | 0.9122 |
| 14 | 390.0 | 0.2610 | 0.9544 | 147.42 | 0.5176 | 0.9171 |
| 15 | 498.0 | 0.2480 | 0.9602 | 188.24 | 0.5172 | 0.9217 |
| 16 | 635.0 | 0.2327 | 0.9653 | 240.03 | 0.5119 | 0.9267 |

---

## Gas Loading: Schreiner Equation

For each segment (constant depth or linear ascent/descent), tissue loading is computed using the **Schreiner equation**:

```
P(t) = Palv₀ + R·(t − 1/k) − (Palv₀ − Pi₀ − R/k)·exp(−k·t)
```

| Symbol | Meaning |
|--------|---------|
| `P(t)` | Tissue partial pressure at end of segment (bar) |
| `Palv₀` | Alveolar partial pressure at start: `(Pamb_start − 0.0627) × gasFraction` |
| `R` | Rate of change: `(Palv_end − Palv₀) / minutes` (bar/min) |
| `k` | Decay constant: `ln(2) / halfTime` (min⁻¹) |
| `Pi₀` | Initial tissue partial pressure (bar) |
| `0.0627` | Alveolar water vapour pressure (bar, constant) |

At constant depth (R = 0), this reduces to the classic **Haldane equation**:
```
P(t) = Palv + (Pi₀ − Palv)·exp(−k·t)
```

N₂ and He are tracked independently per compartment.

---

## M-values and Ceiling

The M-value is the maximum tolerable tissue tension at a given ambient pressure:
```
M(Pamb) = Pamb / b + a
```

For mixed N₂/He, `a` and `b` are blended by partial pressure:
```
a_blend = (a_N2 × pN2 + a_He × pHe) / (pN2 + pHe)
b_blend = (b_N2 × pN2 + b_He × pHe) / (pN2 + pHe)
```

### GF Ceiling Formula

The tolerable ambient pressure for a compartment at a given gradient factor:

```
P_tolerable = (P_i − GF × a) × b / ((1 − GF) × b + GF)

where P_i = pN₂ + pHe
```

DiveEngine uses **binary search** to find the shallowest safe depth to 0.01m precision (50 iterations).

---

## NDL Calculation

1. Make a value-type copy of current tissue state
2. Add 1-minute segments at target depth, one by one
3. After each minute: check `ceiling(gfLow=gf, gfHigh=gf) > 0`
4. NDL = minutes elapsed before ceiling first appears

Returns 999 when NDL exceeds 999 minutes.

---

## Decompression Stop Planning

`calculateDecoStops()` implements the standard GF slope ascent:

1. Find `firstStopDepth(gfLow)` — deepest compartment ceiling
2. Ascend at `ascentRate` m/min (default 9 m/min) to next 3 m increment
3. Hold at each stop until `ceiling(gfLow, gfHigh)` clears
4. Switch to highest available deco gas at or within its MOD
5. Final 3 m: ascend at `surfaceRate` (default 3 m/min)

---

## References

1. Bühlmann, A.A. (1995). *Tauchmedizin*. 4th ed. Springer.
2. Baker, E.C. (1998). *Understanding M-values*. Immersed Vol. 3 No. 3.
3. EN 13319:2000 — Diving accessories: Depth gauges.
4. NOAA Diving Manual, 6th ed. — Oxygen tolerance tables.
5. Subsurface Project — cross-validation reference.
