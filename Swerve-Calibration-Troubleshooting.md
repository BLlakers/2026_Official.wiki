This document summarizes the known and probable causes of erratic swerve module behavior
following the BL motor replacement on 2026-02-24, explains what is (and is not) a
calibration error, and provides a concrete step-by-step diagnostic procedure for the next
session.

---

## Summary: Most Probable Issues and Fixes

| # | Issue | Likely Symptom | Fix |
|---|-------|----------------|-----|
| 1 | BL turn motor polarity unknown after replacement | BL oscillates / ratchets; other three modules stable | REV Hardware Client: toggle Inverted on BL SPARK MAX, burn to flash (same as RR was done) |
| 2 | BL encoder offset not re-measured after motor replacement | BL slowly spins at rest; large persistent angle error | Re-run calibration procedure for BL only after verifying polarity |
| 3 | DIO encoder cable disturbed during motor replacement | Any module reads wrong angle; values don't track wheel rotation | Physically inspect DIO 3 connector; run manual rotation test |
| 4 | FL and BL drive motors inverted incorrectly (code bug, pending) | FL and BL drive backward | Set `inverted(true)` for FL and BL in `DrivetrainContext.java` |

**The calibration procedure itself (zero offsets → deploy → align → read AbsolutePosition →
set offset → deploy) is mathematically correct. The procedure is not the problem.**

---

## What Is Working Correctly

Before troubleshooting, it is important to know what has already been fixed and confirmed:

- `MathUtil.angleModulus` correctly computes shortest-path angle error (replaced the buggy
  `closestAngleCalculator` from 2025)
- `lastAngle` tracking prevents `optimize()` flip-flop oscillation at the 90° boundary
- Zero-speed deadband stops motors cleanly when no driver input is commanded
- Turn motor current limiting (`smartCurrentLimit(25 A)`) is configured on all four SPARK MAX
  controllers
- Global `-turnOutput` negation correctly compensates for turn motor polarity on FL, FR, and
  BR (RR was hardware-corrected in REV Hardware Client previously)
- Drive/turn max speed constants are correctly split (`MAX_DRIVE_MOTOR_SPEED = 14.25 ft/s`
  for drive, `MAX_TURN_MOTOR_SPEED = 12.5 ft/s` for turn angular speed calculation)

The control loop is fundamentally sound. The remaining problems are hardware verification
gaps created by the BL motor replacement, plus one unresolved code fix on drive inversion.

---

## Issue 1 — BL Turn Motor Polarity (Most Likely Root Cause of Oscillation)

### What it is

The global `-turnOutput` negation in `SwerveModule.java` was established when the original
BL motor was installed. FL, FR, and BL all shared the same physical polarity (motor spins
opposite to encoder's positive direction). RR had opposite polarity and was corrected in
hardware via REV Hardware Client.

When the BL motor was physically replaced, the new motor's wiring polarity is unknown. If
the replacement motor is wired with opposite polarity from the original:

- The `-turnOutput` negation that stabilizes the other three modules now **destabilizes BL**
- The control loop becomes a positive feedback loop
- BL oscillates rapidly regardless of how correct the encoder offset is
- This looks exactly like "ratcheting / snapping back and forth"

### How to diagnose

1. Open REV Hardware Client. Connect to the BL turn motor SPARK MAX (CAN ID 8).
2. Open the **TurnMotor/Encoder/AbsolutePosition** for BL in SmartDashboard (or watch the
   raw encoder value in REV Hardware Client).
3. Send a **+10% signal** to the BL turn motor from REV Hardware Client.
4. Observe the encoder reading:

   | Encoder direction | Meaning | Action needed |
   |-------------------|---------|---------------|
   | Value **increases** | Polarity is correct for current code | No hardware change needed |
   | Value **decreases** | Polarity is inverted — motor fights the control loop | Toggle "Inverted" in REV Hardware Client, burn to flash |

5. Repeat the test after any hardware change to confirm.

### How to fix (if polarity is inverted)

In REV Hardware Client, with BL SPARK MAX connected:
1. Navigate to the motor configuration tab
2. Toggle the **Inverted** checkbox
3. Click **Burn Flash**
4. Re-test: +10% signal should now cause encoder value to increase

> **Note:** This is exactly the same fix that was applied to RR previously. The physical
> wiring of the motor is not changed — the inversion is stored in the SPARK MAX controller
> flash memory.

---

## Issue 2 — BL Encoder Offset Must Be Re-Measured

### What it is

The current BL encoder offset is:

```
blTurnEncoderOffset = 6.056   (Constants.java:378)
```

`2π = 6.2832`. This means the BL wheel was pointing straight forward when the encoder read
96.4% of its full range — right at the wraparound boundary. Two problems follow from this:

1. **The offset was recorded before the replacement motor was installed.** Any mechanical
   disturbance during the motor swap (even a slight rotation of the module) invalidates this
   value. A wrong offset produces a persistent angle error at rest, which drives the turn
   motor continuously.

2. **Near the wraparound boundary, small encoder noise causes large apparent errors.** If
   the encoder reads 6.30 instead of 6.05 due to cable flex or electrical noise, the
   corrected angle jumps from ~0 to ~6.0 radians — a 344° phantom error. The proportional
   controller then drives the motor at 60% output while the encoder oscillates near the
   boundary.

This was identified as an open item in `MOTOR_FAILURE.md` and has not yet been addressed.

### How to fix

After verifying polarity (Issue 1) and encoder connectivity (Issue 3), re-run the
calibration procedure for BL:

1. In `Constants.java`, set `blTurnEncoderOffset = 0.0` (leave FL, FR, BR unchanged)
2. Deploy code to the robot on blocks
3. Use a straight edge to align the BL wheel straight forward (parallel to the robot
   centerline, in the direction of forward travel)
4. In SmartDashboard, read the value at:
   `DriveTrain/Swerve Module/Back Left/TurnMotor/Encoder/AbsolutePosition`
5. Set `blTurnEncoderOffset` to exactly that value
6. Deploy code again
7. Confirm: with robot disabled, the BL `TurnMotor/Encoder/AbsolutePosition` should read
   near **0.0** when the wheel is aligned straight forward

> **Tip:** If the raw reading (step 4) is very close to 0.0 or very close to 6.28, the
> wheel is near the wraparound boundary. If possible, physically rotate the wheel to a
> position where it reads near 3.0 (180°) and use that as the reference direction instead —
> though this requires re-defining "forward" in software and is an advanced step. For now,
> proceed with the standard procedure; the boundary sensitivity is a secondary concern.

---

## Issue 3 — DIO Encoder Cable May Have Been Disturbed

### What it is

The four CTRE SRX Mag Encoders are connected to the RoboRIO DIO ports (not the CAN bus).
The BL encoder is on DIO port 3. During the motor replacement on 2026-02-24, any mechanical
work near the BL encoder cable or the RoboRIO DIO header could have:

- Partially unseated the DIO connector
- Bent a pin on the DIO header
- Accidentally swapped the BL cable with another module's cable

The code does **not** check `turningMotorEncoder.isConnected()` anywhere in
`SwerveModule.java`. If the encoder signal is absent or intermittent, `get()` returns stale
or bogus values and the control loop receives false angle readings with no warning.

### How to diagnose

**Physical inspection (no power needed):**
- Inspect the DIO cable running from the BL swerve module to the RoboRIO DIO port 3
- Check both ends: the encoder PWM connector and the RoboRIO DIO header pins
- Look for bent pins, partial seating, or a cable that has been pulled tight

**Manual rotation test (robot power on, robot DISABLED):**

1. Open SmartDashboard / Shuffleboard. Watch all four `AbsolutePosition` values:
   - `DriveTrain/Swerve Module/Front Left/TurnMotor/Encoder/AbsolutePosition`
   - `DriveTrain/Swerve Module/Front Right/TurnMotor/Encoder/AbsolutePosition`
   - `DriveTrain/Swerve Module/Back Left/TurnMotor/Encoder/AbsolutePosition`
   - `DriveTrain/Swerve Module/Back Right/TurnMotor/Encoder/AbsolutePosition`

2. Slowly rotate the **BL** wheel by hand, 360°. **Only the BL value should change.**
   If a different module's value changes, a DIO cable is plugged into the wrong port.

3. Repeat for each module — rotate FR, FL, BR in isolation and confirm only the matching
   entry changes.

4. While rotating BL, confirm the value changes **smoothly and continuously** through the
   full range. Intermittent jumps or frozen readings indicate a bad connection.

### DIO port assignments (for reference)

| Module | DIO Port | CAN ID (Turn) | Offset constant |
|--------|----------|---------------|-----------------|
| Front Left | DIO 0 | CAN 2 | `flTurnEncoderOffset` |
| Front Right | DIO 1 | CAN 4 | `frTurnEncoderOffset` |
| Back Right | DIO 2 | CAN 6 | `brTurnEncoderOffset` |
| Back Left | DIO 3 | CAN 8 | `blTurnEncoderOffset` |

---

## Issue 4 — FL and BL Drive Motors Inverted Incorrectly (Code Bug)

### What it is

This is a known pending fix documented in `SWERVE_CALIBRATION_REPORT.md` (Issue 5) that
has not yet been applied. Current state in `DrivetrainContext.java`:

| Module | `inverted` value | Correct value |
|--------|-----------------|---------------|
| Front Left | `false` | `true` |
| Front Right | `true` | `true` ✓ |
| Back Right | `true` | `true` ✓ |
| Back Left | `false` | `true` |

The `inverted` flag controls only the **drive motor** (not the turn motor). A wrong value
does **not** cause oscillation or spinning — it causes FL and BL to drive backward relative
to what the kinematics expects when the joystick is pushed forward.

This will only become apparent once the turn motors are stable. The symptom is the robot
translating backward or rotating unexpectedly when a forward joystick input is given.

### How to fix

In `DrivetrainContext.java`, update the two incorrect entries:

```java
// Front Left (line ~46)
.inverted(true)   // was false

// Back Left (line ~76)
.inverted(true)   // was false
```

Rebuild and deploy. Verify by pushing the joystick straight forward — all four wheels
should drive in the same direction and the robot should move forward.

---

## Calibration Procedure Reference

The standard procedure is correct. Follow this sequence exactly:

```
1. Set all four offsets to 0.0 in Constants.java TurnEncoderOffsets class
2. Deploy code to the robot on blocks
3. Use a straight edge to align all four wheels straight forward
   (parallel to robot centerline, same direction as forward travel)
4. In SmartDashboard, read each module's AbsolutePosition:
      DriveTrain/Swerve Module/<Name>/TurnMotor/Encoder/AbsolutePosition
5. Enter those four values as the new offsets in Constants.java
6. Deploy code again
7. Confirm: each module's AbsolutePosition reads near 0.0 with wheels aligned forward
8. Enable robot at low speed and verify drive direction (see Issue 4 above)
```

**Important:** Run the full procedure only after Issues 1, 2, and 3 are resolved. Running
calibration on top of a polarity problem or a bad encoder connection will produce offsets
that appear to work at rest but cause oscillation under motion.

---

## Recommended Order of Operations at Next Session

Work through these steps in order. Verify each step before proceeding to the next.

**Before powering up motors:**
- [ ] Physically inspect BL DIO 3 cable at both ends
- [ ] Inspect all four DIO cables while at it — look for bent pins or loose connectors

**Robot powered on, motors DISABLED (safe mode):**
- [ ] Manual rotation test: rotate each wheel by hand, confirm only the correct
      SmartDashboard entry changes
- [ ] Confirm BL AbsolutePosition changes smoothly through full rotation (no freezes or jumps)

**REV Hardware Client (motors powered, robot DISABLED):**
- [ ] Test BL turn motor polarity: send +10% signal, confirm encoder value increases
- [ ] If encoder decreases: toggle Inverted on BL SPARK MAX, burn to flash, re-test
- [ ] Optionally verify FL, FR, BR polarity the same way to confirm they are still correct

**Code changes (make before next deploy):**
- [ ] Fix FL `inverted(true)` in `DrivetrainContext.java`
- [ ] Fix BL `inverted(true)` in `DrivetrainContext.java`

**Calibration (after hardware is verified):**
- [ ] Re-calibrate BL offset using the procedure above
- [ ] Re-calibrate all four modules if any DIO cable was found to be swapped

**First enable (low speed on blocks):**
- [ ] Watch `Turn/AngleError` for all four modules — should be near 0.0 at rest with no
      driver input
- [ ] Watch `Turn/OutputPercent` — any module sustaining output above ~15% at rest with
      no driver input is a flag to stop and investigate before increasing speed
- [ ] Test drive direction — push joystick forward, confirm all four wheels drive forward

---

## Key Lesson: Calibration vs. Control Loop Problems

A recurring source of confusion during this bring-up: **calibration errors and control loop
errors produce similar symptoms but have completely different root causes.**

| Symptom | Possible cause | Category |
|---------|---------------|----------|
| Module slowly spins continuously at rest | Wrong offset (bad calibration) | Calibration |
| Module ratchets back and forth rapidly | Motor polarity mismatch (unstable feedback) | Hardware / Control loop |
| Module spins wildly when speed is increased | Large persistent angle error + high gain | Calibration or encoder fault |
| Module drives backward | Wrong drive motor `inverted` flag | Code |
| Module reads random/frozen angle | Disconnected or intermittent DIO encoder | Hardware |

When a module oscillates at high frequency ("ratcheting"), no amount of re-calibration
will fix it. The control loop itself is unstable due to a polarity mismatch. Fix the
hardware polarity first, then calibrate.

When a module has a persistent angle error at rest (slowly spinning), the offset is wrong
or the encoder is faulty. Fix the encoder connection first, then re-calibrate.

---

## Related Documents

- `SWERVE_CALIBRATION_REPORT.md` — Full history of all control loop bugs discovered and
  fixed during initial bring-up (sign bug, flip-flop oscillation, polarity mismatch, RR
  hardware fix)
- `MOTOR_FAILURE.md` — Root cause analysis of the BL motor smoke event on 2026-02-24,
  including the open items that led to this document
