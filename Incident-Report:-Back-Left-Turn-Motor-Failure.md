# Incident Report: Back Left Turn Motor Failure
**Date:** 2026-02-24
**Robot:** BL Lakers 2026 FRC Robot — Team 2534
**Component:** Back Left (BL) swerve module turn motor (NEO)
**Status:** Motor replaced; root cause analysis complete; primary remediations applied

---

## 1. Event Description

The robot was placed on blocks for a calibration session. All four swerve modules were being tuned. The back left (BL) module was observed slowly spinning continuously rather than holding a target angle — an early warning sign that was not acted upon.

When the driver increased the drive speed input, the BL turn motor began spinning continuously and uncontrollably in one direction. The other three modules behaved normally. The BL turn motor began emitting smoke shortly thereafter and was declared failed. The motor has been physically replaced.

---

## 2. Contributing Commits

### `b7851e114f` — *"redid encoder offset constants, increased max speed, and changed P turning error"* (2026-02-17)

This commit made three changes relevant to the failure.

#### 2a. P gain increase: `× 1.6` → `× 3` (`SwerveModule.java`)

The turn control is a manual open-loop proportional controller:

```java
double turnOutput = (angleError / TOTAL_ROTATIONAL_RANGE) * 3;
```

`MathUtil.angleModulus` clamps `angleError` to `[-π, π]` (max ±180°). The effect of the gain change on maximum possible output:

| Gain | Max possible output | Saturates at 100% when error exceeds |
|------|--------------------|-----------------------------------------|
| 1.6  | `(π / 2π) × 1.6 = **0.80**` (80%) | Never — 80% is the hard ceiling |
| 3.0  | `(π / 2π) × 3.0 = 1.5` → clamped to **100%** | **~120°** |

With the old gain, the turn motor could never be driven above 80% output by proportional control alone, regardless of error magnitude. With gain 3, any error exceeding 120° saturates the motor at 100% for as long as the error persists. This is the most direct software cause of the failure.

#### 2b. `maxSpeed` increased: 12.5 ft/s → 14.25 ft/s (`DrivetrainContext`)

At the time of this commit, `DrivetrainContext` had a single `maxSpeed` field that served two distinct purposes:

1. **Drive kinematics** — the maximum translational speed passed to `SwerveDriveCommand` and `desaturateWheelSpeeds`
2. **Turn angular speed** — the numerator in `getMaxTurnAngularSpeed()`, which scales the driver's rotation input

These two purposes call for different values. The drive motors are NEO Vortex (SparkFlex) and can sustain 14.25 ft/s. The turn motors are NEO (SparkMax) and their safe operating speed corresponds to 12.5 ft/s. When the commit raised the single shared value to match the faster drive motor, it inadvertently increased the maximum robot rotation speed commanded to all four turn motors by ~14%.

#### 2c. `DRIVE_MAX_SPEED` inconsistency

`SwerveModule` contained a hardcoded `DRIVE_MAX_SPEED = 12.5 ft/s` static constant used to convert `desiredState.speedMetersPerSecond` into a motor percent output. Because kinematics was now producing wheel speeds up to 14.25 ft/s, the module-level calculation would overflow to values above 1.0 at high commanded speeds, silently clamping the drive motor to 100% at only ~87% of max speed. This was a secondary effect not directly involved in the turn motor failure.

---

### `e6722f7ed8` — *"adjust swerve position constants for 110"* (2026-02-23)

Reduced all module location radii: `0.285 m → 0.2533 m`.

`getMaxTurnAngularSpeed()` divides `maxSpeed` by `SMBackLeftLocation.getNorm()`. The smaller radius increases the computed angular speed:

| State | `maxSpeed` | Norm | `maxTurnAngularSpeed` |
|-------|-----------|------|-----------------------|
| Before `b7851e1` | 3.81 m/s | 0.4031 m | **9.45 rad/s** |
| After `b7851e1` only | 4.34 m/s | 0.4031 m | **10.78 rad/s** |
| After both commits | 4.34 m/s | 0.3582 m | **12.12 rad/s** |

Across the two commits, the maximum robot rotation speed fed to kinematics grew by **~28%**, increasing the angle correction demands placed on all four turn motors under driver rotation inputs.

---

## 3. Root Cause Analysis

The failure was the convergence of a pre-existing hardware fault with two software changes that raised the thermal load on the BL turn motor beyond what it could sustain.

### 3a. Pre-existing hardware condition (trigger)

The BL module's slow, continuous spin before the driver increased speed is definitive evidence the module could not converge on a target angle. Likely causes include an incorrect absolute encoder offset for BL, an intermittent or noisy PWM encoder signal on the BL DIO channel, or mechanical binding. The other three modules were not affected.

With the old gain of 1.6, this persistent error would have produced a continuous turn motor output of at most 80% — high but potentially not immediately destructive.

### 3b. P gain change removed the 80% output ceiling (amplifier)

With gain 3, a persistent angle error above 120° drives the turn motor to 100% continuous output. A NEO at 100% output while near-stalled (fighting a bad encoder) draws significantly elevated current — potentially approaching stall current (~80–100 A). No `smartCurrentLimit` was configured on the turn motor SPARK MAX, so nothing interrupted this current draw.

### 3c. Speed increase raised rotation demands (accelerant)

When the driver increased drive speed, kinematics began demanding larger, faster wheel angle corrections. For the three healthy modules this was within normal operating range. For BL, which was already fighting a persistent error, the demanded target shifted substantially, driving the error well past 120° and locking the motor at 100% output continuously.

### 3d. No hardware or software current protection (missing safeguard)

No `smartCurrentLimit` or `secondaryCurrentLimit` was configured on the turn motor SPARK MAX. The drive motor received a full `SparkFlexConfig`, but turn motor configuration was missing entirely — relying on REV firmware defaults, which are not calibrated for sustained near-stall operation in this application.

---

## 4. Remediations Applied

### Applied: Turn motor current limiting (`SwerveModule.java`)

A dedicated `assembleTurnMotorConfig()` method now configures the turn motor SPARK MAX on startup, mirroring the existing `assembleDriveMotorConfig()` pattern:

```java
private SparkMaxConfig assembleTurnMotorConfig() {
    SparkMaxConfig config = new SparkMaxConfig();
    config.smartCurrentLimit(25); // TODO: Lift into context
    config.idleMode(IdleMode.kBrake); // TODO: Consider kBrake... should use coast instead?
    return config;
}
```

The `smartCurrentLimit(25)` caps sustained current at 25 A. This is the most important safeguard — it ensures no future encoder fault or runaway proportional error can sustain motor-damaging current draw regardless of commanded output.

### Applied: Turn output clamped to 60% (`SwerveModule.java`)

```java
// NOTE: Clamped to 60% after smoke event
double turnOutput = MathUtil.clamp((angleError / TOTAL_ROTATIONAL_RANGE) * 3, -0.6, 0.6);

// Smoked
// double turnOutput = (angleError / TOTAL_ROTATIONAL_RANGE) * 3;
```

The 60% ceiling provides a second layer of protection at the software level, reducing thermal load under fault conditions even before the hardware current limit engages. Normal turning with small angle errors is unaffected — a 60° error (moderate correction) produces ~33% output; the cap only engages for errors above ~120°.

### Applied: Drive/turn max speed split (`DrivetrainContext`, `Constants`)

The single `maxSpeed` field has been replaced with two purpose-specific constants in `Constants.java`:

```java
public static final double MAX_DRIVE_MOTOR_SPEED = 14.25;  // NEO Vortex (SparkFlex) — ft/s
public static final double MAX_TURN_MOTOR_SPEED  = 12.5;   // NEO (SparkMax) — ft/s
```

`DrivetrainContext` now holds separate fields for each:

```java
private double driveMotorMaxSpeed = Units.feetToMeters(Constants.MAX_DRIVE_MOTOR_SPEED);
private double turnMotorMaxSpeed  = Units.feetToMeters(Constants.MAX_TURN_MOTOR_SPEED);
```

`getMaxTurnAngularSpeed()` now correctly divides `turnMotorMaxSpeed` (12.5 ft/s) by the module radius, so the driver's rotation input is scaled to the NEO's operating envelope rather than the Vortex's. `SwerveDriveCommand` and `desaturateWheelSpeeds` continue to use `driveMotorMaxSpeed` (14.25 ft/s) for translational motion, which is correct.

---

## 5. Open Items

### Drive motor percent uses wrong max speed (`SwerveModule.java:189`)

The drive motor output calculation currently reads:

```java
double driveMotorPercentPower = desiredState.speedMetersPerSecond / this.context.getTurnMotorMaxSpeed();
```

This divides by `turnMotorMaxSpeed` (12.5 ft/s) rather than `driveMotorMaxSpeed` (14.25 ft/s). Kinematics produces wheel speeds up to 14.25 ft/s, so any commanded speed above 12.5 ft/s causes this to exceed 1.0 and clamp to 100% — compressing the top ~12.5% of the speed range against the ceiling. The drive does not misbehave at normal speeds, but the response is non-linear near maximum. This should be corrected to use `context.getDriveMotorMaxSpeed()`, which requires either passing `driveMotorMaxSpeed` through `SwerveModuleContext` or reading it directly from `Constants`.

### Turn motor current limit is not configurable per-module

`assembleTurnMotorConfig()` hardcodes `smartCurrentLimit(25)` with a `// TODO: Lift into context` comment. The current limit should be promoted to `SwerveModuleContext` so it can be tuned per-module and adjusted from `DrivetrainContext` defaults without touching `SwerveModule` internals.

### P gain comment not updated

The comment on `SwerveModule.java:176` still reads *"gain of 1.6"* while the code uses 3. With the output clamp now in place, the effective gain behavior is documented in the comment on line 180. The original comment should be updated to reflect the current implementation.

### BL encoder health verification

The slow-spinning behavior that triggered this event indicates a persistent angle error in the BL module. Before returning to full practice, verify `blTurnEncoderOffset` against a fresh physical measurement with the replacement motor installed. On first enable, observe `Drivetrain/Swerve Module/Back Left/Turn/AngleError` in telemetry — it should read near 0 at rest with zero driver input.

### Dashboard monitoring during calibration

During any future calibration session on blocks, the following telemetry keys should be visible on a dashboard widget before increasing speed:

```
Drivetrain/Swerve Module/<name>/Turn/OutputPercent
Drivetrain/Swerve Module/<name>/Turn/AngleError
```

A turn motor sustaining output above ~30% at zero commanded speed is an immediate flag to stop and investigate.

---

## 6. Summary

| Factor | Contribution | Status |
|--------|-------------|--------|
| Persistent BL angle error (encoder/offset) | Root trigger | Investigate at next session |
| P gain `× 1.6` → `× 3` (`b7851e1`) | Primary amplifier — raised max turn output from 80% to 100% | Output now clamped to 60% |
| Single `maxSpeed` used for both drive and turn (`b7851e1`) | Raised turn angular demand by ~14%; incorrect motor normalization | Split into `driveMotorMaxSpeed` / `turnMotorMaxSpeed` |
| Module radius reduction (`e6722f7`) combined with above | Raised turn angular demand a further ~12% | Correctly scoped to turn path |
| No turn motor current limiting | Missing safeguard — allowed stall-adjacent current indefinitely | `smartCurrentLimit(25)` now configured |
| Drive motor percent using turn max speed | Latent bug — top 12% of drive range clips to 100% | Open — requires `SwerveModuleContext` change |
