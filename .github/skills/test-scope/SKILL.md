---
name: test-scope
description: >-
  Define and review verification scope for PoKeysHAL/PoKeysLibComp integration
  with native PoKeys functions. Use before designing or reviewing tests,
  acceptance criteria, motion HIL or failure attribution.
---

# Test Scope — PoKeys integration

## Responsibility boundary

The project configures and uses native PoKeys device functions through the
documented protocol and exposes their data and status to LinuxCNC/HAL.
The device firmware retains ownership of its native motion controller and
any supported native closed-loop regulation. Do not design or implement a
host-side regulator as part of this integration.

In scope, where required by the approved requirement:

- Correct supported parameter mapping, axis/encoder selection, indexing,
  units, signedness, validation, write and readback semantics.
- Correct invocation of native device functions, command and response
  encoding, state/status/error handling, and HAL data propagation.
- Project-owned transport, async scheduling, RT behavior, timing,
  recovery, safe-state handling and cleanup.
- Observable end-to-end operation sufficient to establish that the project
  is using the configured native function correctly.

Outside project acceptance scope unless explicitly added by an approved
requirement:

- Validation of native regulator algorithms, tuning, stability, correction
  dynamics, following-error performance, trajectory quality or control-loop
  bandwidth. No independent reimplementation of native regulation.
- Qualification of the motor, driver, mechanical load or native firmware
  performance envelope as products; their limits constrain the fixture.
- Absolute shaft position, mechanical zero, independently calibrated
  pulses/counts per revolution or physical-unit accuracy when the
  requirement is only relative pulse/count behavior.

## Test design gate

1. Identify the requirement, system under test, ownership boundary, and
   observable interface behavior. Select the applicable test layers.
2. Establish the expected result from the protocol specification or an
   independently verified baseline. Record the oracle, fixture revision,
   configuration, preconditions, tolerance and applicable operating envelope
   before executing an acceptance test.
3. Exercise the project-owned interface without extending the acceptance
   criterion to native controller quality. Native function availability and
   semantics must be confirmed; do not assume closed-loop support or confuse
   MPG jog configuration with encoder feedback.
4. Distinguish project defects, independently reproduced external behavior,
   and insufficient evidence. An observation reproduced by the official
   PoKeys utility without project software is external baseline evidence;
   it does not by itself identify the exact limiting external component
   or prove the project's implementation correct.
5. Apply the existing [HIL result schema](../hil-tdd/references/result-schema.md).
   A blocked or unexecuted requirement is not PASS. Do not remove required
   tests or weaken tolerances simply to achieve Green.

## Relative motion and encoder feedback

For an incremental interface requirement, the independently established
signed ratio r = delta encoder counts / delta PE position units is a
sufficient computational calibration. Use a common incremental reference,
check each bounded nonzero movement in both directions individually, and
sample settled observations. Check feedback readback and unit conversion
(delta encoder counts / r), not regulator performance. Do not infer measured
STEP edges from a theoretical/internal PE position counter; do not substitute
that counter for independently acquired encoder data.

The fixture-specific candidate ratio and its evidence limitations belong in
[the observation log](../../../docs/testing/pokeys57e-hil-observations.md),
not in generic test guidance. Reconfirm configuration and ratio before using
them as an acceptance oracle; choose tolerances from the approved requirement
and evidence. No universal ratio, absolute position requirement, or hardware
speed limit is implied.

For supported native closed-loop functions, verify parameterization/readback,
function invocation, documented status and feedback mapping. Functional
observations establish interface use; they do not qualify the native
control loop's response, accuracy, stability or tuning.

## Safety and evidence

All existing [HIL-TDD gates](../hil-tdd/SKILL.md), exclusive access, fixture
identity/configuration, verified operating limits, motion authorization,
safe states and restoration still apply. This skill does not authorize
hardware operation or waive applicable project-owned tests, including
measured RT/timing requirements. Report the exact evidence and remaining
gaps using the existing formats and status vocabulary.
