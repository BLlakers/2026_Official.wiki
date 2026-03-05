This guide walks through tuning the intake lift on the robot. You'll
just be changing numbers in one file, deploying, and observing results.

---

## How the Lift Works

The lift is a 2-motor assembly that raises the hopper to a stowed (retracted) position or lowers it
to the collection (extended) position. There are two physical hardstops:

- **Retracted hardstop** — the upper limit; the lift physically rests here when stowed
- **Extended hardstop** — the lower limit; the lift physically rests here during collection

Both hardstops are detected by watching motor current — when the lift pushes against a hardstop, the
motors stall and current spikes. The software uses this spike to stop movement so the motors don't
burn out.

Movement between positions uses a **motion profile**: the lift smoothly ramps up to speed, cruises,
then ramps back down before arriving. A PID controller keeps the lift tracking that profile.

---

## Prerequisites

### 1. Enable LAB telemetry

Open `src/main/deploy/telemetry.properties` and confirm:

```
telemetry.level=LAB
```

This must be set to `LAB` (or `VERBOSE`) for the motor current and PID values to appear in
Shuffleboard during tuning.

### 2. Deploy to the robot

With the robot on and connected to the laptop on the FRC network, run:

```
./gradlew deploy
```

Then enable the robot in **Teleop** mode from the Driver Station.

### 3. Open Shuffleboard

Launch Shuffleboard from the Driver Station (or from the WPILib VS Code tools). Add these values
from the **NetworkTables** panel — you'll refer to them throughout the steps below:

| Shuffleboard Key | What it shows |
|---|---|
| `Intake/State` | Current mode: IDLE, HOMING, RAISING, RAISED, LOWERED, etc. |
| `Intake/Lift/Position` | Live encoder position (rotations from homed zero) |
| `Intake/Lift/Target` | Encoder position the lift is trying to reach |
| `Intake/Lift/Motor1/Current` | Right motor current draw (amps) |
| `Intake/Lift/Motor2/Current` | Left motor current draw (amps) |
| `Intake/Lift/PID/SetpointPosition` | Where the motion profile currently wants the lift to be |
| `Intake/Lift/PID/SetpointVelocity` | How fast the profile wants the lift moving right now |
| `Intake/Lift/PID/AtGoal` | 1.0 when the lift has arrived at its target, 0.0 otherwise |
| `Intake/Lift/ExtendedHardstop/Active` | 1.0 when the lower hardstop current spike is detected |
| `Intake/Homing/CurrentThreshold` | The current threshold used to detect the retracted hardstop |
| `Intake/Homing/ExtendedCurrentThreshold` | The current threshold used to detect the extended hardstop |

### 4. Controller map (Manipulator — USB 1)

| Button | Action |
|---|---|
| **Start** | Home the lift (slow raise until retracted hardstop detected, zeroes encoders) |
| **Y** | Raise to stowed position |
| **X** | Lower to collection position |
| Left Trigger (hold) | Run rollers inward |
| Left Bumper (hold) | Run rollers outward (eject) |

---

## Where to Edit Constants

Open this file: **`src/main/java/frc/robot/Constants.java`**

Search for `IntakeConstants` (around line 320). All lift constants are in that block.
After each change, **redeploy** (`./gradlew deploy`) and re-enable the robot.

---

## Tuning Steps

Complete these steps in order. Each one builds on the last.

---

### Step 0 — Home the Lift First

**Always home before any other tuning.**

1. Press **Manip Start**.
2. Watch `Intake/State` in Shuffleboard — it should read `HOMING`, then switch to `RAISED`.
3. Watch `Intake/Lift/Position` — it should read approximately `0.0` after homing completes.

If homing never completes (State stays at `HOMING`), the current threshold is too high — proceed to
Step 1. If homing completes immediately without the lift moving, the threshold is too low.

---

### Step 1 — Retracted Hardstop Current Threshold

**Constant:** `HOMING_CURRENT_THRESHOLD_AMPS` (default: `20.0`)

This is the current level that tells the software the lift has hit the top (retracted) hardstop
during homing. Getting this right ensures homing stops reliably.

**Procedure:**

1. Press **Manip Start** to run homing.
2. Watch `Intake/Lift/Motor1/Current` and `Intake/Lift/Motor2/Current` in Shuffleboard.
3. The moment the lift physically bumps the retracted hardstop, current will spike. Note the peak
   value (example: 35 amps).
4. Open `Constants.java`, find `HOMING_CURRENT_THRESHOLD_AMPS`, and set it to about **5 amps below**
   that peak (example: if peak was 35A, set to 30A).
5. Redeploy and re-enable. Run homing again and verify `Intake/State` switches to `RAISED`
   immediately when the lift contacts the hardstop.

**Signs it's wrong:**

- Lift runs all the way up and never stops → threshold is too high; lower it by 5A
- Lift stops before reaching the hardstop (State jumps to RAISED while still in motion) → threshold
  is too low; raise it by 3–5A

---

### Step 2 — Extended (Lower) Hardstop Current Threshold

**Constant:** `EXTENDED_HARDSTOP_CURRENT_THRESHOLD_AMPS` (default: `20.0`)

This is the current level that tells the software the lift has hit the bottom (extended) hardstop
when lowering. It prevents the motors from straining against the floor.

**Procedure:**

1. First complete Step 1 and home the lift (Manip Start → State = RAISED).
2. Press **Manip X** to lower the lift.
3. Watch `Intake/Lift/Motor1/Current` and `Intake/Lift/Motor2/Current` as the lift descends and
   contacts the floor.
4. Note the peak current at contact (example: 28 amps).
5. Open `Constants.java`, find `EXTENDED_HARDSTOP_CURRENT_THRESHOLD_AMPS`, and set it to about
   **5 amps below** that peak (example: set to 23A).
6. Redeploy and re-enable.
7. Home again (Manip Start), then lower again (Manip X).
8. Verify `Intake/Lift/ExtendedHardstop/Active` flips to `1.0` at the exact moment the lift touches
   the floor, and `Intake/State` switches to `LOWERED`.

**Signs it's wrong:**

- `ExtendedHardstop/Active` shows `1.0` while the lift is still in mid-air → threshold is too low;
  raise it by 3–5A
- Lift pushes past the floor (jittering, motor noise) → threshold is too high; lower it by 5A

---

### Step 3 — Measure and Set the Lowered Position

**Constant:** `LOWERED_POSITION_ROTATIONS` (default: `-50.0`)

This is the encoder position target for the fully-lowered position. The extended hardstop detection
(Step 2) is the primary safety stop, but matching this constant to the real position ensures the
motion profile generates a smooth stopping arc that arrives right at the floor.

**Procedure:**

1. Home the lift (Manip Start).
2. Press **Manip X** to lower.
3. Wait until `Intake/State` reads `LOWERED` (command finished).
4. Read `Intake/Lift/Position` — write this number down (example: `-47.3`).
5. Open `Constants.java`, find `LOWERED_POSITION_ROTATIONS`, and update it to match what you
   measured (example: `-47.3`).
6. Redeploy, re-enable, home, and lower again.
7. Verify `Intake/Lift/AtTarget` or `Intake/Lift/PID/AtGoal` shows `1.0` after the lift settles,
   and `Intake/Lift/Position` roughly matches `Intake/Lift/Target`.

---

### Step 4 — Motion Speed and Smoothness

**Constants:**
- `LIFT_MAX_VELOCITY_ROTS_PER_SEC` (default: `20.0`) — how fast the lift moves at peak speed
- `LIFT_MAX_ACCEL_ROTS_PER_SEC_SQ` (default: `10.0`) — how quickly it ramps up and slows down

Watch `Intake/Lift/PID/SetpointVelocity` in Shuffleboard during a raise or lower. You should see it
ramp up from 0, hold near the max value during travel, then ramp back down to 0 as it approaches the
target. This is the trapezoidal shape you want.

**If the lift is too slow:**
- Increase `LIFT_MAX_VELOCITY_ROTS_PER_SEC` by 5 at a time.
- Redeploy and check again. Stop increasing once motion feels appropriately fast but controlled.

**If the lift slams into the hardstop on arrival:**
- The profile is not decelerating enough. Reduce `LIFT_MAX_VELOCITY_ROTS_PER_SEC` by 5, **or**
  reduce `LIFT_MAX_ACCEL_ROTS_PER_SEC_SQ` by 2–3 to give it a longer deceleration ramp.

**If start or stop is jerky:**
- Reduce `LIFT_MAX_ACCEL_ROTS_PER_SEC_SQ` by 2–3. Lower acceleration = softer ramp up and ramp down.

**Good target behavior:** lift starts smoothly, accelerates steadily, cruises, decelerates smoothly,
and stops gently at the hardstop with no bounce or jitter.

---

### Step 5 — PID Gains

**Constants:**
- `LIFT_PID_KP` (default: `0.05`) — the main correction gain; higher = stronger correction
- `LIFT_PID_KD` (default: `0.005`) — dampens oscillation; usually leave near 0
- `LIFT_PID_KI` (default: `0.0`) — leave at 0 unless Step 6 reveals a steady-state error

During normal well-tuned operation, the PID is doing very little — the motion profile does most of
the work and the lift naturally tracks it. The PID only kicks in if the lift lags behind.

**Check for lag:**

1. Home and lower or raise.
2. In Shuffleboard, compare `Intake/Lift/PID/SetpointPosition` to `Intake/Lift/Position`.
3. If `Position` is consistently 3+ rotations behind `SetpointPosition` throughout the move, the
   lift is lagging the profile.

**If lift lags the profile:**
- Increase `LIFT_PID_KP` by `0.01`. Redeploy, re-enable, home, and repeat the raise/lower.
- Continue increasing in `0.01` steps until the lag disappears.

**If the lift oscillates or vibrates at the end of travel:**
- `LIFT_PID_KP` is too high. Reduce it by `0.01`.
- If oscillation persists after reducing KP, try adding `LIFT_PID_KD = 0.002` and increase
  gradually until oscillation stops.

**If `Intake/Lift/Position` consistently reads a bit off from `Intake/Lift/Target` even after the
lift has fully stopped:**
- This is a steady-state error. Try `LIFT_PID_KI = 0.001` as a starting point. Be conservative —
  too much integral gain causes slow oscillation.

---

### Step 6 — Full Cycle Validation

Once Steps 0–5 are complete, run a full cycle at least 5 times in a row:

1. Home (Manip Start) → verify State = `RAISED`, Position ≈ 0
2. Lower (Manip X) → verify State = `LOWERED`, AtGoal = 1.0, no motor noise at floor
3. Intake (hold Manip LT) → verify rollers spin, State = `FEEDING`
4. Raise (Manip Y) → verify State = `RAISED`, Position ≈ 0, smooth deceleration at top

If any step is inconsistent across 5 cycles, revisit the relevant constant above.

---

## Quick Reference — All Tunable Constants

All values in `src/main/java/frc/robot/Constants.java` → `IntakeConstants`.

| Constant | Default | What it controls | Step |
|---|---|---|---|
| `HOMING_CURRENT_THRESHOLD_AMPS` | `20.0` | Retracted (top) hardstop detection current | 1 |
| `EXTENDED_HARDSTOP_CURRENT_THRESHOLD_AMPS` | `20.0` | Extended (bottom) hardstop detection current | 2 |
| `LOWERED_POSITION_ROTATIONS` | `-50.0` | Encoder target for lowered position | 3 |
| `LIFT_MAX_VELOCITY_ROTS_PER_SEC` | `20.0` | Peak speed during profiled raise/lower | 4 |
| `LIFT_MAX_ACCEL_ROTS_PER_SEC_SQ` | `10.0` | Ramp-up / ramp-down rate | 4 |
| `LIFT_PID_KP` | `0.05` | Correction strength (main PID gain) | 5 |
| `LIFT_PID_KD` | `0.005` | Oscillation dampening | 5 |
| `LIFT_PID_KI` | `0.0` | Steady-state error correction (usually leave at 0) | 5 |
| `HOMING_SPEED` | `0.15` | Open-loop speed during homing creep | — |
| `RAISE_SPEED` | `0.4` | Manual raise override speed | — |
| `LOWER_SPEED` | `-0.3` | Manual lower override speed | — |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Homing never finishes (State stays `HOMING`) | `HOMING_CURRENT_THRESHOLD_AMPS` too high | Lower by 5A and redeploy |
| Homing finishes instantly, lift didn't reach top | `HOMING_CURRENT_THRESHOLD_AMPS` too low | Raise by 3–5A and redeploy |
| Lift keeps pushing into the lower hardstop (motor noise) | `EXTENDED_HARDSTOP_CURRENT_THRESHOLD_AMPS` too high | Lower by 5A and redeploy |
| `ExtendedHardstop/Active` shows 1.0 mid-travel | `EXTENDED_HARDSTOP_CURRENT_THRESHOLD_AMPS` too low | Raise by 3–5A and redeploy |
| Lift slams hard into the hardstop on arrival | Max velocity or acceleration too high | Reduce `LIFT_MAX_VELOCITY_ROTS_PER_SEC` by 5 |
| Lift is too slow | `LIFT_MAX_VELOCITY_ROTS_PER_SEC` too low | Increase by 5 and redeploy |
| Lift jiggles or oscillates after stopping | `LIFT_PID_KP` too high | Reduce by 0.01; add small `LIFT_PID_KD` |
| Lift lags behind the profile during travel | `LIFT_PID_KP` too low | Increase by 0.01 per test |
| Position never quite reaches Target after stopping | Steady-state error; try `LIFT_PID_KI = 0.001` | Small value — increase slowly |
| Encoder reads drift over repeated cycles | Normal with relative encoders | Re-home (Manip Start) to re-zero |
