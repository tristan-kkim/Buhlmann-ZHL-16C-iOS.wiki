# API Reference

## BuhlmannGas

```swift
public struct BuhlmannGas: Sendable, Equatable
```

| Member | Type | Description |
|--------|------|-------------|
| `o2` | `Double` | O₂ fraction (0–1) |
| `he` | `Double` | He fraction (0–1) |
| `n2` | `Double` | N₂ fraction (derived: `1 − o2 − he`) |
| `mod(ppO2Limit:surfacePressure:)` | `Double` | Max operating depth (m) |
| `.air` | static | 21% O₂ |
| `.ean32` | static | 32% O₂ |
| `.ean50` | static | 50% O₂ |
| `.oxygen` | static | 100% O₂ |

---

## BuhlmannEngine

```swift
public struct BuhlmannEngine: Sendable
init(surfacePressure: Double = 1.01325, waterDensity: Double = 1025.0)
```

### Segment Processing

```swift
mutating func addSegment(
    startDepth: Double, endDepth: Double,
    time: Double,        // minutes
    gas: BuhlmannGas
)

mutating func addCCRSegment(
    startDepth: Double, endDepth: Double,
    time: Double,
    diluent: BuhlmannGas,
    setpoint: Double     // ppO₂ bar
)
```

### Decompression Queries

```swift
func ceiling(gfLow: Double, gfHigh: Double) -> Double
// Returns: ceiling depth in metres. 0 = no decompression required.

func ndl(depth: Double, gas: BuhlmannGas, gf: Double) -> Double
// Returns: minutes of NDL remaining. 999 = unlimited.

func calculateDecoStops(
    gfLow: Double, gfHigh: Double,
    currentDepth: Double,
    bottomGas: BuhlmannGas,
    decoGases: [BuhlmannGas],
    config: BuhlmannDecoConfig = .default
) throws -> [BuhlmannDiveSegment]
// Throws: BuhlmannError.maxDurationExceeded
```

### GF Metrics

```swift
func gf99(ambientPressure: Double) -> Double  // saturation % at depth
func surfGF() -> Double                        // saturation % at surface
func tissueSaturation() -> [Double]            // 16 values, 0..1+ for bar graph
func ambientPressure(depth: Double) -> Double  // depth → bar
```

---

## BuhlmannDecoConfig

```swift
public struct BuhlmannDecoConfig: Sendable
```

| Property | Default | Description |
|----------|---------|-------------|
| `ascentRate` | 9.0 m/min | Rate between deco stops |
| `surfaceRate` | 3.0 m/min | Rate for final 3 m |
| `stopIncrement` | 3.0 m | Depth interval between stops |
| `minStopTime` | 1.0 min | Minimum stop duration |
| `maxTotalTime` | 1440.0 min | Throws if exceeded (24 h) |

---

## BuhlmannDiveSegment

```swift
public struct BuhlmannDiveSegment: Sendable {
    let startDepth: Double  // m
    let endDepth:   Double  // m
    let time:       Double  // minutes
    let gas:        BuhlmannGas
}
```

---

## DepthCalculator

```swift
static func pressure(
    at depth: Double,
    waterDensity: Double,
    surfacePressure: Double = 1.01325
) -> Double   // bar

static func depth(
    from pressure: Double,
    waterDensity: Double,
    surfacePressure: Double = 1.01325
) -> Double   // metres
```

Gravity constant: **9.80665 m/s²** (EN 13319 standard).

---

## AscentRateMonitor

```swift
struct AscentRateMonitor
init(maxRate: Double)  // m/min

func evaluate(ascentRate: Double) -> AscentRateStatus
// .safe    — within limit
// .warning — exceeds maxRate × 1.0
// .critical — exceeds maxRate × 1.5
```

---

## CeilingViolationDetector

```swift
struct CeilingViolationDetector
init(margin: Double = 0.5)  // metres of tolerance

func check(depth: Double, ceiling: Double?) -> CeilingViolation?
// non-nil when depth < ceiling − margin
```

---

## OxygenToxicityTracker

```swift
class OxygenToxicityTracker
func update(ppO2: Double, minutes: Double)

var cnsPercent: Double   // 0–100+ (NOAA single-dose table)
var otuTotal: Double     // cumulative OTU
```

---

## BuhlmannWrapper (Actor)

Thread-safe actor wrapping `BuhlmannEngine` for the real-time dive loop:

```swift
actor BuhlmannWrapper

func addSegment(startDepth:endDepth:time:gas:) async
func ceiling(gfLow:gfHigh:) async -> Double
func ndl(depth:gas:gf:) async -> Double
func gf99(depth:) async -> Double
func surfGF() async -> Double
func tissueSaturation() async -> [Double]
func compartmentSnapshot() async -> [(pN2: Double, pHe: Double)]
func loadCompartments(_:surfaceInterval:) async
```
