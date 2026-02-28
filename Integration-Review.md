This document summarizes all subsystems stubbed out during this session, enumerates every
hardware assumption that must be verified before first power-on, and lists the feature flags
that must be flipped as hardware comes online.

---

## Subsystems Added This Session

| Subsystem | Package | Status |
|---|---|---|
| `RelaySubsystem` | `subsystems/relay/` | Stub — open-loop, no sensors |
| `IndexerSubsystem` | `subsystems/indexer/` | Stub — open-loop, no sensors |
| `ShooterSubsystem` | `subsystems/shooter/` | Stub — open-loop, dual flywheel |
| `TurretSubsystem` | `subsystems/turret/` | Stub — proportional open-loop tracking |

Pre-existing subsystems that received significant changes this session:

| Subsystem | Change |
|---|---|
| `IntakeSubsystem` | Hardstop flipped: ground → retracted. Encoder 0 = retracted (up). Negative = lowered. Added floor hardstop simulation. |

---

## Feature Flags

All new subsystems are disabled by default. Flip each flag in `Constants.FeatureFlags` as the
corresponding hardware is installed and wired.

```java
// src/main/java/frc/robot/Constants.java → FeatureFlags

public static final boolean ENABLE_INTAKE          = false;  // Flip when lift motors + roller are wired
public static final boolean ENABLE_RELAY           = false;  // Flip when relay motor is wired
public static final boolean ENABLE_INDEXER         = false;  // Flip when indexer motor is wired
public static final boolean ENABLE_SHOOTER         = false;  // Flip when both flywheel motors are wired
public static final boolean ENABLE_TURRET          = false;  // Flip when turret motor is wired
public static final boolean ENABLE_TURRET_TRACKER  = false;  // Flip independently — no hardware required
public static final boolean ENABLE_VISION          = false;  // Flip when cameras are connected
public static final boolean ENABLE_CLIMB           = false;  // Flip when climb motor is wired
public static final boolean ENABLE_LED_STRAND      = false;  // Flip when LED strip is wired
```

> **Note:** `ENABLE_TURRET_TRACKER` has no hardware dependency — it is pure software using the
> pose estimator. It can be enabled as soon as the drivetrain is operational and used to
> validate aim-angle and distance telemetry before the turret motor is installed.

---

## CAN ID Assignments

Confirm every ID with the build team's wiring diagram before first power-on. Two devices
sharing a CAN ID will cause unpredictable failures that are difficult to diagnose.

| ID | Subsystem | Motor | Controller | Notes |
|---|---|---|---|---|
| 1 | Drivetrain — FL Drive | NEO Vortex | SparkFlex | |
| 2 | Drivetrain — FL Turn | NEO | SparkMax | |
| 3 | Drivetrain — FR Drive | NEO Vortex | SparkFlex | |
| 4 | Drivetrain — FR Turn | NEO | SparkMax | |
| 5 | Drivetrain — BR Drive | NEO Vortex | SparkFlex | |
| 6 | Drivetrain — BR Turn | NEO | SparkMax | |
| 7 | Drivetrain — BL Drive | NEO Vortex | SparkFlex | |
| 8 | Drivetrain — BL Turn | NEO | SparkMax | |
| 9 | Intake — Roller | NEO Vortex | SparkFlex | |
| 10 | Intake — Lift Motor 1 (right) | NEO | SparkMax | |
| 11 | Intake — Lift Motor 2 (left) | NEO | SparkMax | Likely inverted — confirm on first power-on |
| 12 | Climb | NEO | SparkMax | |
| 13 | Relay | NEO | SparkMax | |
| 14 | Indexer | NEO | SparkMax | |
| 15 | Turret Rotation | NEO | SparkMax | Motor-side gear ratio 20:1; full ratio TBD from CAD |
| 16 | Shooter — Rear Flywheel B (4") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 17 | Shooter — Front Flywheel A (3") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 20 | PDH | N/A | REV PD Hub | Configured in Robot.java |

---

## Gear Ratio Assumptions

### ⚠️ Critical: Turret Gear Ratio

`TurretConstants.TURRET_GEAR_RATIO = 20.0` represents **only the motor-side gearbox**.
The full effective ratio must also include the external ring gear / pinion stage:

```
Full effective ratio = gearbox ratio (20:1) × (ring gear tooth count ÷ pinion tooth count)
```

**All encoder-based degree calculations in `TurretSubsystem.getCurrentAngleDegrees()` are
wrong until this value is updated to the total combined ratio.** PID tuning for closed-loop
tracking also depends entirely on this number.

**Action:** Get ring gear and pinion tooth counts (or diameter ratio) from CAD and update
`TURRET_GEAR_RATIO` in `Constants.TurretConstants` and the Javadoc in `TurretSubsystemContext`.

### Other Gear Ratios (to confirm)

| Subsystem | Assumed Ratio | Basis | Confirmed? |
|---|---|---|---|
| Relay | 10:1 | Mechanism description from build team | ☐ |
| Indexer | 1:1 | Direct drive (described as belt to driveshaft) | ☐ |
| Shooter — Front (A, 3") | 1:1 | Assumed direct drive | ☐ |
| Shooter — Rear (B, 4") | 1:1 | Assumed direct drive | ☐ |
| Turret (motor-side only) | 20:1 | Confirmed by build team | ✓ — but incomplete, see above |
| Intake Lift | 25:1 | From mechanism description | ☐ |

---

## Motor Inversion TODOs

Run each motor at low speed and verify physical direction before enabling at full power.
For every mechanism where two motors must cooperate, inversion is critical to safety.

### Shooter — Most Safety-Critical

The front and rear flywheels grip **opposite sides** of the ball. Exactly one motor must be
inverted — if both are wrong, the ball will be pinched rather than launched, potentially
jamming or ejecting backward.

**Procedure:** Run at 10% output with no ball. Verify both wheels' surface speeds would push
a ball *upward through the channel* (in the firing direction). Flip whichever motor is wrong.

| Motor | Context Field | Default | Confirmed? |
|---|---|---|---|
| Shooter Front (A, 3") | `shooterFrontMotorInverted` | `false` | ☐ |
| Shooter Rear (B, 4") | `shooterRearMotorInverted` | `false` | ☐ |

### Turret

Positive output must rotate the turret **counterclockwise (left)** to match the TurretTracker
sign convention. If inverted incorrectly, the tracking loop will diverge (positive error →
motor moves away from target).

**Procedure:** Jog with debug D-pad left. Watch `Turret/AngleDeg` in Shuffleboard. It must
*increase* (go positive). If it decreases, flip `turretMotorInverted`.

| Motor | Context Field | Default | Confirmed? |
|---|---|---|---|
| Turret | `turretMotorInverted` | `false` | ☐ |

### Other Motors

| Motor | Context Field | Default | Confirmed? |
|---|---|---|---|
| Relay | `relayMotorInverted` | `false` | ☐ — positive must move balls toward indexer |
| Indexer | `indexerMotorInverted` | `false` | ☐ — positive must pull balls into chamber |
| Intake Lift Motor 2 | `liftMotor2Inverted` | (see context) | ☐ — must be opposite of Motor 1 |

---

## Physical Measurements Needed

| Parameter | Location | Placeholder | Notes |
|---|---|---|---|
| Turret height above ground | `TurretTrackerContext.turretHeightMeters` | 0.4826 m (19") | Used for 3D distance and elevation angle calculation — affects shooter physics solver |
| Intake lowered position | `IntakeConstants.LOWERED_POSITION_ROTATIONS` | −50.0 rotations | Measure empirically: lower to floor, read encoder |
| Turret full effective gear ratio | `TurretConstants.TURRET_GEAR_RATIO` | 20.0 (motor only) | See gear ratio section above |
| Shooter front flywheel gear ratio | `ShooterConstants.SHOOTER_FRONT_GEAR_RATIO` | 1.0 | Confirm direct drive from CAD |
| Shooter rear flywheel gear ratio | `ShooterConstants.SHOOTER_REAR_GEAR_RATIO` | 1.0 | Confirm direct drive from CAD |

---

## Tuning TODOs (All Open-Loop Speeds Are Stubs)

None of the new speed values have been tested on hardware. They are placeholder starting
points only.

| Subsystem | Parameter | Stub Value | Notes |
|---|---|---|---|
| Relay | `RELAY_SPEED` | 1.0 | Tune for reliable handoff to indexer |
| Relay | `RELAY_REVERSE_SPEED` | −0.5 | Tune for jam clearing |
| Indexer | `INDEXER_SPEED` | 1.0 | Tune for reliable ball advance |
| Indexer | `INDEXER_REVERSE_SPEED` | −0.5 | Tune for jam clearing |
| Shooter Front | `SHOOTER_FRONT_SPEED` | 1.0 | Replace with physics-solver RPM target after calibration |
| Shooter Rear | `SHOOTER_REAR_SPEED` | 1.0 | Replace with physics-solver RPM target after calibration |
| Turret | `TURRET_JOG_SPEED` | 0.15 | Safe bring-up value; remove once closed-loop works |
| Turret | `TRACKING_KP` | 0.005 | Proportional stub; replace with SparkMax PID after gear ratio confirmed |
| Turret | `TRACKING_MAX_OUTPUT` | 0.4 | Clamp on proportional output |

---

## Shooter Physics Solver — Pending

The current shooter operates purely open-loop. Replacing it with the physics-based inverse
solver described in `SHOOTER.md` requires the following (in order):

1. **Switch to closed-loop RPM control** on both flywheel SparkMaxes (before calibration)
2. **Conduct calibration sessions 1–4** per `SHOOTER.md` (requires camera + gym time)
3. **Implement trajectory simulator offline** (Java, testable without robot)
4. **Fit coefficients** (`theta_0`, `eta`, `C_d`, `C_M`) from video data
5. **Add `ShooterModelContext`** with physical constants (ball mass, diameters, etc.)
6. **Update `getShootCommand()`** to accept a `DoubleSupplier distanceMeters` from `TurretTracker`
7. **Add move-and-shoot compensation** from chassis velocity via odometry

---

## Climb Manual Override — Button Home TBD

The climb manual retract/extend overrides were displaced from manipulator LB/RB when intake
eject and fuel-delivery reverse were assigned there. They currently have no button binding.

**Candidates:**
- `manipController.back() + manipController.a()` / `back() + manipController.b()` (chord)
- `debugController.leftBumper()` / `debugController.rightBumper()`
- `manipController.leftStick()` / `manipController.rightStick()` (stick clicks)

Confirm with drive team before next practice session.

---

## README Note

The `README.md` Driver Station Controls section is stale — it still references:
- Half-speed mode on driver left trigger (removed this session)
- Old manipulation controller layout (pre-dates relay/indexer/shooter/turret)

`CONTROLS.md` (in this repo) is now the authoritative controls reference. `README.md` should
be updated to point to it.
