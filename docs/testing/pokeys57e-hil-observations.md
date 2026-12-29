# PoKeys57E HIL Observations

This file records real hardware observations used as unit-test oracles.

## Format

Each observation entry:

```markdown
## HIL-P57E-XXX-NNN — <short description>

- **Date**: YYYY-MM-DD
- **Device**: PoKeys57E
- **Device ID**: <id from halcmd show param>
- **Firmware**: <version>
- **Setup ID**: pokeys57e-loopback-v1 rev <N>
- **Commit**: <SHA>

**Wiring**: Physical Pin X → Physical Pin Y
**HAL source**: `pokeys.0.digout.NN.out`
**Observed raw digital input**: `pokeys.0.digin.MM.in`
**Observed PEv2 logical input**: `pokeys.0.PEv2.N.digin.XXX.in`

**Observation**:
- source HAL command: (e.g., `halcmd setp pokeys.0.digout.22.out false`)
- source physical level: <measured voltage/high/low | not measured>
- measurement instrument: <instrument/model | none>
- sink raw digital reading: (e.g., `halcmd gets pokeys.0.digin.27.in`)
- PEv2 logical reading: (e.g., `halcmd gets pokeys.0.PEv2.0.digin.LimitN.in`)
- configured inversion: (yes/no; INI/HAL source)
- settling/update time: <measured value and method | not measured>

**Verified by**: tests/hil/basic/pytest/test_XXX.py
**Used as oracle in**: tests/unit/test_XXX.c
```

Unit tests citing an oracle must include:
```c
/* Oracle: HIL-P57E-DIO-001, setup=pokeys57e-loopback-v1 rev=1, device=<verified-id> */
```

---

## Observations

*No qualified HIL test-oracle observations recorded yet. Add entries after authorized physical fixture runs.*

The 2026-12-29 operator-reported as-wired baseline is documented in [fixture documentation](../../tests/hil/setups/pokeys57e-loopback-v1.md) (#149). It is installation evidence, not a measured test oracle. Record HIL-030 observations only after applicable gates are met. For each motion observation include physical motor/PEv2 axis and encoder mapping, microstep and PPR/Q settings and their provenance, step-pulse/position units, command/PEv2/encoder start/end and time-aligned samples, expected delta, tolerance and measured error, supply/signal checks, speed/acceleration bound, enable behavior, and cleanup/readback details.

### Operator-reported exploratory encoder check — 2026-12-29 (PR #150)

**Evidence classification:** manual observation using official PoKeys Configuration software, supplied by the operator; no automated HIL test, no verified fixture activation, and not yet a quantitative test oracle. The fixture remains draft/non-runnable. No screenshot is copied into the repository.

- Device serial 27295 displayed by PoKeys Configuration; firmware 4.8.4 displayed after update from 4.7.15. Official configuration utility v4.8.4. Independent HAL identity/readback remains pending (HW-0).
- Operator reports manually rotating both encoder-coupled shafts and seeing raw values change. Screenshot shows encoder 1 = 7633 ticks, encoder 2 = 4756 ticks, both speeds 0 ticks/min at capture. These are absolute snapshots, not deltas per revolution; no measured displacement or direction is asserted.
- Visible pin assignments: FE1 A/B on 1/2, FE2 A/B on 5/6, **FE3 A/B on 15/16 also assigned by firmware**. Pin 15 is wired to pin 40 (Z Home loopback). Do not use pin 15 as GPIO output while the fast-encoder assignment owns it; mode separation must be verified before running the relevant loopback or motion test.
- Positive evidence: encoder input acquisition on both channels works in the manufacturer's utility according to the operator. This is partial evidence for planned HIL-030-02; no HAL driver behavior, counts/rev, direction, crosstalk, signal voltage, supply, drive state, continuity, protection or restoration verified. No motion command or safety test claimed.
- Next: with motors safely deenergized and no conflicting outputs, record starting/end raw counts and one known full shaft revolution per encoder separately (both directions), capture the x4 sampling setting, check the other encoder remains stationary, and confirm repeatability. Do not treat the current snapshot as a calibration. All automated fixture gates remain unchanged.

### Pending — to be recorded when fixture is confirmed

- HIL-P57E-DIO-001: Physical Pin 23 → Pin 28 loopback (x-limit-negative)
- HIL-P57E-DIO-002: Physical Pin 24 → Pin 29 loopback (x-home)
- HIL-P57E-DIO-003: Physical Pin 25 → Pin 30 loopback (x2-limit-negative)
- HIL-P57E-DIO-004: Physical Pin 26 → Pin 31 loopback (x2-home)
- HIL-P57E-DIO-005: Physical Pin 12 → Pin 37 loopback (y-limit-negative)
- HIL-P57E-DIO-006: Physical Pin 13 → Pin 38 loopback (y-home)
- HIL-P57E-DIO-007: Physical Pin 14 → Pin 39 loopback (z-limit-negative)
- HIL-P57E-DIO-008: Physical Pin 15 → Pin 40 loopback (z-home)

All pending until HW-4 (physical continuity) and HW-5 (polarity) are confirmed.
See historical skeleton issue #138 and documentation follow-up #149.
