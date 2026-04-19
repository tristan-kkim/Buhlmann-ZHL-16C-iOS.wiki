# Getting Started

## Installation

### Swift Package Manager

Add to `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/tristan-kkim/Buhlmann-ZHL-16C-iOS", from: "1.0.0")
]
```

Then add `"DiveEngine"` to your target's dependencies.

### Xcode

**File → Add Package Dependencies…** → paste:
```
https://github.com/tristan-kkim/Buhlmann-ZHL-16C-iOS
```

---

## Basic Usage

### 1. Recreational Dive — Check NDL

```swift
import DiveEngine

var engine = BuhlmannEngine(
    surfacePressure: 1.01325,  // bar — sea level
    waterDensity: 1025.0       // kg/m³ — salt water (use 1000 for fresh)
)

let gas = BuhlmannGas.air  // 21% O₂, 79% N₂

// Descent: 0 → 30m at 18 m/min
engine.addSegment(startDepth: 0, endDepth: 30,
                  time: 30.0 / 18.0, gas: gas)

// Bottom: 20 minutes at 30m
engine.addSegment(startDepth: 30, endDepth: 30,
                  time: 20.0, gas: gas)

// Query
let ndl     = engine.ndl(depth: 30, gas: gas, gf: 0.85)
let ceiling = engine.ceiling(gfLow: 0.40, gfHigh: 0.85)

print("NDL remaining: \(ndl) min")   // → remaining NDL in minutes
print("Ceiling: \(ceiling) m")       // → 0.0 (still within no-deco)
```

### 2. Decompression Dive — Get Stop Schedule

```swift
var engine = BuhlmannEngine()
let bottomGas = BuhlmannGas.air
let ean50     = BuhlmannGas.ean50

// 40m / 35min dive
engine.addSegment(startDepth: 0, endDepth: 40,
                  time: 40.0/18.0, gas: bottomGas)
engine.addSegment(startDepth: 40, endDepth: 40,
                  time: 35.0, gas: bottomGas)

let schedule = try engine.calculateDecoStops(
    gfLow:        0.40,
    gfHigh:       0.85,
    currentDepth: 40.0,
    bottomGas:    bottomGas,
    decoGases:    [ean50]    // switch to EAN50 at MOD during ascent
)

for seg in schedule {
    if seg.startDepth == seg.endDepth {
        // Stop
        print("Stop \(Int(seg.startDepth))m — \(Int(seg.time)) min")
    } else {
        // Ascent leg
        print("Ascend \(Int(seg.startDepth))m → \(Int(seg.endDepth))m")
    }
}
```

### 3. Nitrox (EAN32)

```swift
let ean32 = BuhlmannGas.ean32                    // 32% O₂

// Check MOD (ppO₂ 1.4 limit)
print("MOD: \(ean32.mod())m")                     // → 33.5m

engine.addSegment(startDepth: 0, endDepth: 25,
                  time: 25.0/18.0, gas: ean32)
engine.addSegment(startDepth: 25, endDepth: 25,
                  time: 30.0, gas: ean32)

let ndl = engine.ndl(depth: 25, gas: ean32, gf: 0.85)
print("EAN32 NDL at 25m: \(ndl) min")             // longer than air
```

### 4. Trimix

```swift
// Trimix 21/35 — 21% O₂, 35% He, 44% N₂
let tx2135 = BuhlmannGas(o2: 0.21, he: 0.35)

print("MOD: \(tx2135.mod())m")                    // → 56.9m at ppO₂ 1.4

engine.addSegment(startDepth: 0, endDepth: 60,
                  time: 60.0/18.0, gas: tx2135)
engine.addSegment(startDepth: 60, endDepth: 60,
                  time: 20.0, gas: tx2135)

let ceiling = engine.ceiling(gfLow: 0.40, gfHigh: 0.85)
```

### 5. CCR (Closed-Circuit Rebreather)

```swift
let diluent = BuhlmannGas(o2: 0.21, he: 0.50)   // heliair diluent
let setpoint = 1.2                                 // ppO₂ setpoint (bar)

engine.addCCRSegment(
    startDepth: 0, endDepth: 60,
    time: 60.0/18.0,
    diluent: diluent,
    setpoint: setpoint
)
engine.addCCRSegment(
    startDepth: 60, endDepth: 60,
    time: 25.0,
    diluent: diluent,
    setpoint: setpoint
)
```

---

## Live Dive Integration

```swift
// In a real-time dive loop (1Hz update):
var engine = BuhlmannEngine()
var lastDepth = 0.0
var lastTime  = Date()

func update(currentDepth: Double) {
    let now     = Date()
    let elapsed = now.timeIntervalSince(lastTime) / 60.0   // minutes

    engine.addSegment(
        startDepth: lastDepth,
        endDepth:   currentDepth,
        time:       elapsed,
        gas:        currentGas
    )

    let ceiling = engine.ceiling(gfLow: gfLow, gfHigh: gfHigh)
    let gf99    = engine.gf99(ambientPressure: engine.ambientPressure(depth: currentDepth))
    let surfGF  = engine.surfGF()
    let bars    = engine.tissueSaturation()   // for 16-bar display

    lastDepth = currentDepth
    lastTime  = now
}
```

For thread-safe async use, wrap in `BuhlmannWrapper` (actor).

---

## Altitude Diving

Adjust `surfacePressure` for altitude. Approximate values:

| Altitude | Surface Pressure |
|----------|-----------------|
| Sea level | 1.01325 bar |
| 1000 m | 0.8988 bar |
| 2000 m | 0.7950 bar |
| 3000 m | 0.7012 bar |

```swift
let altitudeEngine = BuhlmannEngine(
    surfacePressure: 0.8988,   // 1000m altitude
    waterDensity:    1000.0    // mountain lake = fresh water
)
```
