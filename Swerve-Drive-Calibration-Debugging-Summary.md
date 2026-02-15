During initial bring-up of the 2026 robot's swerve drivetrain, the team followed the
standard calibration procedure for the MK4i swerve modules. The calibration steps
themselves were executed correctly. The resulting behavior -- rapid shimmy/oscillation on
three of four turn motors (FL, FR, BL), with RR stable -- was not a calibration error. It
was caused by a combination of a subtle software bug inherited from the 2025 codebase and
a motor wiring inconsistency that had previously been hidden by that bug.

This document records the root causes, the debugging path, and the lessons learned so the
team has a clear reference going forward.

---

## Hardware Configuration

| Component          | Detail                                              |
|--------------------|-----------------------------------------------------|
| Swerve modules     | MK4i (Swerve Drive Specialties)                     |
| Drive motors       | NEO Vortex on REV SPARK Flex                        |
| Turn motors        | NEO on REV SPARK MAX                                |
| Turn encoders      | CTRE SRX Mag Encoder 1.2, wired to RoboRIO DIO via PWM (duty-cycle) |
| Gyro               | NavX-MXP                                            |

**Important note on encoders:** The turn encoders are NOT CANcoders. They do not appear on
the CAN bus and will never show up in Phoenix Tuner X. They are read through
`DutyCycleEncoder` on DIO ports 0-3. Use NetworkTables or Shuffleboard to read their
values during calibration -- not Phoenix Tuner X.

---

## Issue 1: The closestAngleCalculator Sign Bug

**Commit:** [`606d557`](https://github.com/BLlakers/2026_Official/commit/606d5579a365e2fb8f456def9c3302b89db6d879) -- replaced `closestAngleCalculator` with `MathUtil.angleModulus`
**Final fix commit:** [`4b7da7b`](https://github.com/BLlakers/2026_Official/commit/4b7da7bb47c059b6f2191a37f5a8693dbd4764ce) -- negated turn output to compensate for motor polarity

### What it was

The 2025 codebase contained a custom function called `closestAngleCalculator()` that
computed the shortest-path signed angle difference between the current encoder reading and
the desired angle. This function had a sign error in the branch that handles angular
differences greater than pi.

The relevant 2025 code:

```java
if (modDiff > Math.PI) {
    signedDiff = ((2 * Math.PI) - modDiff);
    if (desiredAngle > currentAngle)
        signedDiff = signedDiff * -1;
}
```

The direction check `desiredAngle > currentAngle` is performed on the raw unwrapped
angles, but the sign decision needs to account for the fact that the shortest path has
already been calculated via `(2*PI) - modDiff`. In certain quadrant combinations, this
produces a sign that is the opposite of the correct shortest-path direction.

### Why it appeared to work in 2025

The NEO turn motors on this robot spin in the opposite direction from what the encoder
reads as positive rotation. This means the motor and the encoder have opposite sign
conventions. When the control loop computes a positive error and sends a positive output,
the motor physically turns in the negative-encoder direction, which should make the error
worse -- creating an unstable feedback loop.

However, the sign bug in `closestAngleCalculator()` also inverted the error in certain
cases. Two inversions -- the motor polarity mismatch and the calculator bug -- canceled
each other out. The system appeared to work because the errors compensated for one another.

### Why it broke in 2026

During the 2026 code migration, `closestAngleCalculator()` was replaced with the correct
WPILib utility:

```java
double angleError = MathUtil.angleModulus(desiredAngle - currentAngle);
```

`MathUtil.angleModulus()` correctly normalizes the difference to [-pi, pi] and always
returns the shortest-path signed error. This removed the accidental sign compensation. The
motor polarity mismatch was now uncompensated, and the control loop became unstable: the
turn motor fought the encoder on every cycle, producing rapid oscillation.

### The fix

The turn motor output was negated in `SwerveModule.setDesiredState()`:

```java
this.turningMotor.set(-turnOutput);
```

This explicitly corrects for the motor-encoder polarity mismatch, rather than relying on a
bug to do it implicitly.

---

## Issue 2: RR Turn Motor Wiring Polarity

**Fix:** Hardware correction via REV Hardware Client (no code commit -- motor inversion burned to SPARK MAX flash)

### What it was

After applying the global negation fix, FL, FR, and BL immediately stopped oscillating.
However, RR -- which had been the only stable module before -- began oscillating.

This confirmed that RR's turn motor was physically wired with opposite polarity compared to
the other three modules. Before the fix, RR's motor happened to agree with the encoder sign
convention (no compensation needed), while the other three did not. After negating the
output globally, the situation reversed: the three modules were corrected, but RR was now
inverted.

### The fix

The RR turn motor polarity was corrected in the REV Hardware Client by toggling the
"Inverted" setting on RR's SPARK MAX and burning the configuration to flash. This aligned
all four turn motors to the same physical convention, and the single global negation in
code now works for all modules.

### Alternative approach (not taken)

A per-module `turnInverted` boolean flag in `SwerveModuleContext` was considered. This
would have allowed each module to specify its own turn motor sign in software. The team
chose the hardware fix instead because it eliminates the root inconsistency rather than
working around it in code.

---

## How Issues 1 and 2 Were Entangled

A natural question after debugging this is: was the real problem just the motor polarity
all along? If the SPARK MAX controllers had been configured with uniform polarity from the
start, would the 2025 `closestAngleCalculator` have worked fine?

The answer is no. The calculator bug and the polarity mismatch were two independent errors
that happened to cancel each other out. Fixing either one in isolation would have produced
oscillation -- just for different reasons:

| Motor polarity         | closestAngleCalculator (2025) | MathUtil.angleModulus (correct) |
|------------------------|-------------------------------|---------------------------------|
| Mismatched (as built)  | Works (two errors cancel)     | Oscillates (polarity error exposed) |
| Corrected (REV client) | Oscillates (sign bug exposed) | Works (no errors)               |

In 2025, the calculator's sign bug inverted the error direction in certain quadrant
combinations. The motor polarity mismatch also inverted the physical response. Two
inversions produced the correct net behavior -- the motor turned the right way despite both
the software and the wiring being individually wrong.

When the 2026 migration replaced the calculator with `MathUtil.angleModulus`, the software
side became correct, but the hardware polarity mismatch was still present. One inversion
remained, and the system oscillated. Negating the turn output (`-turnOutput`) corrected
for the polarity mismatch explicitly.

Had the team instead kept the old calculator and fixed only the motor polarity, the
calculator's sign bug would have been exposed and the system would have oscillated for the
opposite reason.

The key takeaway: `closestAngleCalculator` was never correct. It should not be reused
regardless of motor polarity configuration. `MathUtil.angleModulus` is the correct
implementation. Motor polarity should be verified independently by manually spinning each
turn motor in the REV Hardware Client and confirming that a positive input moves the
encoder reading in the positive direction.

---

## Issue 3: optimize() Flip-Flop Oscillation

**Commit:** [`321bf63`](https://github.com/BLlakers/2026_Official/commit/321bf63d9bb5868c0ec8cfdfac65164acc1f4709) -- introduced `lastAngle` tracking, single encoder read per cycle, removed `closestAngleCalculator`

### What it was

`SwerveModuleState.optimize()` is a WPILib method that decides whether to flip the desired
angle by pi and negate the speed (so the wheel takes the shorter path rather than rotating
more than 90 degrees). The decision depends on whether the angular difference exceeds 90
degrees.

The original code called `optimize()` against the live encoder reading each cycle:

```java
desiredState.optimize(getModulePosition().angle);
```

When the wheel sits near the 90-degree decision boundary, small encoder noise causes
`optimize()` to alternate between "flip" and "don't flip" on successive cycles. This
produces DesiredAngle values that alternate between two values pi apart at the loop rate,
which the turn motor cannot track.

### Telemetry evidence

Shuffleboard recordings showed:
- `(U)DesiredAngle` (raw kinematics output): stable at ~1.66 rad for all modules
- `DesiredAngle` (post-optimize): flipping between +1.66 and -1.48 at ~75% of cycles for FL, FR, BL
- RR: 0% flips (it was not near a decision boundary at that particular angle)
- `CurrentAngle` for affected modules: stuck at ~3.4 rad (195 degrees)

### The fix

`optimize()` is now called against the last committed angle rather than the live encoder:

```java
desiredState.optimize(this.lastAngle);
this.lastAngle = desiredState.angle;
```

Once a flip/no-flip decision is made, it persists until the kinematics angle changes
significantly, eliminating the flip-flop.

---

## Issue 4: Zero-Speed Deadband

**Commit:** [`606d557`](https://github.com/BLlakers/2026_Official/commit/606d5579a365e2fb8f456def9c3302b89db6d879) -- added `DESIRED_SPEED_DEADBAND` and early return guard

### What it was

When the commanded speed is exactly zero, `optimize()` can freely flip the angle by pi
because negating zero speed is still zero. There is no speed penalty to flipping, so the
optimization has no preference, and noise in the encoder reading can cause it to flip on
every cycle. The turn motor then oscillates at rest.

### The fix

A deadband was added to skip `optimize()` and stop both motors when the commanded speed is
near zero:

```java
private static final double DESIRED_SPEED_DEADBAND = 0.01;

if (Math.abs(desiredState.speedMetersPerSecond) < DESIRED_SPEED_DEADBAND) {
    this.driveMotor.set(0);
    this.turningMotor.set(0);
    return;
}
```

---

## Issue 5: Drive Motor Inversion Flags

**Commit:** [`606d557`](https://github.com/BLlakers/2026_Official/commit/606d5579a365e2fb8f456def9c3302b89db6d879) -- introduced per-module `inverted` flag in `SwerveModuleContext` (experimental values set during debugging)

### What it is

The `inverted` field in `SwerveModuleContext` controls only the drive motor direction (not
the turn motor). The 2025 code hardcoded `config.inverted(true)` for all four drive motors.
During 2026 debugging, the inversion flags were changed experimentally (FL=false, FR=true,
RL=false, RR=true).

This does not cause oscillation, but it causes incorrect driving direction: modules with
the wrong `inverted` flag will drive backward relative to what the kinematics expects when
the joystick is pushed forward.

### The fix (pending)

All four drive motors should be set to `inverted(true)` in `DrivetrainContext.java` to
match the known-working 2025 baseline. FL and RL need to be changed from `false` to `true`.

---

## How Turn and Drive Issues Interact in a Swerve System

In a swerve drivetrain, the turn and drive subsystems of each module are not independent
from the perspective of the overall system behavior. Although they are separate motors
controlled by separate logic, they are coupled through `SwerveModuleState.optimize()`:

1. **optimize() links turn angle and drive speed.** When optimize decides to flip the
   desired angle by pi, it also negates the drive speed. A bug that causes erratic flip
   decisions therefore affects both the turn motor (oscillating angle) and the drive motor
   (sign-flipping speed).

2. **Turn instability masks drive issues.** When turn motors are oscillating rapidly, it is
   impossible to assess whether the drive motors are spinning in the correct direction or at
   the correct speed. The drive motor behavior only becomes meaningful once the turn motors
   are stable.

3. **Drive motor inversion does not cause turn shimmy.** The `inverted` flag is applied via
   SPARK Flex configuration and only affects the drive motor. A wrong drive inversion will
   cause the wheel to drive backward but will not cause the turn motor to oscillate. These
   are genuinely independent in that direction.

4. **Turn motor polarity mismatch causes turn shimmy.** Unlike drive inversion (which is
   configured via SPARK Flex config), the turn motor output is set directly via
   `turningMotor.set()`. If the motor physically spins opposite to the encoder's positive
   direction, the proportional control loop becomes a positive feedback loop and oscillates.

The practical takeaway: always stabilize the turn motors first. Drive motor behavior cannot
be assessed until the wheels are pointing in stable, predictable directions.

---

## Debugging Timeline

All code changes occurred on branch `task/integration`.

| Step | Commit | Change | Result |
|------|--------|--------|--------|
| 1 | [`606d557`](https://github.com/BLlakers/2026_Official/commit/606d5579a365e2fb8f456def9c3302b89db6d879) | Replaced `closestAngleCalculator` with `MathUtil.angleModulus`; added zero-speed deadband; added `(U)DesiredAngle` telemetry | Fixed idle shimmy; driving shimmy persisted (motor polarity mismatch now uncompensated) |
| 2 | [`606d557`](https://github.com/BLlakers/2026_Official/commit/606d5579a365e2fb8f456def9c3302b89db6d879) | Same commit: introduced per-module drive `inverted` flag | Experimental; no effect on turn shimmy |
| 3 | [`321bf63`](https://github.com/BLlakers/2026_Official/commit/321bf63d9bb5868c0ec8cfdfac65164acc1f4709) | Switched to `ProfiledPIDController`; added `lastAngle` tracking; removed `closestAngleCalculator` | Drive motors stabilized (no flip-flop); turn motors still oscillating |
| 4 | [`4b7da7b`](https://github.com/BLlakers/2026_Official/commit/4b7da7bb47c059b6f2191a37f5a8693dbd4764ce) | Reverted to simple proportional control with `MathUtil.angleModulus`; negated turn output | FL, FR, BL fixed; RR began oscillating |
| 5 | _(hardware)_ | Corrected RR turn motor polarity in REV Hardware Client | All four modules stable |

---

## Lessons Learned

1. **A bug that cancels another bug looks like working code.** The 2025
   `closestAngleCalculator` had a sign error that happened to compensate for a motor
   polarity mismatch. Both issues existed for the entire 2025 season without symptoms.
   Fixing only one of them exposed the other.

2. **Calibration procedures assume correct software.** The team followed the calibration
   steps correctly. The shimmy was not a calibration error -- it was a software and wiring
   issue. If calibration produces unexpected behavior, do not assume the calibration is
   wrong. Investigate the control loop itself.

3. **Use WPILib standard utilities.** `MathUtil.angleModulus()` is a single correct line
   that replaces a 15-line custom function with a subtle bug. Prefer well-tested library
   functions over custom implementations for common math operations.

4. **Telemetry is essential for swerve debugging.** The Shuffleboard recording that showed
   DesiredAngle flipping between two values pi apart was the single most useful diagnostic
   artifact. Without it, the flip-flop behavior would have been very difficult to identify.
   Always log both the pre-optimize and post-optimize desired angles.

5. **Motor polarity is a physical property, not a calibration parameter.** If a motor spins
   the wrong direction relative to its encoder, no amount of offset tuning or gain
   adjustment will fix it. The control loop is fundamentally unstable. The symptom is rapid,
   high-frequency oscillation that persists regardless of gain values.

6. **Stabilize turn first, then assess drive.** In a swerve system, turn instability
   contaminates drive behavior through `optimize()`. Drive motor direction and speed
   cannot be meaningfully evaluated while the turn motors are oscillating.

7. **Check all four modules independently.** RR had opposite turn motor polarity from the
   other three. A fix that works for three modules may break the fourth. When testing motor
   direction changes, verify each module individually.

---

## Current State of SwerveModule.setDesiredState()

The final working implementation uses:
- Zero-speed deadband to prevent idle shimmy
- `lastAngle` tracking to stabilize `optimize()` decisions
- `MathUtil.angleModulus()` for correct shortest-path angle error
- Simple proportional control: `(error / 2pi) * 1.6`
- Negated turn output to match motor-encoder polarity convention
- All four turn motors aligned to the same physical polarity via REV Hardware Client
