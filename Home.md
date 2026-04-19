# Bühlmann ZHL-16C for iOS

Pure Swift implementation of the **Bühlmann ZHL-16C GF** decompression algorithm — the same algorithm used in professional dive computers (Shearwater, Suunto, Garmin).

**No external dependencies. Runs natively on watchOS 10 / iOS 17 / macOS 14.**

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Algorithm]] | ZHL-16C compartment table, Schreiner equation, M-values, ceiling calculation |
| [[Gradient-Factors]] | GF Low / GF High slope, presets, GF99/SurfGF metrics |
| [[API-Reference]] | Full Swift API — BuhlmannEngine, BuhlmannGas, DepthCalculator, etc. |
| [[Getting-Started]] | Installation, quick start, common dive profiles |
| [[Validation]] | Test suite, reference comparisons, known accuracy limits |

---

## Quick Facts

| Item | Value |
|------|-------|
| Algorithm | Bühlmann ZHL-16C (1995) + GF slope (Baker 1998) |
| Compartments | 16 parallel tissues |
| Gas types | OC: air, nitrox, trimix · CCR: diluent + setpoint |
| Precision | Ceiling to 0.01 m (binary search, 50 iterations) |
| NDL method | 1-minute step simulation |
| Gravity | 9.80665 m/s² (EN 13319) |
| Platforms | watchOS 10+, iOS 17+, macOS 14+ |
| License | MIT |

---

## Installation

```swift
// Package.swift
.package(url: "https://github.com/tristan-kkim/Buhlmann-ZHL-16C-iOS", from: "1.0.0")
```

---

## 30-second Example

```swift
import DiveEngine

var engine = BuhlmannEngine()                    // salt water, sea level
engine.addSegment(startDepth: 0, endDepth: 30,
                  time: 30.0/18.0, gas: .air)    // descent 18 m/min
engine.addSegment(startDepth: 30, endDepth: 30,
                  time: 25.0, gas: .air)          // 25 min bottom time

let ceiling = engine.ceiling(gfLow: 0.40, gfHigh: 0.85)
let ndl     = engine.ndl(depth: 30, gas: .air, gf: 0.85)

print("Ceiling: \(ceiling) m")    // → 0.0 (within NDL)
print("NDL remaining: \(ndl) min")
```

---

> **Related**: [Divetools](https://divetools-web.vercel.app) — watchOS dive computer app powered by this engine.
