# PoKeys57E HIL Fixture — Loopback v1

**Setup ID**: `pokeys57e-loopback-v1`  **Revision**: 1
**Device**: PoKeys57E  **Expected device ID**: unset while the fixture is draft; candidate ID 27295 pending HW-0 verification
**Transport**: Ethernet

---

> **As-wired update (2026-12-29, #149):** operator-reported wiring and supplied detail photographs are the current physical baseline. No independent electrical measurement or registered HIL test run is recorded. Operator-supplied GUI firmware readback and subsequent manual powered-motion observations are recorded in [the observation log](../../../docs/testing/pokeys57e-hil-observations.md). Revision 1 remains draft and non-runnable.
>
> **Historical provenance:** The wiring below is derived from the historical external configuration
> `zarfld/LinuxCnc_PokeysLibComp/DM542_XXYZ_mill/Pokeys57E_SimPins.hal`.
> That file supports the documented indexing convention but does not verify the
> present fixture wiring. The updated operator-reported connections below supersede historical physical assumptions. Physical continuity has not been independently
> confirmed. All loopbacks are marked `status: unconfirmed` in the YAML until
> verified by a continuity or controlled toggle test (HW-4).

---


## Operator-reported as-wired baseline — 2026-12-29

Source: operator's explicit pin-by-pin wiring inventory and detail photos, motor/encoder mapping confirmed by operator. This is installation evidence, not `HIL-observed` test-oracle evidence. Direction labels for loopbacks indicate intended test direction only; the mode must be verified before energizing.

| Physical connection | Wire color | Intended function |
|---|---|---|
| 1 → Encoder 1 A | green | Fast encoder 1 A |
| 2 → Encoder 1 B | white | Fast encoder 1 B |
| 5 → Encoder 2 A | green | Fast encoder 2 A |
| 6 → Encoder 2 B | white | Fast encoder 2 B |
| 7 → PoExtBus-CNC | not confirmed | shared axis enable (relocated from pin 1) |
| 9 → PoExtBus-CNC | not confirmed | external PE DATA |
| 11 → PoExtBus-CNC | not confirmed | external PE CLOCK |
| 51 | white visible at terminal | expected external PE LATCH; remote endpoint continuity not confirmed |
| 12 → 37 | violet | Y Limit− |
| 13 → 38 | grey | Y Home |
| 14 → 39 | white | Z Limit− |
| 15 → 40 | black | Z Home; conflicts with FE3 A |
| 17 → 41 | black | PWM6/ADC |
| 18 → 42 | white | PWM5/ADC |
| 19 → 43 | grey | PWM4/ADC |
| 20 → 44 | violet | PWM3/ADC |
| 21 → 45 | blue | PWM2/ADC (additional connection) |
| 23 → 28 | green | X Limit− |
| 24 → 29 | yellow | X Home |
| 25 → 30 | orange | X2 Limit− |
| 26 → 31 | red | X2 Home |
| 27 → 32 | brown | spare loopback (connected, not in runnable scope) |
| 33 → 52 | blue | emergency input simulation; historical INI selects 54 |
| 3, 4, 8, 10, 16 | — | explicitly reported unconnected |

All other terminals and supply connections are unconfirmed unless otherwise noted. Pin 53 remains reserved; no physical wire is asserted. Do not infer free pins from omissions. Index inputs 9/11/27 must remain disabled while used for PE/loopback. Pin 15 is occupied by Z Home; adding FE3 requires a deliberate wiring change. The fast-encoder configuration may enable the three decoder pairs as a group (protocol 0xCE). Before enabling FE1/2, verify whether FE3 also claims pins 15/16; keep both endpoints of 15→40 high impedance/input and exclude that loopback while fast encoders own pin 15. Do not silently run HIL-010 and HIL-030 with conflicting pin modes. If mode separation cannot be established, stop and seek approval for a wiring/fixture revision. UFE inputs 12/13 are occupied by loopbacks.

### Motion inventory and coverage

- PoKeys57E + PoExtBusOC16-CNC, three PoStep-family drivers and three stepper motors. Purple driver marked PoStep25-256 V1.00; other driver revisions, step angles, currents, microstep settings and supply voltages remain unverified.
- Two LPD3806-600BM-G5-24C encoders, nominal 600 P/R per channel, direct mechanical coupling. Verify actual quadrature resolution and output levels; proposed 5–24 V supply range and NPN open collector are secondary-source specifications, not measured hardware. Red Vcc, black 0 V, green A, white B, G shield per encoder label. Actual encoder supply, common ground, pull-ups, shield termination and short-circuit/current protection are unconfirmed.
- Motor 1 ↔ encoder 1; motor 2 ↔ encoder 2; motor 3 has no encoder. This is physical motor identification, not a confirmed zero-based PEv2/HAL axis map. Verify actual mapping by bounded one-axis movements.
- External PE supports up to eight internal axes: validate the configured/enabled axes, raw status and HAL export before assuming all eight are exercised. Three physical motor channels exist; two have measured feedback. Internal PE position is not physical shaft measurement.

| Capability | PEv2 internal (up to 8) | Physical motors (3) | Encoder-coupled motors (2) |
|---|---|---|---|
| Command/state/position/buffer | Candidate for all configured axes | Yes, after verification | Yes, after verification |
| Physical shaft movement | Not established by internal position | Can observe | Can measure |
| Independent shaft displacement/direction | No | Only coupled axes | Candidate |
| Following error / lost-step detection | No independent measurement | Only coupled axes | Candidate after calibration |

**Temporary diagnostic wiring (2026-12-29):** the operator connected PEv2 axis 2 (Y) through the purple PoStep25-256 to Motor 2 / Encoder 2 and observed bidirectional physical motion and signed raw encoder feedback. Do not treat this temporary allocation as the original three-driver wiring or a verified HAL map. See the [dated observation log](../../../docs/testing/pokeys57e-hil-observations.md#dated-operator-reported-pev2-open-loop-motion-and-encoder-2-scaling--2026-12-29-pr-150) for screenshots transcribed, driver-polarity hypothesis, candidate scale and measured residuals. The actual motor part number, encoder multiplier and independent revolution calibration remain pending.

The operator-reported wiring is not a permission to execute tests. All existing verification and motion gates remain unchanged.


## Pin numbering invariant

PoKeys57E physical pin numbers are 1-based. HAL channel indices are 0-based.

```
Physical Pin N  →  HAL channel N−1
Physical Pin 23 →  pokeys.0.digout.22.out   documented in the historical configuration; not independently verified on this fixture
Physical Pin 12 →  pokeys.0.digout.11.out   documented in the historical configuration; not independently verified on this fixture
```

Do not treat physical pin numbers and HAL channel indices as interchangeable.

---

## Digital loopback wiring

| ID | Physical out | Physical in | HAL output | PEv2 logical input | INI active? |
|---|---|---|---|---|---|
| x-limit-negative | 23 | 28 | `digout.22.out` | `PEv2.0.digin.LimitN.in` | Yes — limit-minus |
| x-home | 24 | 29 | `digout.23.out` | `PEv2.0.digin.Home.in` | Yes |
| x2-limit-negative | 25 | 30 | `digout.24.out` | `PEv2.6.digin.LimitN.in` | Yes — limit-minus |
| x2-home | 26 | 31 | `digout.25.out` | `PEv2.6.digin.Home.in` | Yes |
| y-limit-negative | 12 | 37 | `digout.11.out` | `PEv2.1.digin.LimitN.in` | Yes — limit-minus |
| y-home | 13 | 38 | `digout.12.out` | `PEv2.1.digin.Home.in` | Yes |
| z-limit-negative | 14 | 39 | `digout.13.out` | `PEv2.2.digin.LimitN.in` | Yes — limit-minus |
| z-home | 15 | 40 | `digout.14.out` | `PEv2.2.digin.Home.in` | Yes |

HAL pin prefix for all: `pokeys.0.`

**Inversion**: The INI enables inversion for X and X2 LimitN and Home inputs.
Test raw electrical state (`digout.NN.out` / raw digin) and PEv2 logical state
(`PEv2.N.digin.LimitN.in`) **separately**.

**Positive limits**: The current INI disables positive limits for X, X2, Y, Z.
Do not test positive limit behavior in v1.

---

## Pin capabilities relevant to declared loopbacks

| Physical pin | GPIO | Counter | Fast Encoder | LCD/Matrix | PEv2 function |
|---|---|---|---|---|---|
| 12 | I/O | — | UFE B | — | — |
| 13 | I/O | — | UFE index | — | — |
| 14 | I/O | — | — | — | — |
| 15 | I/O | 15 | FE3 A | — | — |
| 23 | I/O | 23 | — | LCD primary D7, Matrix LED 2 DATA | — |
| 24 | I/O | 24 | — | LCD primary D6, Matrix LED 2 LATCH | — |
| 25 | I/O | 25 | — | LCD primary D5, Matrix LED 2 CLOCK | — |
| 26 | I/O | 26 | — | LCD primary D4 | — |
| 28 | I/O | 28 | — | LCD R/W | — |
| 29 | I/O | — | — | LCD RS | — |
| 30 | I/O | — | — | LCD E | — |
| 31 | I/O | — | — | LCD secondary D7 | — |
| 37 | I/O | — | — | — | ext-gen dedicated-I/O / PoExtBus latch |
| 38 | I/O | — | — | — | integrated PE DIR X / ext-gen dedicated-I/O |
| 39 | I/O | — | — | — | integrated PE DIR Y |
| 40 | I/O | — | — | — | integrated PE DIR Z |

Source: PoKeys57 user manual. Alt functions for pins 38–40 apply only when the
**integrated** pulse generator is selected; they are ordinary GPIO with the
OC16-CNC external generator.

---

## Reserved pins (must not be used by HIL tests)

| Physical pin | Function | Reason |
|---|---|---|
| 7 | Shared motor enable | Relocated per operator; configuration/readback pending |
| 9 | PE external DATA | OC16-CNC reserved |
| 11 | PE external CLOCK | OC16-CNC reserved |
| 51 | PE external LATCH | OC16-CNC reserved |
| 52 | PE emergency input | EXCLUDED — see HW-1/HW-2 |
| 53 | PE charge-pump output | Reserved |
| 1, 2 | Fast Encoder 1 A/B | Encoder feedback path |
| 5, 6 | Fast Encoder 2 A/B | Encoder feedback path (HW coupling: both must match direction simultaneously) |

---

## Excluded capabilities (not in v1 scope)

| Capability | Reason excluded |
|---|---|
| Emergency loopback (Pin 33 → Pin 52) | Operator confirms wiring to 52; HW-1 electrical verification and HW-2 parameter semantics/readback remain open (historical INI says 54). |
| PWM → ADC loopback | Requires verified RC low-pass filter for analog duty measurement (4.7 kΩ + 1 µF proposed); actual presence unconfirmed. Pin 21→45 is added to the reported inventory only. |
| PE → fast encoder feedback | Enable wire moved to pin 7; HW-3 remains open until parameter semantics, configuration and safe enable behavior are verified. See staged HIL-030 plan below. |

---

## Open hardware questions

| ID | Question | Blocking |
|---|---|---|
| HW-0 | Confirm actual PoKeys57E identity and firmware version | Fixture identity and activation |
| HW-1 | Operator reports Pin 52; independently verify continuity to 52 and reconcile historical Pin 54 INI. | Emergency tests |
| HW-2 | Is `PEv2_EmergencyInputPin` a physical pin number or API index? | Emergency tests |
| HW-3 | Verify enable relocation to pin 7 by continuity, configuration/readback (physical pin vs API index), polarity, startup/disable and restoration; pins 1/2/5/6 must remain inputs. | PE/encoder tests |
| HW-4 | Physical continuity of all declared loopback pairs confirmed? | All loopbacks |
| HW-5 | Polarity/pull-up configuration of loopback endpoints? | Polarity fields in YAML |

Historical infrastructure issue #138 is closed; #149 records the documentation update. Hardware qualification remains outstanding.

---


## HIL-030 — staged motion qualification (planned; not executable in this draft)

December acceptance (operator clarification, 2026-12-29): one encoder-coupled physical axis demonstrates repeatable signed command/PEv2 pulse-position delta versus independently acquired encoder-count delta, with safe restoration. Absolute shaft angle, mechanical home and absolute counts/pulses per revolution are not acceptance requirements for this functional pulse-out/pulse-in test; they are optional calibration for a future position-in-physical-units requirement. Second axis is additional capacity. Do not attach full LinuxCNC machine stack to primitive tests. Follow the HIL-TDD skill, all fixture gates and the result schema; no motion or pulse engine operation while draft. Establish quantitative tolerances, speed/acceleration and travel/time bounds before executing; no invented PASS thresholds. Unverified behavior requires a bounded, separately authorized discovery observation under a verified fixture, not a fabricated Red result.

Preconditions: independently confirm wiring continuity, series protection where required, supply polarity and measured A/B LOW/HIGH with isolated encoder test and appropriate pull-ups (never pull to 12/24 V), common GND, actual pin ownership, driver enable safe state, device identity/firmware, mapping, HAL names, encoder configuration and index disabled, FE3/pin-15 ownership conflict resolved for the selected mode, physical clearance and independent motor-power cutoff. Do not energize any loopback whose destination mode is unknown. Use exclusive lock and record restoration even on failure. Read back driver/encoder settings and PE units/direction, confirm safe motor current and operating envelope before executing; absolute motor step angle or per-revolution calibration is not a prerequisite for the relative count oracle. The oracle must come from the independent official-utility reference observations, not from the software under test.

| ID | Planned test | Expected observable (after prerequisite verification) |
|---|---|---|
| HIL-030-01 | Set/read encoder configuration (FE1/2, direction, x4, index off) | Readback matches requested settings; no GPIO output contention |
| HIL-030-02 | Manual rotation, motor power disabled | Counts change on selected encoder only; signed direction established (mechanical revolution calibration optional) |
| HIL-030-03 | Minimal bounded single-axis move, independent encoder acquisition | Selected physical motor/encoder moves; other channel unchanged within documented tolerance |
| HIL-030-04 | Forward/reverse and sign | PE and normalized encoder delta agree in direction |
| HIL-030-05 | Known PE pulse-position delta versus encoder delta | Signed count delta agrees with independently established pulse/count ratio (candidate +1.5 on axis 2/FE2) within agreed tolerance |
| HIL-030-06 | Opposite-signed relative pulse move | Both legs independently satisfy the pulse/count relation and net counter delta returns within documented tolerance; no mechanical home or absolute angle required |
| HIL-030-07 | Repeat bounded moves | Record repeatability and residual; no unexplained count discontinuities |
| HIL-030-08 | Two-axis motion | Independent FE1/2 deltas and PE axis mapping agree; no cross-talk |
| HIL-030-09 | Bounded speed/load sweep | Record encoder count error, update cadence and PE behavior; stop at first limit/unsafe behavior |
| HIL-030-10 | Verify motor disabled; bounded command only if safe and permitted | No physical motor motion; report PE internal state separately; do not infer physical position from PE |

Steps 01–07 plus cleanup constitute the proposed first-axis baseline; 08–10 are follow-on qualification, not substitutes for the original one-axis objective. Test IDs are planned, not implemented. PEv2 internal status/position on configured axes including unpopulated outputs can be exercised separately but never proves physical motion.

### Calibration and independent oracle

For a directly coupled encoder, let motor step angle be alpha degrees, microstep divisor M, encoder cycles per revolution PPR, quadrature multiplier Q. Then:

```text
step_pulses_per_rev = (360 / alpha) * M
encoder_counts_per_rev = PPR * Q
expected_encoder_delta = delta_step_pulses * encoder_counts_per_rev / step_pulses_per_rev
error_counts = signed_measured_encoder_delta - expected_encoder_delta
```

Use signed counts normalized to the confirmed mechanical direction; compare deltas from a common baseline, account for quantization, settling, time alignment and wrap. Use PE position delta as pulse delta only after confirming units and behavior; verify physical pulse count independently when necessary. Example (not fixture settings): 1.8 degrees, 1/16, 600 PPR and x4 → 3200 step pulses/rev, 2400 counts/rev, 0.75 counts/pulse. Do not fit the tolerance or ratio to the outcome of the software under test. For the December functional test, the independently established official PoKeys Configuration reference series supports the signed ratio +1.5 encoder counts per PE position unit for temporary axis 2/FE2; recheck it with settled sample pairs and configuration readback before adopting it as the fixed test oracle. For each leg use the signed difference from its own baseline: expected encoder delta = 1.5 × delta PE pulse-position. Compare command, PE delta and independent raw encoder delta separately. A common digital baseline is sufficient; it is not an absolute mechanical position. Absolute pulses/counts per revolution and shaft-angle calibration remain optional for a future physical-units test. A published PE internal position is not itself a measured electrical STEP edge count; do not claim electrical pulse-train verification unless separately measured.

Record commanded position, PE internal CurrentPosition, measured encoder count, actual settings, timestamp/sample cadence, signed normalized error, axis mapping, measured voltages, expected/observed results, tolerance source, abort reason and cleanup/readback. Use the observation template and result schema. Count loss and mechanical missed steps are not automatically distinguishable; investigate coupling, driver, quadrature acquisition, and timing.

Native PEv2 closed-loop **interface usage** is a potential later functional scope; regulation itself is explicitly outside PoKeysHAL/PoKeysLibComp scope (operator clarification, 2026-12-29). PoKeys firmware owns the control algorithm and regulation. Project tests cover documented configuration/parameter mapping and readback, invocation of supported native functions, response/status propagation, independent encoder acquisition/export and correct unit conversion using the official-tool reference ratio (+1.5 counts/PE unit for temporary axis 2/FE2). Relative feedback can be normalized by dividing encoder delta by 1.5; absolute shaft angle or per-revolution calibration is not required for these interface tests. Do not validate controller dynamics, tuning, stability, correction trajectories, following-error performance or regulation quality as project acceptance criteria; do not implement a host controller. Physical response may be observed as integration evidence, not proof of the firmware regulator's quality. Independently confirm native function availability and protocol semantics before exercising them; PEv2 MPG encoder mapping is a command input, not proof of native feedback control, and must not be used as an assumed feedback loop. Fixture operating-envelope, independent cutoff, restoration and all hardware safety gates still apply. See [PoKeys PEv2 manual](https://www.poscope.com/wp-content/uploads/downloads/Pokeys/Manuals/PoKeys%20Pulse%20engine%20v2%20-%20user%20manual.pdf) and [PoKeys protocol specification](https://www.poscope.com/wp-content/uploads/downloads/Pokeys/Manuals/PoKeys%20-%20protocol%20specification.pdf).


## Safety rules

- Before any test, drive each source channel to its fixture-defined `safe_logical_value` and verify the corresponding `expected_safe_physical_level`.
- Acquire exclusive fixture lock before changing any output.
- Restore each source channel to its fixture-defined safe state after every test, even on failure.
- A series resistor (~1–4.7 kΩ) per GPIO loopback is required for unattended automated loopback tests to limit current if a test defect configures both endpoints as opposing outputs.
- Exactly one endpoint must be configured as an active output at any time.
