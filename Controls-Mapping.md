Three Xbox controllers are used. All non-driving functions are on the manipulator controller.
The debug controller is reserved for bring-up testing and overrides.

---

## Controller Summary

| Port | Controller | Role |
|---|---|---|
| USB 0 | Driver Controller | Swerve driving only |
| USB 1 | Manipulator Controller | All mechanism operation |
| USB 2 | Debug Controller | Bring-up testing / overrides |

---

## USB 0 — Driver Controller

Responsible for all driving. No mechanism controls.

| Input | Action | Notes |
|---|---|---|
| Left stick X/Y | Translation (strafe / forward-back) | Field-relative |
| Right stick X | Rotation | Field-relative |
| Right trigger | Throttle / acceleration multiplier | |
| Right stick click | Toggle wheel lock (X-pattern) | Defense / stability |
| B button | Reset NavX heading | Use when field-relative drifts |

**Removed this season:** Left trigger half-speed mode (was `≥0.5 threshold`). Driver left
trigger is now unbound.

---

## USB 1 — Manipulator Controller

Responsible for all mechanism operation. Subsystems are only active when their feature flags
are enabled (see `INT_NEXT.md`).

### Intake

| Input | Action | Subsystem | Notes |
|---|---|---|---|
| Left trigger (hold) | Intake rollers run — collect balls | `IntakeSubsystem` | Released = stop |
| Left bumper (hold) | Intake rollers reverse — eject balls | `IntakeSubsystem` | Released = stop |
| Y button | Raise intake to stowed position | `IntakeSubsystem` | For climb clearance |
| X button | Lower intake to match position | `IntakeSubsystem` | |
| Start button | Re-home intake lift | `IntakeSubsystem` | Raises to retracted hardstop, zeros encoders |

### Fuel Delivery (Relay + Indexer + Shooter)

All three subsystems run in parallel via `Commands.parallel()`. If any one is not enabled, the
entire group is inactive.

| Input | Action | Subsystems | Notes |
|---|---|---|---|
| Right trigger (hold) | Fire — relay + indexer + shooter run forward | `RelaySubsystem` `IndexerSubsystem` `ShooterSubsystem` | Released = all stop |
| Right bumper (hold) | Reverse / jam clear — all three reverse | `RelaySubsystem` `IndexerSubsystem` `ShooterSubsystem` | Released = all stop |

> **Future:** Once the physics-based inverse solver (see `SHOOTER.md`) is integrated, right
> trigger will also pass distance-to-target from `TurretTracker` to the shooter for calibrated
> RPM targeting instead of fixed open-loop speed.

### Climb

| Input | Action | Subsystem | Notes |
|---|---|---|---|
| A button | Climb next bar | `ClimbSubsystem` | Retracts to engage passive hooks; auto-stops |
| B button | Extend telescope to next bar | `ClimbSubsystem` | Position-based; auto-stops |
| Back button | Re-home climb | `ClimbSubsystem` | Lowers to ground, zeros encoder |

### ⚠️ Climb Manual Overrides — No Button Assigned

Manual retract and manual extend overrides were displaced from LB/RB when intake eject (LB)
and fuel delivery reverse (RB) were assigned. **These overrides currently have no binding.**

Candidates for reassignment (confirm with drive team):
- Chord: `Back + A` / `Back + B`
- Debug controller LB / RB
- Stick clicks: left stick click / right stick click

### Unbound Buttons (Available)

| Button | Status |
|---|---|
| Left stick click | Unbound |
| Right stick click | Unbound |
| Left stick X/Y axis | Unbound |
| Right stick X/Y axis | Unbound |
| D-pad (all directions) | Unbound |

---

## USB 2 — Debug Controller

Used during bring-up, bench testing, and tuning. Not used during matches.

| Input | Action | Subsystem | Notes |
|---|---|---|---|
| D-pad left (hold) | Jog turret left (CCW) | `TurretSubsystem` | Should produce positive encoder counts |
| D-pad right (hold) | Jog turret right (CW) | `TurretSubsystem` | Should produce negative encoder counts |
| Left bumper | Reserved | — | Candidate for mirror of manip LB (intake reverse) |
| Right bumper | Reserved | — | Candidate for mirror of manip RB (fuel delivery reverse) |

> Turret jog TODO: Remove or gate these bindings behind a lab/sim mode once closed-loop
> tracking via `TurretTracker` is validated on the physical robot.

---

## Turret Tracking (Automatic — No Button Required)

When both `ENABLE_TURRET` and `ENABLE_TURRET_TRACKER` are `true`, the turret tracks
automatically as the default command:

```
turretSubsystem.setDefaultCommand(
    turretSubsystem.getTrackCommand(turretTracker::getTurretAngleDegrees))
```

The `TurretTracker` computes the required aim angle each loop cycle from the robot's pose
estimate and the hub center position. No driver input is needed. The turret automatically
switches between `SHOOTING` mode (aim at hub) and `PASSING` mode (aim at midfield lob target)
based on whether the robot has crossed past the hub.

---

## Mirroring Manipulation Controls to Driver Controller

The team has discussed the possibility of duplicating manipulation controls across both
controllers so either operator can activate mechanisms in a pinch.

**If this is implemented**, several conflicts must be resolved first:

| Conflict | Issue |
|---|---|
| Driver left trigger | Currently unbound on driver; safe to mirror manip LT (intake run) |
| Driver left bumper | Currently unbound; safe to mirror manip LB (intake reverse) |
| Driver right trigger | **CONFLICT** — currently the throttle/acceleration input. Cannot be mirrored to relay+indexer+shooter fire without removing or reworking drive acceleration. |
| Driver right bumper | Currently unbound; could mirror manip RB (fuel delivery reverse) |
| Driver A / B / Back | Currently unbound; could mirror climb commands — but **high risk**: accidental climb activation while driving is dangerous |

**Recommended approach if mirroring is desired:**
- Mirror only the intake roller (LT/LB) and fuel delivery (RB) to the driver controller
- Leave climb commands on manipulator only — risk of accidental activation is too high
- Leave right trigger as throttle — do not mirror the fire command to driver
- Gate mirrored bindings with a separate feature flag or a held modifier (e.g., driver must
  hold Back while pressing the button) to prevent accidental activation

---

## Full Button Map Summary

### Driver Controller (USB 0)

```
Left Stick       → Translation
Right Stick X    → Rotation
Right Trigger    → Throttle
Left Trigger     → (unbound)
Left Bumper      → (unbound)
Right Bumper     → (unbound)
Right Stick Click → Wheel lock toggle
Left Stick Click → (unbound)
A                → (unbound)
B                → Reset NavX heading
X                → (unbound)
Y                → (unbound)
Start            → (unbound)
Back             → (unbound)
D-pad            → (unbound)
```

### Manipulator Controller (USB 1)

```
Left Trigger     → Intake rollers run (hold)
Left Bumper      → Intake rollers reverse (hold)
Right Trigger    → Relay + Indexer + Shooter fire (hold)
Right Bumper     → Relay + Indexer + Shooter reverse (hold)
A                → Climb next bar
B                → Extend telescope to next bar
X                → Lower intake
Y                → Raise intake
Start            → Re-home intake
Back             → Re-home climb
Left Stick Click  → (unbound — climb manual override candidate)
Right Stick Click → (unbound — climb manual override candidate)
Left Stick Axes  → (unbound)
Right Stick Axes → (unbound)
D-pad            → (unbound)
```

### Debug Controller (USB 2)

```
D-pad Left       → Turret jog left / CCW (hold)
D-pad Right      → Turret jog right / CW (hold)
Left Bumper      → Reserved (candidate: mirror manip LB — intake reverse)
Right Bumper     → Reserved (candidate: mirror manip RB — fuel delivery reverse)
All others       → (unbound — available for additional bring-up tests)
```
