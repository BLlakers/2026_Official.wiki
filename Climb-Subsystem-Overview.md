This document describes how the code supports our climb mechanism. It is intended for both the **build team** and the **drive team** to review — both to confirm the code reflects how the mechanism actually works, and to understand what still needs to be measured or tuned before the climb is match-ready.

---

## Mechanism Summary

Our climb uses a **telescoping arm** driven by a single NEO motor (CAN ID 12) on a SPARK MAX. A cord winds onto a spool to retract the arm and lift the robot. Two **passive ratcheting hooks** on each side of the arm engage the tower rungs as the arm is pulled up.

The telescope can extend **below the robot's frame** when the robot is airborne, allowing it to reach downward for the next rung.

**Tower rungs:** 27" · 45" · 63"

---

## The Climb Cycle

### Autonomous
The robot only needs to be **lifted off the ground** in auto — the hooks do not need to engage a rung.

1. The arm retracts just enough to clear the ground
2. The robot holds that position until auto ends
3. **At the start of teleop**, the arm automatically extends back down and the robot returns to the ground so it can drive

### Teleop (3-Rung Climb)
The full climb repeats this cycle for each rung:

```
[Arm at full extension / hooks in position]
        │
        ▼  Press "Next Rung" (A button)
[Arm retracts → hooks catch rung → robot lifts]
        │
        ▼  Press "Extend" (B button)
[Arm extends back down → hooks ready for next rung]
        │
        └─── Repeat until Rung 3
```

At Rung 3 (63"), the robot holds until the match ends. The field disables the robot and we remove it from the climb by hand afterward — no lowering routine is needed.

---

## Homing — How We Know Where the Arm Is

The NEO motor has a built-in **relative encoder**. Relative encoders lose their position every time the robot powers off, so we must re-establish a known reference point ("home") before each match.

**We cannot use a physical limit switch** (no feasible mounting location), so instead we use **current spike detection**:

1. At the start of every teleop period, the arm slowly extends downward
2. When the arm reaches its mechanical hardstop at full extension, the motor stalls briefly and current spikes
3. The code detects this spike and **zeros the encoder there** — this becomes the reference point (position = 0)
4. All lift setpoints (rung heights, auto height) are measured as negative rotations from this zero

> **This happens automatically every time teleop starts.** The drive team does not need to do anything — as long as the arm is free to move when teleop enables, homing will complete on its own in a few seconds.

---

## Controller Layout (Manipulator Controller)

| Button | Action | Notes |
|--------|--------|-------|
| **A** | Climb to next rung | Retracts arm to next rung height. Auto-stops when there. Counter advances only on completion. |
| **B** | Extend to hook position | Extends arm back down so hooks are ready for the next rung. Auto-stops at full extension. |
| **Left Bumper** (hold) | Manual retract | Hold to retract. Releases to hold. Cancels any running A/B command. |
| **Right Bumper** (hold) | Manual extend | Hold to extend. Releases to hold. Cancels any running A/B command. |

> **TODO (Drive Team):** Confirm these button assignments work for your workflow before the first climb test. These are starting points — we can remap anything.

### Key behaviors
- **A and B auto-stop** when the arm reaches its target. The driver doesn't need to time the release.
- **Left/Right bumpers interrupt A and B.** If a rung command is running and the driver hits a bumper, the position command cancels and manual control takes over immediately.
- **If A is interrupted** (e.g., driver nudges with bumper), the rung counter does **not** advance — press A again to retry the same rung.
- **Motor brakes on release.** When any command ends, the motor holds position using brake mode. The arm will not drift.

---

## What Code Is Tracking

The subsystem maintains a **rung counter** (0–3) that tracks how many rungs have been successfully climbed in the current teleop period. This determines what setpoint the "Next Rung" command targets each time it's pressed:

| Counter value | Next Rung target |
|---------------|-----------------|
| 0 | Rung 1 (27") |
| 1 | Rung 2 (45") |
| 2 or 3 | Rung 3 (63") |

The counter resets to 0 on every homing (i.e., at the start of every teleop period).

---

## Shuffleboard / Telemetry

The following values are visible in Shuffleboard during a match or lab session:

| Key | What it shows |
|-----|--------------|
| `Climb/State` | Current state: IDLE, HOMING, EXTENDED, RETRACTING, HOLDING |
| `Climb/CurrentRung` | How many rungs climbed so far this teleop (0–3) |
| `Climb/Encoder/PositionRotations` | Current arm position (0 = full extension, negative = lifted) |
| `Climb/Encoder/TargetRotations` | The setpoint the arm is currently seeking |
| `Climb/Encoder/AtTarget` | 1.0 = at target, 0.0 = still moving |
| `Climb/Motor/OutputPercent` | Motor power being applied |
| `Climb/Motor/Current` | Motor current draw in amps *(use this during tuning)* |
| `Climb/Homing/CurrentThreshold` | The current spike threshold used for homing |

---

## TODOs Before First Climb Test

### Build Team

- [ ] **Confirm motor direction**
  When the motor runs with positive output, the telescope should extend **downward**. If the arm moves the wrong way, set `inverted = true` in `ClimbSubsystem.java` → `configureMotor()`.

- [ ] **Measure `GEAR_RATIO`** in `Constants.java → ClimbConstants`
  The ratio between the motor shaft and the spool shaft. Check the CAD.

- [ ] **Measure `SPOOL_CIRCUMFERENCE_METERS`** in `Constants.java → ClimbConstants`
  π × spool diameter in meters. Used for reference/documentation — not directly used in position control, but good to have accurate for future PID tuning.

- [ ] **Confirm the mechanical hardstop**
  The homing routine extends the arm until it hits a hard mechanical stop. Confirm with code that there **is** a solid hardstop at full extension — the current spike detection depends on it. If the arm can over-extend and damage itself, a physical stop must be added or the homing direction must be reconsidered.

### Build Team + Software (joint session needed)

- [ ] **Tune `HOMING_CURRENT_THRESHOLD_AMPS`** (`Constants.java → ClimbConstants`, currently `15.0 A`)
  - Enable the climb subsystem (`ENABLE_CLIMB = true` in `Constants.java`)
  - Watch `Climb/Motor/Current` in Shuffleboard while the arm slowly extends during a homing run
  - Note the current value when the arm hits the hardstop
  - Set `HOMING_CURRENT_THRESHOLD_AMPS` to a value **just below** that spike (e.g., if it spikes to 22 A, set to 18 A)

- [ ] **Measure `AUTO_LIFT_ROTATIONS`** (currently `-20.0`, needs real value)
  - Enable climb, run homing, then command the auto lift
  - Check that the robot visibly clears the ground
  - Note the encoder value at `Climb/Encoder/PositionRotations` and update `AUTO_LIFT_ROTATIONS`

- [ ] **Measure `RUNG_1_LIFT_ROTATIONS`** (currently `-50.0`, needs real value)
  - Perform a full rung 1 climb
  - Note the encoder value when the robot is fully settled on rung 1 with hooks engaged
  - Update in `Constants.java → ClimbConstants`

- [ ] **Measure `RUNG_2_LIFT_ROTATIONS`** (currently `-100.0`, needs real value)
  Same process as rung 1.

- [ ] **Measure `RUNG_3_LIFT_ROTATIONS`** (currently `-150.0`, needs real value)
  Same process as rungs 1 and 2.

- [ ] **Tune `POSITION_TOLERANCE_ROTATIONS`** (currently `1.0 rotation`)
  This controls how close to a setpoint is "close enough" for a position command to declare success. Start at 1.0 and tighten if the arm consistently stops short or overshoots.

- [ ] **Tune `RETRACT_SPEED`** (currently `-0.4`)
  Controls how fast the arm winds up during a climb. Too fast risks shock-loading the hooks. Too slow wastes match time.

- [ ] **Tune `EXTEND_DOWN_SPEED`** (currently `0.3`)
  Controls how fast the arm extends down to hook position. Should be slow enough to be controllable.

- [ ] **Tune `HOMING_SPEED`** (currently `0.15`)
  The slow speed used during homing. Must be slow enough to not slam the hardstop but fast enough that homing completes in 2–3 seconds.

### Drive Team

- [ ] **Practice the climb cycle** and confirm the A/B button scheme is intuitive
- [ ] **Agree on final button layout** — current assignments are placeholders, remap as needed
- [ ] **Know the homing behavior**: When teleop starts, the arm will move on its own for a few seconds to home. Don't panic — this is expected and normal.
- [ ] **Understand the auto → teleop transition**: If we climbed in auto, the robot will extend back down at teleop start before homing. There will be a few seconds of arm movement at the start of teleop before the robot is drive-ready.

---

## Key Constants Reference

All tunable values live in `Constants.java` under `ClimbConstants`:

| Constant | Current value | Meaning |
|----------|--------------|---------|
| `MOTOR_ID` | `12` | CAN ID of the winch motor (SPARK MAX) |
| `RETRACT_SPEED` | `-0.4` | Motor speed for lifting (winding cord in) |
| `EXTEND_DOWN_SPEED` | `0.3` | Motor speed for extending downward |
| `HOMING_SPEED` | `0.15` | Slow extend speed used during homing |
| `MOTOR_CURRENT_LIMIT` | `40 A` | SPARK MAX smart current limit |
| `HOMING_CURRENT_THRESHOLD_AMPS` | `15.0 A` | Current spike that signals the hardstop |
| `EXTENDED_POSITION_ROTATIONS` | `0.0` | Encoder value at full extension (home reference) |
| `AUTO_LIFT_ROTATIONS` | `-20.0` | ⚠️ Placeholder — measure before use |
| `RUNG_1_LIFT_ROTATIONS` | `-50.0` | ⚠️ Placeholder — measure before use |
| `RUNG_2_LIFT_ROTATIONS` | `-100.0` | ⚠️ Placeholder — measure before use |
| `RUNG_3_LIFT_ROTATIONS` | `-150.0` | ⚠️ Placeholder — measure before use |
| `POSITION_TOLERANCE_ROTATIONS` | `1.0` | Acceptable error at a setpoint |

> ⚠️ Values marked as "Placeholder" will cause the robot to stop at the wrong height until they are measured and updated. **Do not attempt a full match climb with placeholder values.**

---

## Questions / Assumptions to Verify

The following are assumptions the code makes that the build team should confirm:

1. **Is there a solid mechanical hardstop at full arm extension?**
   The homing routine depends on this. If the arm can over-travel, the current spike won't happen at a repeatable position and homing will be unreliable.

2. **Does the arm spring freely to full extension when the cord is slack?**
   The homing routine lets cord out and waits for the arm to extend to the hardstop. If the spring isn't strong enough to fully extend the arm under all conditions (e.g., when the robot is on the ground vs. airborne), homing may be inconsistent.

3. **Do the ratcheting hooks reliably engage at the same arm position every time?**
   The code targets a fixed encoder setpoint per rung. If the hooks engage at slightly different positions depending on approach angle or speed, `POSITION_TOLERANCE_ROTATIONS` may need to be wider, or we may need to slow the retract speed near the target.

4. **Is the same extend setpoint (`EXTENDED_POSITION_ROTATIONS = 0.0`) correct for all three rungs?**
   Currently the code extends to the same position (full extension / hardstop) before each rung. If the geometry of the mechanism means the hooks need to reach a different depth for rung 2 vs. rung 3, we'll need separate setpoints.
