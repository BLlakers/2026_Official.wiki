This is the living integration checklist for the BL Lakers 2026 robot. It tracks every
hardware assumption that must be verified before enabling mechanisms, lists outstanding
calibration and tuning TODOs, and records design decisions made during development.

---

## Subsystems

### Newly Added

| Subsystem | Package | Status |
|---|---|---|
| `RelaySubsystem` | `subsystems/relay/` | Stub — open-loop, no sensors |
| `IndexerSubsystem` | `subsystems/indexer/` | Stub — open-loop, no sensors |
| `ShooterSubsystem` | `subsystems/shooter/` | Stub — open-loop, dual flywheel |
| `TurretSubsystem` | `subsystems/turret/` | Stub — proportional open-loop tracking |

### Pre-Existing — Significant Changes

| Subsystem | Change |
|---|---|
| `IntakeSubsystem` | Hardstop flipped: ground → retracted. Encoder 0 = retracted (up). Negative = lowered. Added floor hardstop simulation. |
| `ClimbSubsystem` | REV Through Bore Encoder (DIO 4) added — replaces current-spike homing with absolute-angle detection. Boot-time auto-seed: if mechanism is stored at power-on, homing is skipped entirely. `Climb/ThroughBore/RawAngle` and `AtStoredPosition` published at LAB level for calibration. |
| `Robot` | Battery voltage (`Robot/Battery/VoltageV`) and brownout flag (`Robot/Battery/BrownedOut`) published at MATCH level every loop. Rising-edge brownout generates a `Telemetry.event()`. |

---

## Feature Flags

All new subsystems are disabled by default. Flip each flag in `Constants.FeatureFlags` as the
corresponding hardware is installed and wired.

```java
// src/main/java/frc/robot/Constants.java → FeatureFlags

public static final boolean ENABLE_INTAKE          = true;   // ✓ Wired — speeds, gear ratio, polarity confirmed
public static final boolean ENABLE_RELAY           = true;   // ✓ Wired — speeds, gear ratio, polarity confirmed
public static final boolean ENABLE_INDEXER         = true;   // ✓ Wired — speeds, gear ratio, polarity confirmed
public static final boolean ENABLE_SHOOTER         = true;   // ✓ Wired — speeds, gear ratio, polarity confirmed
public static final boolean ENABLE_TURRET          = false;  // Flip when turret bring-up is complete (inversion confirmed)
public static final boolean ENABLE_TURRET_TRACKER  = false;  // Enable after turret inversion confirmed
public static final boolean ENABLE_VISION          = false;  // Enable after PIs installed + camera transforms calibrated
public static final boolean ENABLE_CLIMB           = false;  // Pending — climb not yet on robot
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
| 15 | Turret Rotation | NEO | SparkMax | Full ratio ≈ 60.55:1 (confirmed). See `TurretConstants.TURRET_GEAR_RATIO`. |
| 16 | Shooter — Rear Flywheel B (4") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 17 | Shooter — Front Flywheel A (3") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 20 | PDH | N/A | REV PD Hub | Configured in `Robot.java` |

---

## DIO Channel Assignments

| Channel | Device | Constant | Notes |
|---|---|---|---|
| DIO 0 | Drivetrain — FL Swerve Turn Encoder | `FRONT_LEFT_TURN_ENCODER_DIO_CHANNEL` | |
| DIO 1 | Drivetrain — FR Swerve Turn Encoder | `FRONT_RIGHT_TURN_ENCODER_DIO_CHANNEL` | |
| DIO 2 | Drivetrain — BR Swerve Turn Encoder | `BACK_RIGHT_TURN_ENCODER_DIO_CHANNEL` | |
| DIO 3 | Drivetrain — BL Swerve Turn Encoder | `BACK_LEFT_TURN_ENCODER_DIO_CHANNEL` | |
| DIO 4 | Climb — Through Bore Encoder (spool shaft) | `THROUGH_BORE_ENCODER_DIO_CHANNEL` | ☐ Confirm wiring; calibrate stored angle — see below |
| DIO 5–9 | Available | — | |

---

## Gear Ratio Status

### Turret ✓ Resolved

Full gear ratio calculated from gear train diagram and updated in code:

```
NEO → 3:1 × 3:1 gearbox → 44t→74t → 30t→120t
  = 9 × (74/44) × (120/30) = 666/11 ≈ 60.55:1
```

Expressed in `Constants.TurretConstants` as:
```java
public static final double TURRET_GEAR_RATIO = 9.0 * (74.0 / 44.0) * (120.0 / 30.0); // ≈ 60.55:1
```

Stage-by-stage breakdown is documented in the field Javadoc. Degree calculations in
`TurretSubsystem.getCurrentAngleDegrees()` are correct.

**Remaining turret TODO:** Confirm positive motor output = CCW (left) on first power-on.
See Motor Inversions section.

### All Gear Ratios — Status

| Subsystem | Value | Basis | Status |
|---|---|---|---|
| Relay | 10:1 | Build team description | ☐ Unconfirmed |
| Indexer | 1:1 | Direct drive (belt to driveshaft) | ☐ Unconfirmed |
| Shooter — Front (A, 3") | 1:1 | Assumed direct drive | ☐ Unconfirmed |
| Shooter — Rear (B, 4") | 1:1 | Assumed direct drive | ☐ Unconfirmed |
| Turret | ≈ 60.55:1 (666/11) | Calculated from gear train | ✓ Confirmed |
| Intake Lift | 25:1 | Build team description | ☐ Unconfirmed |
| Climb Spool | 5.0 (TODO: 25.0) | Unknown — `// TODO: 25.0` in code | ☐ Confirm from CAD |

> **Climb note:** `ClimbConstants.GEAR_RATIO = 5.0` has a `// TODO: 25.0` comment. The actual
> value only affects simulation fidelity and the AdvantageScope visualization scale — position
> control uses raw motor rotations directly so the real robot is unaffected. Still, confirm from
> CAD so simulation is meaningful.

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

| Motor | Context Field | Current Value | Confirmed? |
|---|---|---|---|
| Shooter Front (A, 3") | `shooterFrontMotorInverted` | `false` | ✓ Preliminary |
| Shooter Rear (B, 4") | `shooterRearMotorInverted` | `false` | ✓ Preliminary |

### Turret

Positive output must rotate the turret **counterclockwise (left)** to match the TurretTracker
sign convention. If inverted incorrectly, the tracking loop will diverge (positive error →
motor moves away from target).

**Procedure:** Jog with debug D-pad left. Watch `Turret/AngleDeg` in Shuffleboard. It must
*increase* (go positive). If it decreases, flip `turretMotorInverted`.

| Motor | Context Field | Default | Confirmed? |
|---|---|---|---|
| Turret | `turretMotorInverted` | `false` | ☐ |

### Climb

Positive output must extend the telescope **upward** (cord unwinds, second stage rises).

**Procedure:** Enable climb, jog at ~10% output. Second stage should extend upward. If it
retracts, set `config.inverted(true)` in `ClimbSubsystem.configureMotor()` (see TODO comment
in that method).

| Motor | Code Location | Confirmed? |
|---|---|---|
| Climb Winch | `ClimbSubsystem.configureMotor()` — `config.inverted(...)` TODO | ☐ |

### Other Motors

| Motor | Context Field | Current Value | Confirmed? |
|---|---|---|---|
| Relay | `relayMotorInverted` | `false` | ✓ Preliminary |
| Indexer | `indexerMotorInverted` | `true` | ✓ Preliminary |
| Intake Roller | `rollorMotorInverted` | `true` | ✓ Preliminary |
| Intake Lift Motor 2 | `liftMotor2Inverted` | `false` | ✓ Preliminary |

---

## Physical Measurements and Calibrations Needed

| Parameter | Location | Current Value | Status |
|---|---|---|---|
| Turret full gear ratio | `TurretConstants.TURRET_GEAR_RATIO` | ≈ 60.55:1 (666/11) | ✓ Calculated from gear train |
| Turret height above ground | `TurretTrackerContext.turretHeightMeters` | 0.4826 m (19") | ☐ Measure from robot |
| Intake lowered position | `IntakeConstants.LOWERED_POSITION_ROTATIONS` | −50.0 rotations | ☐ Lower to floor, read encoder |
| Shooter front flywheel gear ratio | `ShooterConstants.SHOOTER_FRONT_GEAR_RATIO` | 1.0 | ☐ Confirm direct drive |
| Shooter rear flywheel gear ratio | `ShooterConstants.SHOOTER_REAR_GEAR_RATIO` | 1.0 | ☐ Confirm direct drive |
| Climb spool gear ratio | `ClimbConstants.GEAR_RATIO` | 5.0 (TODO: 25.0) | ☐ Confirm from CAD |
| **Climb through-bore stored angle** | `ClimbConstants.THROUGH_BORE_STORED_ANGLE_ROTATIONS` | 0.0 | ☐ **Must calibrate before first climb run** |

### Climb Through-Bore Calibration Procedure

Run this once on the physical robot before the first climb test:

1. Place the robot on the ground with the climb mechanism fully retracted (stored position)
2. Deploy code and open the **Lab** Shuffleboard tab
3. Read `Climb/ThroughBore/RawAngle` — this is the absolute spool angle in [0, 1)
4. Enter that value in `Constants.ClimbConstants.THROUGH_BORE_STORED_ANGLE_ROTATIONS`
5. Redeploy — on the next boot with mechanism stored, `Climb/ThroughBore/AtStoredPosition`
   should read `1.0` immediately and state should initialize to `STORED`

---

## Tuning TODOs (All Open-Loop Speeds Are Stubs)

None of the new speed values have been tested on hardware. They are placeholder starting
points only.

| Subsystem | Parameter | Current Value | Status |
|---|---|---|---|
| Relay | `RELAY_SPEED` | 0.8 | ☐ Tune for reliable handoff to indexer |
| Relay | `RELAY_REVERSE_SPEED` | −0.5 | ☐ Tune for jam clearing |
| Indexer | `INDEXER_SPEED` | 0.35 | ☐ Tune for reliable ball advance |
| Indexer | `INDEXER_REVERSE_SPEED` | −0.25 | ☐ Tune for jam clearing |
| Shooter Front | `SHOOTER_FRONT_SPEED` | 0.2 | ☐ Replace with physics-solver RPM target after calibration |
| Shooter Rear | `SHOOTER_REAR_SPEED` | 0.35 | ☐ Replace with physics-solver RPM target after calibration |
| Turret | `TURRET_JOG_SPEED` | 0.15 | ☐ Safe bring-up value; remove once closed-loop works |
| Turret | `TRACKING_KP` | 0.005 | ☐ Proportional stub; replace with SparkMax PID after inversion confirmed |
| Turret | `TRACKING_MAX_OUTPUT` | 0.4 | ☐ Clamp on proportional output |
| Climb | `HOMING_SPEED` | −0.15 | ☐ Tune for safe retraction speed |
| Climb | `THROUGH_BORE_STORED_ANGLE_ROTATIONS` | 0.0 | ☐ Calibrate on physical robot — see procedure above |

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

## Climb Manual Override — Button Binding TBD

The climb manual retract/extend overrides were displaced from manipulator LB/RB when intake
eject and fuel-delivery reverse were assigned there. They currently have no button binding.

**Candidates:**
- `manipController.back() + manipController.a()` / `back() + manipController.b()` (chord)
- `debugController.leftBumper()` / `debugController.leftTrigger()` (debug LB/LT — debug RB and RT are now relay reverse/forward)
- `manipController.leftStick()` / `manipController.rightStick()` (stick clicks)

Confirm with drive team before next practice session.
