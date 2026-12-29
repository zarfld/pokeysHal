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

### Dated operator-reported PEv2 open-loop motion and encoder-2 scaling — 2026-12-29 (PR #150)

**Classification:** operator-supplied physical observation and GUI screenshot transcription, outside the registered HIL runner. Evidence for planned HIL-030-03/04/05, not a qualified test oracle or named HIL test result. Setup candidate `pokeys57e-loopback-v1` rev 1, PoKeys57E serial 27295/firmware 4.8.4 previously displayed in official PoKeys Configuration v4.8.4; no independent HAL readback, runtime commit, synchronized capture or restoration record. No photographs/screenshots copied to the repository.

**Driver isolation / temporary wiring:**

- Original operator report: PEv2 axis 3 / Motor 3 (purple PoStep25-256 V1.00) turned; axes 1/2 with black drivers did not. Swapping the axis command route to axis 3 did not make Motor 2 with its original driver turn; Motor 3 with its original working driver turned on axis 2.
- Working temporary chain explicitly reported by operator: **PEv2 axis 2 (Y in utility; candidate zero-based axis 1) → PoExtBusOC16-CNC → purple PoStep25-256 → Motor 2 → Encoder 2 → FE2 A/B (physical 5/6)**. Motor 2 turned and E2 changed; Motor 3 is normally without encoder. Motor 1/E1 is not yet demonstrated under powered motion. Do not silently restore or assume the original driver allocation.
- Shared enable reported on physical pin 7; GUI displayed enable field 6 with inversion selected. This is operator-reported mapping, not proof of API indexing/polarity. OC16-CNC manual describes one shared enable to the motor connectors, with PoExtension input pin 3 assignable to a free PoKeys GPIO. Driver manuals specify opposite input polarities: black PoStep25-32 IDC pin 1 active-low, purple PoStep25-256 IDC pin 1 active-high. This is a plausible cause of the original non-moving black driver group, not yet proved on the boards by controlled isolation/measurement. Do not simply invert shared enable with both incompatible groups connected; verify driver identities, effective levels, startup/disable behavior and safe restoration first (HW-3).
- Operator reports manual functional electrical verification in official PoKeys utility; actual voltage, continuity measurements, protection, supply/current rating, FE3 ownership and emergency cutoff behavior remain unverified.

**Provenance and candidate calibration settings:**

| Parameter | Value | Evidence |
|---|---:|---|
| PoStep25-256 microstep M0/M1 | 1/1 | Read from supplied jumper close-up and manufacturer diagram; 8 microsteps/full step |
| Motor step angle | 1.8 degrees | Assumption; motor P/N unreadable, exact datasheet/current unknown |
| Full steps/rev | 200 | Derived from assumed angle |
| Step pulses/rev | 1600 | Candidate (200 × 8) |
| Encoder model | LPD3806-600BM-G5-24C / WISAMIC | Label/box evidence |
| Encoder PPR | 600 | Label/box |
| Quadrature multiplier | 4 | Candidate; actual GUI readback/full-turn test pending |
| Encoder counts/rev | 2400 | Candidate (600 × 4) |
| E2 counts per PE position unit | +1.5 | Predicted by candidate settings and supported by screenshot series |

Manufacturer references: [OC16-CNC manual](https://www.poscope.com/wp-content/uploads/downloads/PoKeysPeriph/Manuals/PoExtBusOC16-CNC%20user%20manual.pdf), [PoStep25-32 manual rev 1.2](https://www.poscope.com/wp-content/uploads/downloads/Motordrivers/Manuals/PoStep25-32%20UserManual.pdf), [PoStep25-256 manual](https://www.poscope.com/wp-content/uploads/2022/11/PoStep25-256-UserManualV1.1.pdf). Encoder [secondary product data](https://www.botnroll.com/pt/encoders/3972-encoder-600-pulsos-volta-5-24vdc-at-20khz.html).

**Configuration visible in screenshots:** external pulse generator, 8 channels, Extended IO unchecked, E-stop pin 52 with inversion selected, internal motion controller speed mode, MPG encoder disabled, limit/home/soft-limit functions not enabled in the displayed axis tab. Jog slider 1%; baseline maximum speed displayed 9998 pulses/s, subsequent samples 50000 pulses/s, acceleration/deceleration 9999 pulses/s². Actual commanded pulse rate, physical speed and command duration not independently measured. No safety-limit validation implied.

**Recorded snapshots (common displayed zero baseline, signed values):**

| Sample | PEv2 Y position | E2 raw counts | E2 speed (ticks/min) | Expected E2 (1.5 × PE) | Residual (actual − expected) |
|---|---:|---:|---:|---:|---:|
| Initial stopped | 0 | 0 | 0 | 0 | 0 |
| Forward | 7200 | 10800 | 0 | 10800 | 0 |
| Reverse, still positive | 4669 | 7002 | 0 | 7003.5 | -1.5 |
| Reverse through zero | -1929 | -2893 | -5820 | -2893.5 | +0.5 |

E1 and other listed raw encoder positions were zero in these screenshots; other displayed PE axes were zero. Final capture still shows nonzero E2 speed despite axis status Stopped, so do not treat it as a settled/time-aligned endpoint. Earlier screenshot (PE Y 85959, E2 87706) had no established common baseline and is excluded from scaling calculation.

Arithmetic: 10800/7200 = 1.5 exactly; reverse leg 1: delta PE = -2531, delta E2 = -3798, expected -3796.5 (residual -1.5); reverse leg 2: delta PE = -6598, delta E2 = -9895, expected -9897 (residual +2). Maximum absolute **common-baseline snapshot** residual = 1.5 counts; maximum absolute **between adjacent motion samples** residual = 2 counts. Positive/negative sign and crossing zero are supported; no evidence of exact return to zero, continuous step-loss absence, timing accuracy or repeatability. A candidate ±3-count settled-delta threshold was discussed but is not accepted or qualified; do not derive formal tolerances only from these samples.

**Remaining**: confirm exact motor step angle/nennstrom, Q readback and independent marked 360° shaft rotation (both pulse units and count/rev), common-reference return and repeated bounded moves at standstill, time-aligned acquisition, driver enable polarity and safe hardware state, hardware restoration and all HW-0–5 gates. Native PEv2 closed loop, second powered encoder axis, HAL/RT/automated test implementation and execution remain unverified. All eight internal PE positions are not proof of eight physical axes. December one-physical-axis objective has partial manual evidence, not completed qualification. No production code, firmware, fixture YAML, HIL activation or test capability changes.


**Additional manual speed-limit observation (2026-12-29; planned HIL-030-09, exploratory only):** same temporary axis 2/Y → PoStep25-256 → Motor 2 → FE2 configuration. Record the values directly under their PoKeys Configuration field names, without introducing a configuration schema or changing any fixture/test parameter.

- `Motion parameters`: Internal motion controller activated, Speed selected, Invert axis direction and Invert step unchecked; Enable soft limit unchecked.
- `Maximum speed`: 10000 pulses/s in first screenshot; 9998 pulses/s in subsequent screenshot (displayed values; difference not explained).
- `Maximum acceleration`: 9999 pulses/s²; `Maximum deceleration`: 9999 pulses/s².
- `Axis enable output on pin`: 6 in utility; `Invert axis enabled` checked (physical pin 7 per operator, indexing not independently confirmed).
- `MPG jog setup` / `Encoder`: Disabled.
- `Jog speed`: 72% shown in second screenshot; Y internal position 313778, status Stopped at capture. Operator reports steady physical rotation at 72%, apparent motor stall upon reaching the commanded plateau at approximately 73% (the latter percentage is tentative, not screenshot-confirmed); reducing to 72% restores continuous motion per operator. No simultaneous encoder speed/counts, measured step waveform, error indication or motor supply/current readback captured for this speed series. Do not equate the internal position with shaft position or the screenshot with proof of steady-state motion.
- On the assumption that the jog percentage scales the displayed 9998 pulses/s linearly: 72% = 7198.56 pulses/s (~7200), 73% = 7298.54 pulses/s (~7300). Using the candidate 1600 pulses/rev, these are ~270 and ~274 rpm respectively. Actual output frequency and shaft speed not measured. This is a narrow operator-reported transition, not a validated maximum/reliable operating point.
- Manufacturer limits: external PEv2 125 kHz ([protocol specification](https://www.poscope.com/wp-content/uploads/downloads/Pokeys/Manuals/PoKeys%20-%20protocol%20specification.pdf)), PoStep25-256 step input 500 kHz ([manual](https://www.poscope.com/wp-content/uploads/2022/11/PoStep25-256-UserManualV1.1.pdf)). Nominal encoder response frequency 20 kHz from [secondary product data](https://www.botnroll.com/pt/encoders/3972-encoder-600-pulsos-volta-5-24vdc-at-20khz.html), not an independently measured limit. At ~7300 pulses/s, candidate encoder cycle rate per channel is ~2737 Hz (x4 ~10948 counts/s). The observed transition is well below the stated digital frequency ceilings; motor/driver combination losing synchronism (available torque, supply/current setting, inertia/acceleration or resonance) is a leading hypothesis, not a proven component fault. See [stepper speed/torque curves](https://www.orientalmotor.com/stepper-motors/technology/speed-torque-curves-for-stepping-motors.html).
- For a later separately authorized bounded diagnostic: start below the observed threshold, stop promptly on stall or loss of feedback, compare PE and E2 deltas and actual frequency, check actual motor-supply voltage under load, current jumper against confirmed motor rating, driver error/enable levels and repeat at reduced acceleration. Distinguish a motor stall (step pulses/PE position continue but independent shaft/encoder movement stops) from a generator/enable/driver fault or encoder acquisition failure. Reestablish common reference after any stall; do not infer position from PE. No approved speed ceiling, HIL runner activation, or changes to configuration are made by this documentation.


- **Subsequent operator setting (2026-12-29):** `Maximum speed` = **7297 pulses/s**, `Maximum acceleration` = 9999 pulses/s², `Maximum deceleration` = 9999 pulses/s², `Jog speed` = 100%, as shown in the PoKeys Configuration screenshot. Y position 443320, status Stopped, Encoder 2 raw position 484259 and speed 0 ticks/min at capture. Save configuration/persistent readback and sustained physical operation at this setting are not demonstrated by the static screenshot. At the candidate scale (1600 pulses/rev) this setting is ~273.64 rpm, close to the earlier tentative stall threshold (~7298.54 pulses/s) and above the reported steady-motion point (~7198.56 pulses/s); it is an operator-entered exploratory maximum, not a qualified safe maximum or an automated-test setting. If a common zero reference had been preserved, expected E2 would be 664980 counts (difference -180721); reference continuity across the intervening jog/stall sequence is not established, so this is not a quantified lost-step measurement. Reestablish common reference and compare bounded settled deltas before further scale/speed qualification. No production configuration or fixture gate is modified.


- **Operator scope clarification (2026-12-29):** the observed speed/stall behavior was reproduced solely using the official PoKeys Configuration utility and the connected hardware/firmware, without PoKeysHAL, PoKeysLibComp or LinuxCNC in the command/feedback path. Treat it as a physical fixture operating-envelope observation, not a defect or regression of either project. The exact limiting mechanism within the motor/driver/supply/mechanics/PoKeys firmware chain is unresolved; no attribution to a specific component is established. Future project HIL acceptance must stay within an independently qualified fixture operating envelope, and a speed-induced physical stall must be distinguished from an independently demonstrated software defect. The official-tool observation does not establish that our software is correct at any speed or that a stall is safe; no test acceptance condition or activation gate changes.


**Post-hardware-reboot manual full-speed jog series (2026-12-29, operator supplied; official PoKeys Configuration only):** same temporary axis 2/Y → PoStep25-256 → Motor 2 → FE2. Operator reports rebooting the hardware, taking new points and jogging at the configured maximum. New common displayed zero reference (not a mechanically homed reference). GUI after reboot displays `Maximum speed` = 7297 pulses/s, `Maximum acceleration` = 9999 pulses/s², `Maximum deceleration` = 9999 pulses/s², `Jog speed` = 100%, `Lock settings` checked; external PE, 8 channels, Speed mode, MPG Encoder Disabled. This supports retained displayed settings after reboot, not independent HAL readback or a measured plateau pulse rate.

| Sample | PEv2 Y position | E2 raw counts | E2 speed display (ticks/min) | Expected E2 (1.5 × PE) | Residual (actual − expected) |
|---|---:|---:|---:|---:|---:|
| Restart baseline | 0 | 0 | 0 | 0 | 0 |
| Positive position | 23847 | 35772 | -454834 | 35770.5 | +1.5 |
| Negative position | -10595 | -15893 | -425105 | -15892.5 | -0.5 |

Reverse leg delta PE = -34442, delta E2 = -51665, expected -51663, residual -2 counts. Max absolute common-baseline residual across the readable screenshots = 1.5 counts. Both nonzero-position captures display nonzero negative encoder speeds with PE axis status Stopped, so they are not established settled/time-aligned endpoint or maximum-speed measurements. E1 and visible other encoder positions remain zero. Only three readable screenshots are transcribed; a fourth attachment could not be inspected. This independent post-reboot series supports the +1.5 ratio in both signed position ranges at operator-reported full jog setting, distinct from the earlier potentially reference-lost stall series. It does not establish a safe sustainable maximum, repeatability under load, full-turn calibration, a dynamic error bound, or project software/RT correctness. No named HIL test executed, no changes to fixture YAML or approved operating envelope. 


**Operator acceptance clarification (2026-12-29):** the December functional oracle is the signed relative pulse-out/encoder-count-in relation, not an absolute shaft angle, mechanical home or independent pulses/counts per revolution. The official-tool observations support +1.5 counts per PE position unit on temporary axis 2/FE2; adopt only after configuration readback and settled reference verification. Absolute mechanical calibration remains useful later if physical-unit or absolute positioning tests require it, but is no longer a blocker for relative open-loop or closed-loop functional tests. Operator confirmed that the independent measured ratio is sufficient as a computational scale for both: for axis 2/FE2, convert relative encoder counts to PE units using division by 1.5; establish a common incremental reference and verify configuration, function invocation, status/readback and feedback unit conversion at the project interface. Per operator clarification, native PoKeys firmware owns regulation; control-loop performance, correction dynamics, tuning and stability are explicitly outside this project's validation scope. No host closed-loop controller is being implemented. Native closed-loop function availability and mapping remain to be confirmed from protocol/firmware; safety bounds and restoration apply to any hardware operation. Verify each bounded nonzero movement separately (including reverse) and retain relative net-zero/repeatability and cleanup; aggregate cancellation alone is insufficient. Use actual independently sampled encoder deltas, not an echo of PE position; do not describe PE internal position as measured STEP output edges. Existing observations and their historical limitations are preserved. No hardware safety, current/operating-envelope, identity, configuration, pin-ownership or fixture activation requirement is waived.

**Manual near-zero return (2026-12-29; #151, independent hardware verification baseline):** The operator deliberately uses the official PoLabs PoKeys Configuration utility without PoKeysHAL, PoKeysLibComp or LinuxCNC in the command/feedback path. The purpose is to verify the physical fixture and establish independent reference evidence for later tests of our software. Temporary configuration: temporary axis 2/Y → PoStep25-256 → Motor 2 → FE2. Operator reports manually approaching the incremental zero using brief taps on the +/− jog controls; it is easy to move past the desired value. The screenshot shows Y internal PE position 4 (axis status Stopped), encoder 2 raw position 1, encoder 2 speed 0 ticks/min, and other displayed PE axes and encoders at zero. Displayed configuration: `Maximum speed` = 7297 pulses/s, `Maximum acceleration` = 9999 pulses/s², `Maximum deceleration` = 9999 pulses/s², `Jog speed` = 100%, Speed mode, MPG Encoder Disabled, Lock settings checked.

If the preceding common incremental zero reference was retained without reset, expected E2 = 1.5 × 4 = 6 counts, observed E2 = 1 count, residual = -5 counts (equivalent to -3.33 PE position units). Reference continuity and repeatability are not independently established. This is a near-zero return with both displayed counters close to zero and displayed speed zero, not an exact net-zero result or a confirmed tolerance pass. The reported overshoot refers to manual jog input granularity, not a measured native controller overshoot or regulation-quality result. Manual mouse-click precision is not a hardware verification objective or a software acceptance criterion. The observation contributes independent reference evidence for subsequent software tests under the existing test-scope and fixture gates. Do not infer a new acceptance tolerance, lost steps, absolute positioning accuracy or project correctness from this observation. No project software was exercised and no named HIL test executed. No fixture or configuration changes.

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
