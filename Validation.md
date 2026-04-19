# Validation & Testing

## Test Suite

Run with:

```bash
swift test
```

All 19 tests must pass before any release.

---

## Algorithm Tests

| Test | Profile | Expected | Tolerance |
|------|---------|----------|-----------|
| `test_air_18m_30min_hasNDL` | Air, 18m, 30 min | NDL > 0 | — |
| `test_air_40m_30min_requiresDeco` | Air, 40m, 30 min | Ceiling > 0 | — |
| `test_ean32_longerNDL_than_air_at_30m` | Air vs EAN32, 30m, 15 min | NDL(EAN32) ≥ NDL(Air) | — |
| `test_conservativeGF_shortensNDL` | Air, 30m, 15 min, GF 20/70 vs 45/95 | NDL(conservative) ≤ NDL(lenient) | — |
| `test_ceiling_positive_after_deep_dive` | Air, 40m, 25 min | Ceiling > 0 | — |
| `test_ceiling_present_at_40m_25min_gf40` | Air, 40m, 25 min, GF 40/85 | Deco required | — |
| `test_conservativeGF_deeperCeiling` | Air, 40m, 20 min, GF 40/85 vs 85/85 | Ceiling(cons) ≥ Ceiling(len) | — |

---

## Depth Calculator Tests

| Test | Input | Expected | Tolerance |
|------|-------|----------|-----------|
| `test_depthCalculator_roundTrip_salt` | 5, 18, 30, 40, 60 m (salt) | Round-trip < 0.01 m | 0.01 m |
| `test_depthCalculator_freshVsSalt` | 4 bar | Depth(fresh) > Depth(salt) | — |
| `test_depthCalculator_surfacePressure_isZero` | 1.01325 bar | Depth ≤ 0 m | — |

---

## Safety Monitor Tests

| Test | Input | Expected |
|------|-------|----------|
| `test_ascentRateMonitor_safe` | 8.9 m/min (max 9.0) | `.safe` |
| `test_ascentRateMonitor_warning` | 10.0 m/min (max 9.0) | `.warning` |
| `test_ascentRateMonitor_critical` | 14.0 m/min (max 9.0 → crit 13.5) | `.critical` |
| `test_ceilingViolation_noViolation_withinMargin` | depth 5.6m, ceiling 6.0m, margin 0.5m | `nil` |
| `test_ceilingViolation_triggers_beyondMargin` | depth 5.0m, ceiling 6.0m, margin 0.5m | non-nil, overshoot ≈ 1.0m |
| `test_ceilingViolation_noAlert_withNoCeiling` | depth 5.0m, no ceiling | `nil` |

---

## Reference Comparisons

NDL values are validated against the PADI RDP (Recreational Dive Planner) and Subsurface open-source dive planner.

| Profile | PADI RDP NDL | DiveEngine NDL (GF 100/100) | DiveEngine NDL (GF 40/85) |
|---------|-------------|---------------------------|-----------------------------|
| Air 10m | > 219 min | 999 (unlimited) | — |
| Air 18m | 56 min | ~55 ± 2 min | ~48 min |
| Air 25m | 30 min | ~29 ± 2 min | ~24 min |
| Air 30m | 20 min | ~20 ± 2 min | ~17 min |
| Air 40m | 9 min | ~9 ± 2 min | ~7 min |

*Tolerance: ±3 min vs PADI RDP (GF 100/100 baseline)*

---

## Known Limitations

- **CNS half-time recovery**: Between dives, CNS% recovery uses a fixed exponential with 90-min half-time (NOAA standard). Some computers use different models.
- **Deep stop debate**: The GF slope can produce deep stops depending on GF Low. Current research (2020–2024) suggests very low GF Low values (<35%) may not reduce DCS risk and can worsen CNS toxicity risk on air/nitrox. The Moderate preset (40/85) is a safe default.
- **Altitude accuracy**: Bühlmann's original tables were validated at sea level. For altitude diving above 3000m, consider an altitude-specific model.
- **Trimix validation**: He off-gassing is modelled correctly per ZHL-16C, but full trimix profiles have not been independently audited against a reference dive computer.

---

## Continuous Integration

Every push to `main` runs `swift test` on macOS (latest). See the Actions tab for current status.
