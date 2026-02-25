- **Date:** 2026-02-24
- **Robot:** BL Lakers 2026 FRC Robot — Team 2534
- **Component:** Back Left (BL) swerve module turn motor (NEO)
- **Status:** Motor replaced; root cause analysis complete

---

## 1. Event Description

The robot was placed on blocks for a calibration session. All four swerve modules were being tuned. The back left (BL) module was observed slowly spinning continuously rather than holding a target angle — an early warning sign that was not acted upon.

When the driver increased the drive speed input, the BL turn motor began spinning continuously and uncontrollably in one direction. The other three modules behaved normally. The BL turn motor began emitting smoke shortly thereafter and was declared failed. The motor has been physically replaced.

---

## 2. Contributing Commits

### `b7851e114f` — *"redid encoder offset constants, increased max speed, and changed P turning error"*  (2026-02-17)

This commit introduced two changes directly relevant to the failure:

#### 2a. P gain increase: `× 1.6` → `× 3`  (`SwerveModule.java`)

The turn control formula is a manual open-loop proportional controller:

```java
double angleError = MathUtil.angleModulus(desiredState.angle.getRadians() - currentAngle.getRadians());
double turnOutput = (angleError / TOTAL_ROTATIONAL_RANGE) * 3;  // was 1.6
this.turningMotor.set(-turnOutput);
```

`MathUtil.angleModulus` clamps `angleError` to `[-π, π]` (max ±180°). The saturation math before and after the change:

| Gain | Max possible output | Saturates at 100% when error exceeds |
|------|--------------------|-----------------------------------------|
| 1.6  | `(π / 2π) × 1.6 = **0.80**` (80%) | Never — 80% is the hard ceiling |
| 3.0  | `(π / 2π) × 3.0 = 1.5` → clamped to **100%** | **~120°** |

**Before this change, the turn motor could never be driven above 80% output by the proportional controller, regardless of angle error.** After the change, any error exceeding 120° saturates the motor at 100% for as long as the error persists.

Additionally, note that the comment on line 190 still reads *"gain of 1.6"* — it was not updated when the value was changed, suggesting this was an experimental change that was not formally validated.

#### 2b. `maxSpeed` increase: 12.5 ft/s → 14.25 ft/s (`DrivetrainContext`)

At the time of the commit, `DrivetrainContext` had a single `maxSpeed` field that was used both for:
1. Scaling drive kinematics (how fast the robot can translate)
2. Computing `getMaxTurnAngularSpeed()`, which feeds `SwerveDriveCommand` to scale the driver's rotation input

Raising this value increased the angular velocity commanded to the drivetrain by ~14%, meaning the driver's rotation stick produced more aggressive module angle demands per unit input.

There was also a latent inconsistency: `SwerveModule.DRIVE_MAX_SPEED` remained hardcoded to 12.5 ft/s, meaning any wheel speed requested above 12.5 ft/s would silently overflow to 100% drive motor output. *(This has since been corrected by splitting the field into `driveMotorMaxSpeed` and `turnMotorMaxSpeed`.)*

---

### `e6722f7ed8` — *"adjust swerve position constants for 110"*  (2026-02-23)

Reduced all module location radii from 0.285 m to 0.2533 m:

```
SMBackLeftLocation: (-0.285, 0.285) → (-0.2533, 0.2533)
```

`getMaxTurnAngularSpeed()` divides `maxSpeed` by the norm of `SMBackLeftLocation`. The smaller radius increases the computed `maxTurnAngularSpeed`:

| State | maxSpeed (ft/s) | Norm (m) | maxTurnAngularSpeed (rad/s) |
|-------|----------------|----------|-----------------------------|
| Before `b7851e1` | 12.5 (3.81 m/s) | 0.4031 | **9.45** |
| After `b7851e1` only | 14.25 (4.34 m/s) | 0.4031 | **10.78** |
| After both commits | 14.25 (4.34 m/s) | 0.3582 | **12.12** |

Cumulatively, the two commits raised the maximum robot rotation speed fed to kinematics by **~28%**, increasing the angle correction demands placed on all four turn motors during driver rotation inputs.

---

## 3. Root Cause Analysis

The failure was caused by the **convergence of a pre-existing hardware condition and two software changes** that together raised the thermal load on the BL turn motor beyond its sustainable limit.

### 3a. Pre-existing hardware condition (primary trigger)

The BL module was observed **slowly and continuously spinning** before the driver increased speed. This is definitive evidence of a module that could not converge on a target angle. Likely causes include:

- Incorrect or drifted absolute encoder offset for the BL module
- Intermittent/noisy PWM encoder signal on the BL DIO channel
- Mechanical binding or friction preventing the module from reaching its target

With the old gain of 1.6, this persistent error would have produced a continuous motor output of at most **0.8 × (error fraction)** — uncomfortable, but potentially not immediately destructive on its own.

### 3b. P gain change removed the 80% output ceiling (amplifier)

With gain changed to 3, a persistent angle error of 120° or more causes **100% continuous turn motor output**. The NEO motor at 100% output and near-zero rotational speed (stalled or near-stalled against a bad encoder) draws significantly elevated current — potentially approaching stall current (~80–100 A before protection). Without any software or hardware current limiting configured on the turn motor SPARK MAX, there was **no mechanism to reduce or interrupt this current draw**.

### 3c. Speed increase raised correction demands (accelerant)

When the driver increased the drive speed, kinematics began commanding larger, faster wheel angle corrections across all modules. For the three healthy modules this was normal operation. For the BL module — which was already fighting a persistent error — the demanded target angle shifted substantially, driving the error well past 120° and locking the motor at 100% output. The motor could not recover, could not converge, and sustained maximum current draw until thermal failure.

### 3d. No hardware or software current protection (absence of last-resort safeguard)

A search of the codebase confirms **no `smartCurrentLimit` or `secondaryCurrentLimit` is configured on any turn motor SPARK MAX**. The drive motors receive a full `SparkFlexConfig` (including `IdleMode.kBrake`), but `assembleTurnMotorConfig()` does not exist — the turn motor is configured solely by `kResetSafeParameters` defaults. REV's default smart current limit for a SPARK MAX with a NEO is not guaranteed to be appropriately sized for this application at sustained near-stall operation.

---

## 4. Recommended Remediations

### P1 — Add turn motor current limiting *(critical — implement before next powered test)*

The turn motor SPARK MAX must have a smart current limit configured. This is the single most important protection against a recurrence. A value of 20–30 A is appropriate for swerve turn motors; it will not impair normal operation but will prevent thermal runaway during fault conditions.

```java
// In a new assembleTurnMotorConfig() method in SwerveModule.java:
SparkMaxConfig config = new SparkMaxConfig();
config.idleMode(IdleMode.kBrake);
config.smartCurrentLimit(25);          // sustained limit
config.secondaryCurrentLimit(40);      // instantaneous spike limit
```

The turn motor should then be configured analogously to the drive motor, with `.configure(...)` called in the constructor.

### P2 — Clamp turn output to a safe maximum *(high priority)*

Even with hardware current limiting, a software output cap provides an additional layer of protection and makes behavior more predictable:

```java
double turnOutput = MathUtil.clamp((angleError / TOTAL_ROTATIONAL_RANGE) * 3, -0.6, 0.6);
```

A 60% cap still provides fast, responsive turning under normal conditions and would have kept the motor significantly cooler during the fault.

### P3 — Reconcile the P gain and its comment *(medium priority)*

The comment on `SwerveModule.java:190` still reads *"gain of 1.6"* while the code uses 3. Either:
- **Revert to 1.6**, which was the validated 2025 value and naturally caps output at 80%, or
- **Retain 3** with a documented rationale, updated comment, and confirmed safe behavior under the new output clamp from P2.

The gain should not remain at 3 without the output clamp from P2 in place.

### P4 — Investigate the BL encoder health before returning to practice *(required)*

The slow-spinning behavior before the event indicates the BL module's encoder or offset may still be incorrect on the replacement motor. Before the next drive session:

1. Verify `blTurnEncoderOffset` (currently `6.056`) against a fresh physical measurement with the replacement motor installed.
2. Check the BL PWM encoder cable and DIO channel connection for secure seating and absence of damage.
3. On first enable, observe `Drivetrain/Swerve Module/Back Left/Turn/AngleError` in telemetry — at rest with zero driver input, this value should be near 0. A sustained non-zero value indicates the offset or encoder is still wrong.

### P5 — Monitor `Turn/OutputPercent` telemetry during calibration *(process)*

All six turn telemetry values are already published at `TelemetryLevel.MATCH`:

```
Drivetrain/Swerve Module/<name>/Turn/OutputPercent
Drivetrain/Swerve Module/<name>/Turn/AngleError
```

During any future calibration session on blocks, these values should be on a visible dashboard widget. A turn motor running at sustained output above ~30% at zero commanded speed is an immediate flag to stop and investigate before increasing speed.

---

## 5. Summary

| Factor | Contribution |
|--------|-------------|
| Persistent BL angle error (encoder/offset issue) | Root trigger — module could not converge |
| P gain 1.6 → 3 (`b7851e1`) | **Primary amplifier** — raised max continuous output from 80% to 100% |
| maxSpeed 12.5 → 14.25 ft/s (`b7851e1`) + module radius reduction (`e6722f7`) | Secondary amplifier — increased rotation demand by ~28% |
| No turn motor current limiting | Missing safeguard — allowed motor to run at stall-adjacent current indefinitely |

Both commits contributed. The P gain change in `b7851e1` is the most directly responsible code change. With the old gain of 1.6, the same hardware fault would have produced at most 80% sustained output — potentially survivable long enough to notice and stop. With gain 3 and no current protection, the motor had no path to survival once the fault occurred and speed was increased.
