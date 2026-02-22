This document describes how the code supports our climb mechanism. It is intended for both the **build team** and the **drive team** to review — both to confirm the code reflects how the mechanism actually works, and to understand what still needs to be measured or tuned before the climb is match-ready.

---

## Mechanism Summary

Our climb uses a **2-stage telescoping arm** driven by a single NEO motor (CAN ID 12) on a SPARK MAX. A cord winds onto a spool to control the telescope. A second NEO motor may be added in order to imporve performance.

The second stage extends **upward** out of the first stage. A **top hook/catch** on the second stage grabs bars above the robot. Retraction first nests the two stages, then pulls the entire telescope assembly **upward through the robot frame** until the **passive ratcheting hooks** (mounted on the assembly at 10.5" above ground when stored) engage the bar.

There is **no internal mechanical hardstop** between the stages. The first-stage spring provides higher resistance than the second stage — when hanging, the motor overcomes this spring to drive the assembly through the frame.

**Tower bars:** 27" · 45" · 63"

**Key insight:** The distance from the ground to bar 1 is **larger** than the distance between bars. This means bar 1 requires the longest telescope extension.

---

## The Climb Cycle

### Autonomous
The robot extends to reach bar 1, then partially retracts to lift itself off the ground. The passive hooks do **not** need to engage — this is just enough to clear the ground.

1. Telescope extends upward to reach bar 1
2. Telescope partially retracts — robot lifts off the ground
3. Robot holds until auto ends
4. **At the start of teleop**, the telescope extends back down and the robot returns to the ground so it can drive, then the encoder is re-homed

### Teleop (3-Bar Climb)
The full climb alternates between extending and retracting for each bar:

```
[STORED — telescope nested, encoder = 0]
        │
        ▼  B button: Extend to bar
[EXTENDING — second stage goes UP, top hook reaches bar]
        │
        ▼  A button: Climb
[RETRACTING — stages nest, then assembly through frame, hooks engage bar]
        │
        ▼  Auto-stops at engage setpoint
[HOLDING — hanging from bar via passive hooks]
        │
        ▼  B button: Extend to next bar
[EXTENDING — second stage goes UP again from hanging position]
        │
        └─── Repeat until Bar 3, then HOLD until match end
```

At Bar 3 (63"), the robot holds until the match ends. The field disables the robot and we remove it from the climb by hand afterward — no lowering routine is needed.

---

## Encoder Convention

```
         NEGATIVE                    ZERO                     POSITIVE
◄─── engage (hooks rising) ───  STORED (nested)  ───  extend (reaching bar) ───►
                                   (ground contact)
```

- **0** = stored: stages fully nested, assembly at lowest frame position, on the ground
- **Positive** = second stage extending upward (reaching for a bar)
- **Negative** = assembly traveling through the frame bottom (hooks rising toward bar)

The encoder oscillates each bar: `0 → +extend → -engage → +extend → -engage → ...`

> The zero point at "stored" only works as a homing reference **on the ground**. There is no internal hardstop — the ground provides the reference. When hanging, the motor overcomes the first-stage spring and the encoder freely goes negative.

---

## Homing — How We Know Where the Arm Is

The NEO motor has a built-in **relative encoder**. Relative encoders lose their position every time the robot powers off, so we must re-establish a known reference point ("home") before each match.

**We cannot use a physical limit switch** (no feasible mounting location), so instead we use **current spike detection**:

1. At the start of every teleop period, the robot is first lowered to the ground (if lifted from auto)
2. The motor slowly retracts — the stages nest together
3. With the stages nested, the ground prevents the assembly from traveling further through the frame
4. The motor stalls against the ground + first-stage spring resistance → current spikes
5. The code detects this spike and **zeros the encoder there** — this becomes the stored reference (position = 0)

> **This happens automatically every time teleop starts.** The drive team does not need to do anything — as long as the robot is on the ground and the arm is free to move, homing will complete on its own in a few seconds.

> **Important:** The robot **must** be on the ground for homing to work. The lower-to-ground step that precedes homing is not optional — it ensures the ground provides the hardstop reference.

---

## Controller Layout (Manipulator Controller)

| Button | Action | Notes |
|--------|--------|-------|
| **A** | Climb to next bar | Retracts telescope (nests stages, then through frame). Hooks engage bar. Counter advances only on completion. |
| **B** | Extend to next bar | Extends telescope upward so top hook reaches the next bar. Target varies by bar (bar 1 is the longest reach). |
| **Back** | Manual re-home | Repeats the homing sequence on demand. Use if the encoder drifted or the auto-home didn't complete cleanly. Robot must be on the ground. |
| **Left Bumper** (hold) | Manual retract | Hold to retract. Releases to hold. Cancels any running A/B command. |
| **Right Bumper** (hold) | Manual extend | Hold to extend. Releases to hold. Cancels any running A/B command. |

> **TODO (Drive Team):** Confirm these button assignments work for your workflow before the first climb test. These are starting points — we can remap anything.

### Key behaviors
- **A and B auto-stop** when the telescope reaches its target. The driver doesn't need to time the release.
- **Left/Right bumpers interrupt A and B.** If a position command is running and the driver hits a bumper, the position command cancels and manual control takes over immediately.
- **If A is interrupted** (e.g., driver nudges with bumper), the bar counter does **not** advance — press A again to retry the same bar.
- **Motor brakes on release.** When any command ends, the motor holds position using brake mode. The arm will not drift.
- **The climb sequence alternates B → A → B → A → B → A** (extend, climb, extend, climb, extend, climb).

---

## What Code Is Tracking

The subsystem maintains a **bar counter** (0–3) that tracks how many bars have been successfully climbed in the current teleop period. This determines what setpoints both the extend (B) and climb (A) commands target:

| Counter value | B button (extend) target | A button (climb) target |
|---------------|-------------------------|------------------------|
| 0 | Bar 1 extend (longest) | Bar 1 engage |
| 1 | Bar 2 extend (shorter) | Bar 2 engage |
| 2 or 3 | Bar 3 extend | Bar 3 engage |

The counter resets to 0 on every homing (i.e., at the start of every teleop period, and when the Back button is used). It advances only after a successful A (climb) completion.

---

## AdvantageScope Visualization

The climb publishes three **Pose3d polylines** to AdvantageScope via NetworkTables. Add these topics to a 3D field view to watch the mechanism animate in real time — both in simulation and on the real robot.

| Topic | What it shows |
|-------|--------------|
| `Climb/Telescope` | 3-point line: vertical arm from frame floor → top hook, with horizontal catch tip |
| `Climb/HookLeft` | L-shape: the forward passive hook (fore of telescope along robot X) |
| `Climb/HookRight` | L-shape: the rear passive hook (aft of telescope along robot X) |

### Two visual regimes

The visualization tracks two physical phases using the encoder sign:

| Encoder | What's happening | What you see |
|---------|-----------------|-------------|
| **Positive** (0 → bar1ExtendRotations) | Second stage extending upward | Telescope arm grows taller |
| **Negative** (0 → bar1EngageRotations) | Assembly sliding through frame | Telescope tip descends; passive hooks remain fixed at 10.5" |

At encoder = `BAR_1_ENGAGE_ROTATIONS` (−20.5), the telescope tip descends to **10.5" above ground**, aligning with the passive hook tips. This is achieved by deriving `MIN_TELESCOPE_LENGTH` from the spool/gear constants (see Key Constants Reference below).

---

## Telemetry

The following values are published during a match or lab session:

| Key | What it shows |
|-----|--------------|
| `Climb/State` | Current state: IDLE, HOMING, STORED, EXTENDING, RETRACTING, HOLDING |
| `Climb/CurrentBar` | How many bars climbed so far this teleop (0–3) |
| `Climb/Encoder/PositionRotations` | Current arm position (0 = stored, positive = extended, negative = through frame) |
| `Climb/Encoder/TargetRotations` | The setpoint the arm is currently seeking |
| `Climb/Encoder/AtTarget` | 1.0 = at target, 0.0 = still moving |
| `Climb/Motor/OutputPercent` | Motor power being applied |
| `Climb/Motor/Current` | Motor current draw in amps *(use this during tuning)* |
| `Climb/Homing/CurrentThreshold` | The current spike threshold used for homing |

---

## TODOs Before First Climb Test

### Build Team

- [ ] **Confirm motor direction**
  When the motor runs with positive output, the telescope should extend **upward**. If the arm moves the wrong way, set `inverted = true` in `ClimbSubsystem.java` → `configureMotor()`.

- [ ] **Measure `GEAR_RATIO`** in `Constants.java → ClimbConstants`
  The ratio between the motor shaft and the spool shaft. Check the CAD. (Currently placeholder: 5.0. Realistically a 30:1 ratio will be used.)

- [ ] **Measure `SPOOL_CIRCUMFERENCE_METERS`** in `Constants.java → ClimbConstants`
  π × spool diameter in meters. (Currently: 0.0635 m = 2.5" diameter)

- [ ] **Confirm the homing behavior on a flat surface**
  The homing routine retracts until the stages nest and the ground prevents further travel. Confirm that the current spike is reliable and repeatable.

### Build Team + Software (joint session needed)

- [ ] **Tune `HOMING_CURRENT_THRESHOLD_AMPS`** (`Constants.java → ClimbConstants`, currently `15.0 A`)
  - Enable the climb subsystem (`ENABLE_CLIMB = true` in `Constants.java`)
  - Watch `Climb/Motor/Current` while the arm slowly retracts during homing
  - Note the current value when the stages nest and the assembly bottoms out against the ground
  - Set `HOMING_CURRENT_THRESHOLD_AMPS` to a value **just below** that spike

- [ ] **Measure `BAR_1_EXTEND_ROTATIONS`** (currently `50.0` ⚠️ placeholder)
  - From stored position, extend until the top hook reaches bar 1 (27")
  - Note the encoder value and update the constant

- [ ] **Measure `BAR_1_ENGAGE_ROTATIONS`** (currently `-20.5` ⚠️ placeholder)
  - With top hook on bar 1, retract until passive hooks engage
  - Note the encoder value (must be negative)
  - **Also update `MIN_TELESCOPE_LENGTH`** after measuring — see formula in constants reference

- [ ] **Measure `BAR_2_EXTEND_ROTATIONS`** (currently `35.0` ⚠️ placeholder)
  - While hanging from bar 1, extend until top hook reaches bar 2
  - Should be less than bar 1 extend (shorter bar-to-bar distance)

- [ ] **Measure `BAR_2_ENGAGE_ROTATIONS`** and **`BAR_3_ENGAGE_ROTATIONS`** (currently `-20.5` ⚠️ placeholder)

- [ ] **Measure `BAR_3_EXTEND_ROTATIONS`** (currently `33.0` ⚠️ placeholder)

- [ ] **Measure `AUTO_EXTEND_ROTATIONS`** and **`AUTO_ENGAGE_ROTATIONS`** (currently `50.0` / `20.0` ⚠️ placeholder)
  - Auto extend should reach bar 1 (same as `BAR_1_EXTEND_ROTATIONS`)
  - Auto engage should lift just off the ground (may be positive — partial retract, not full hook engagement)

- [ ] **Tune `POSITION_TOLERANCE_ROTATIONS`** (currently `1.0 rotation`)

- [ ] **Tune `EXTEND_UP_SPEED`** (currently `1.0`) and **`RETRACT_SPEED`** (currently `-1.0`)

- [ ] **Tune `HOMING_SPEED`** (currently `-0.15`)
  Must be slow enough to not slam but fast enough to complete in 2–3 seconds.

### Drive Team

- [ ] **Practice the B → A → B → A climb cycle** and confirm the button scheme is intuitive
- [ ] **Agree on final button layout** — current assignments are placeholders, remap as needed
- [ ] **Know the homing behavior**: When teleop starts, the arm will retract on its own for a few seconds to home. This is expected.
- [ ] **Know the Back button**: If the climb drifts or homing didn't complete cleanly, press Back while the robot is on the ground to re-home.
- [ ] **Understand the auto → teleop transition**: If we climbed in auto, the robot will extend back down at teleop start before homing. There will be a few seconds of arm movement before the robot is drive-ready.

---

## Key Constants Reference

All tunable values live in `Constants.java` under `ClimbConstants`:

| Constant | Current value | Meaning |
|----------|--------------|---------|
| `MOTOR_ID` | `12` | CAN ID of the winch motor (SPARK MAX) |
| `GEAR_RATIO` | `5.0` ⚠️ | Motor-to-spool gear ratio — needs measurement |
| `SPOOL_CIRCUMFERENCE_METERS` | `0.0635 m` | Spool cord travel per revolution (2.5" diameter) |
| `EXTEND_UP_SPEED` | `1.0` | Motor speed for extending upward |
| `RETRACT_SPEED` | `-1.0` | Motor speed for retracting (nesting + through frame) |
| `HOMING_SPEED` | `-0.15` | Slow retract speed for homing |
| `MOTOR_CURRENT_LIMIT` | `40 A` | SPARK MAX smart current limit |
| `HOMING_CURRENT_THRESHOLD_AMPS` | `15.0 A` | Current spike that signals ground-contact hardstop |
| `STORED_POSITION_ROTATIONS` | `0.0` | Encoder value at stored/nested state (homing reference) |
| `BAR_1_EXTEND_ROTATIONS` | `50.0` ⚠️ | Extend to reach bar 1 from ground |
| `BAR_1_ENGAGE_ROTATIONS` | `-20.5` ⚠️ | Retract to engage hooks on bar 1 |
| `BAR_2_EXTEND_ROTATIONS` | `35.0` ⚠️ | Extend to reach bar 2 from bar 1 |
| `BAR_2_ENGAGE_ROTATIONS` | `-20.5` ⚠️ | Retract to engage hooks on bar 2 |
| `BAR_3_EXTEND_ROTATIONS` | `33.0` ⚠️ | Extend to reach bar 3 from bar 2 |
| `BAR_3_ENGAGE_ROTATIONS` | `-20.5` ⚠️ | Retract to engage hooks on bar 3 |
| `AUTO_EXTEND_ROTATIONS` | `50.0` ⚠️ | Auto extend to bar 1 |
| `AUTO_ENGAGE_ROTATIONS` | `20.0` ⚠️ | Auto partial retract (lift off ground) |
| `POSITION_TOLERANCE_ROTATIONS` | `1.0` | Acceptable error at a setpoint |

> ⚠️ Values marked ⚠️ are placeholders and will cause the robot to stop at the wrong height until measured. **Do not attempt a full match climb with placeholder values.**

### Visualization constants (AdvantageScope only — do not affect motor behaviour)

| Constant | Value | Meaning |
|----------|-------|---------|
| `MAX_TELESCOPE_LENGTH` | `0.718 m` | Arm length at full upward extension (28.25") |
| `MIN_TELESCOPE_LENGTH` | `0.4771 m` | Derived so telescope tip = 10.5" at `BAR_1_ENGAGE_ROTATIONS` |
| `HOOK_MOUNT_HEIGHT_METERS` | `0.2667 m` | Passive hook tip height above ground (10.5") |
| `SIDE_HOOK_HORIZONTAL_LENGTH` | `0.100 m` | Length of the L-shape horizontal portion of each passive hook |
| `HOOK_OFFSET_METERS` | `0.100 m` | Fore/aft distance from telescope to each passive hook ⚠️ needs measurement |
| `TELESCOPE_SIDE_OFFSET_METERS` | `0.340 m` | Lateral position of telescope from robot center ⚠️ needs measurement |

> `MIN_TELESCOPE_LENGTH` derivation: `hookHeight − 0.05 + |BAR_1_ENGAGE_ROTATIONS| × SPOOL_CIRCUMFERENCE / GEAR_RATIO`
> = 0.2667 − 0.05 + 20.5 × 0.0635 / 5.0 = **0.4771 m**
> Re-derive this value after measuring the real engage rotations and gear ratio.

---

## Questions / Assumptions to Verify

1. **Does the motor direction match the convention?**
   Positive output = telescope extends upward, negative output = telescope retracts. If the motor is wired backwards, `inverted` must be set in `configureMotor()`.

2. **Is the ground-contact homing reliable on different surfaces?**
   The homing routine detects a current spike when the assembly bottoms out against the ground. Tune the threshold for the worst-case surface (usually carpet).

3. **Does the first-stage spring provide enough resistance for reliable through-frame travel?**
   When hanging, the motor must overcome the first-stage spring to drive the assembly through the frame. If the spring is too stiff, the motor may struggle; if too soft, the assembly may overshoot the engage setpoint.

4. **Are the passive hooks reliable at different retraction speeds?**
   If the hooks catch at slightly different positions depending on speed, `POSITION_TOLERANCE_ROTATIONS` may need to be wider, or retract speed may need to slow near the target.

5. **Is the top hook/catch reliable at different approach speeds?**
   The extend command drives the telescope upward at `EXTEND_UP_SPEED`. If the top hook doesn't reliably grab the bar, it may need to slow down as it approaches the bar height.
