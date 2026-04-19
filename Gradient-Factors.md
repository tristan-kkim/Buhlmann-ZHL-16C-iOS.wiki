# Gradient Factors — Practical Guide

## What is a Gradient Factor?

A **Gradient Factor (GF)** scales the Bühlmann M-value. Introduced by Erik Baker in 1998 as a way to add conservatism without changing the underlying algorithm.

- **GF 100%** = Standard Bühlmann M-value (maximally permissive)
- **GF 50%** = Tissues can only reach 50% of the M-value (more conservative)

---

## GF Low / GF High Slope

Modern dive computers use a **two-value slope** rather than a single GF:

```
       Surface  ←  diver ascends  ←  Deepest stop
        GF_High                         GF_Low
         85%       ─────────────         40%
```

- **GF Low** → applied at the deepest deco stop. Lower = deeper, longer first stop.
- **GF High** → applied at the surface. Lower = more time at the final 3–6 m stop.

The interpolation is linear with depth:

```
GF(depth) = GF_High − (GF_High − GF_Low) × (depth / firstStopDepth)
```

---

## Presets Used in Divetools

| Preset | GF Low | GF High | Notes |
|--------|--------|---------|-------|
| Conservative | 35% | 75% | Extra bubble mitigation |
| Moderate | 40% | 85% | Shearwater / Suunto default |
| Aggressive | 45% | 95% | Experienced technical divers |

---

## Effect on NDL (No-Decompression Limit)

For recreational (no-deco) dives, GF Low has no effect — only GF High matters.

```
Air 30m, GF 85/85 → NDL ≈ 22 min
Air 30m, GF 40/85 → NDL ≈ 22 min   (GF Low irrelevant for no-deco)
Air 30m, GF 40/75 → NDL ≈ 17 min   (lower GF High = shorter NDL)
```

---

## GF99 and SurfGF

Two real-time metrics computed by `BuhlmannEngine`:

**GF99** — current gradient factor % at the diver's present depth:
```
GF99 = max over compartments of:
  (pInert − Pamb) / (M(Pamb) − Pamb) × 100
```

**SurfGF** — what GF99 would be if the diver surfaced right now:
```
SurfGF = GF99(ambientPressure = surfacePressure)
```

Shearwater Perdix shows SurfGF to warn of bubble risk on direct ascent. Both are available via `BuhlmannEngine.gf99(ambientPressure:)` and `BuhlmannEngine.surfGF()`.

---

## References

- Baker, E.C. (1998). *Understanding M-values*. Immersed Vol. 3, No. 3.
- Baker, E.C. (1998). *Clearing Up the Confusion about "Deep Stops"*.
- Shearwater Research. *Gradient Factors in Shearwater Computers* (user manual appendix).
