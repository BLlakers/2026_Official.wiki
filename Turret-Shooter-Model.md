Our turret uses a **differential-velocity dual-roller launcher** — a well-established class
of shooter found in FRC (notably 2017 Steamworks and 2022 Rapid React), commercial baseball
pitching machines, and tennis ball launchers. The formal classification is a
**variable-backspin two-degree-of-freedom (2-DOF) launcher**.

Two flywheels of different diameters grip opposite sides of a 5.91" fuel ball as it passes
through a fixed-angle channel. By independently controlling the speed of each flywheel, we
control two physical quantities:

- **Exit velocity** — a function of both flywheel surface speeds
- **Backspin rate** — a function of the *difference* in surface speeds

These two quantities, combined with the fixed launch angle, fully determine the ball's
trajectory through the air.

### 1.1 Why This Design Works

When a spinning ball moves through air, the spin creates an asymmetry in airflow that
produces a lateral force perpendicular to the velocity — the **Magnus effect**. For a ball
with backspin (top surface spinning against the direction of travel), this force acts
**upward**, opposing gravity. This means:

- More backspin → more lift → higher, more arched trajectory
- Less backspin → less lift → flatter, faster trajectory

Combined with raw exit speed, this gives us full control over where the ball lands despite
having a fixed launch angle.

### 1.2 Why "Differential Velocity" Matters

Our front flywheel (3" diameter) and rear flywheel (4" diameter) have different surface
speeds even at the same RPM:

```
v_surface = pi * diameter * RPM / 60
```

At equal RPM, the rear (4") wheel has 1.33x the surface speed of the front (3"). This
asymmetry is inherent to the geometry and must be accounted for in the model.

---

## 2. Physical Parameters

### 2.1 Confirmed Parameters

| Parameter              | Value             | Unit     |
|------------------------|-------------------|----------|
| Ball diameter          | 5.91              | inches   |
| Ball diameter          | 0.15011           | meters   |
| Ball mass (min)        | 0.203             | kg       |
| Ball mass (max)        | 0.227             | kg       |
| Ball mass (nominal)    | 0.215             | kg       |
| Front flywheel (A) dia | 3.0               | inches   |
| Front flywheel (A) dia | 0.0762            | meters   |
| Rear flywheel (B) dia  | 4.0               | inches   |
| Rear flywheel (B) dia  | 0.1016            | meters   |
| Target opening (inside)| 41.73             | inches   |
| Target rim height      | 72.00             | inches   |
| Target rim height      | 1.8288            | meters   |
| Effective scoring radius| 17.91            | inches   |
| Effective scoring radius| 0.4549           | meters   |

### 2.2 Configurable Parameters (Not Yet Confirmed)

| Parameter              | Working Value     | Unit     | Notes                      |
|------------------------|-------------------|----------|----------------------------|
| Launch height          | 15.576            | inches   | Will change with design    |
| Launch height          | 0.3956            | meters   |                            |
| Launch angle           | 23.0              | degrees  | Angle between flywheels; exit angle TBD |
| Required vertical rise | 56.424            | inches   | Derived: 72.00 - 15.576   |
| Required vertical rise | 1.4332            | meters   |                            |

### 2.3 To Be Determined (Calibration)

| Parameter                   | Symbol | Notes                              |
|-----------------------------|--------|------------------------------------|
| Drag coefficient            | C_d    | From video trajectory analysis     |
| Magnus coefficient          | C_M    | From video trajectory analysis     |
| Energy transfer efficiency  | eta    | Ratio of ball speed to wheel speed |
| Confirmed exit angle        | theta_0| From video at known RPMs           |

---

## 3. The Physics Model (Grey-Box Approach)

We use a **grey-box model**: the equations come from physics, but 3-4 key coefficients are
determined empirically from test shots. This gives us the generalization power of a physics
model (works at any range, any robot speed) with the accuracy of measured data.

### 3.1 Coordinate System

- **x**: horizontal distance from turret to target (positive toward target)
- **y**: vertical distance from floor (positive upward)
- Origin: ball center at moment of release
- Launch position: `(0, h_launch)` where `h_launch = 0.3956 m`

### 3.2 Launch Conditions

The flywheel surface speeds determine exit velocity and spin:

```
v_A = pi * d_A * rpm_A / 60     (front flywheel surface speed, m/s)
v_B = pi * d_B * rpm_B / 60     (rear flywheel surface speed, m/s)
```

The ball exit conditions (to be refined during calibration):

```
v_exit = eta * (v_A + v_B) / 2                          (exit speed, m/s)
omega  = eta_spin * (v_A - v_B) / ball_diameter          (backspin rate, rad/s)

v_x0 = v_exit * cos(theta_0)                             (initial horizontal velocity)
v_y0 = v_exit * sin(theta_0)                             (initial vertical velocity)
```

Where:
- `eta` is the linear energy transfer efficiency (typically 0.5 - 0.8 for compliant balls)
- `eta_spin` is the spin transfer efficiency (may differ from `eta`)
- `theta_0` is the exit angle (working value: 23 degrees)

Note: the sign convention for `omega` assumes `v_A > v_B` produces backspin (lift). If the
front flywheel contacts the top of the ball and the rear contacts the bottom, a faster front
wheel spins the ball backward relative to its travel direction — producing backspin. This
must be confirmed during calibration.

### 3.3 Forces During Flight

Three forces act on the ball after release:

**Gravity:**
```
F_gravity = -m * g          (downward, g = 9.81 m/s^2)
```

**Aerodynamic Drag (opposes motion):**
```
F_drag = -0.5 * rho * C_d * A * |v| * v

Where:
  rho = 1.225 kg/m^3         (air density at sea level)
  A   = pi * r^2              (cross-sectional area, r = ball_diameter / 2)
  C_d = drag coefficient      (TBD, typical range 0.3 - 0.5 for a rough sphere)
  |v| = sqrt(vx^2 + vy^2)    (speed magnitude)
```

**Magnus Force (perpendicular to velocity, due to spin):**
```
F_magnus = 0.5 * rho * C_M * A * r * omega * |v|

Direction: perpendicular to velocity, in the direction that backspin produces lift.

For a 2D trajectory in the vertical plane:
  F_magnus_x = -F_magnus * (vy / |v|)
  F_magnus_y = +F_magnus * (vx / |v|)
```

Where `C_M` is the Magnus coefficient (TBD, typically 0.1 - 0.6 depending on surface
roughness and spin parameter).

### 3.4 Equations of Motion

The trajectory is governed by coupled ODEs:

```
dx/dt  = vx
dy/dt  = vy

dvx/dt = (-0.5 * rho * C_d * A * |v| * vx  -  0.5 * rho * C_M * A * r * omega * vy) / m
dvy/dt = (-0.5 * rho * C_d * A * |v| * vy  +  0.5 * rho * C_M * A * r * omega * vx) / m  -  g
```

These are solved numerically (e.g., RK4 integration) from launch to the moment the ball
crosses the target's horizontal distance.

### 3.5 Spin Decay

Ball spin decays during flight due to air resistance on the spinning surface:

```
d(omega)/dt = -k_spin * omega
```

Where `k_spin` is a spin decay constant. For short flight times (< 1 second), spin decay is
small and can initially be neglected. We revisit this during calibration if long-range shots
show systematic error.

### 3.6 Success Criteria

A shot is successful when, at horizontal distance `d` from the turret:

1. `y >= 72.00 inches` (ball clears the funnel rim)
2. `vy < 0` (ball is descending)
3. `|lateral_error| < 17.91 inches` (ball center within the opening)

### 3.7 Move-and-Shoot Correction

When the robot is moving, the ball inherits the chassis velocity at launch. In the field
frame:

```
v_x0_field = v_exit * cos(theta_0) + v_robot_toward_target
v_y0_field = v_exit * sin(theta_0)
v_lateral  = v_robot_perpendicular_to_target
```

The lateral component requires a **yaw lead angle** on the turret:

```
lead_angle = arctan(v_lateral * t_flight / d_target)
```

Since `t_flight` depends on the trajectory (which depends on the lead angle), this is solved
iteratively — but converges in 2-3 iterations because the correction is small.

The forward/backward robot velocity component is compensated by adjusting the flywheel
speeds — the solver treats `v_robot_toward_target` as an offset to the required exit velocity.

---

## 4. Inverse Solver

The runtime problem: given `(distance_to_target, target_height, robot_velocity)`, find
`(rpm_A, rpm_B)`.

### 4.1 Approach

1. Compute required field-frame launch velocity after chassis velocity compensation
2. Sweep or numerically solve for `(v_exit, omega)` pairs that produce a trajectory
   hitting the target
3. From the valid family of solutions, select the one with the **steepest descent angle**
   at the target (maximizes scoring tolerance)
4. Map `(v_exit, omega)` back to `(rpm_A, rpm_B)` via the inverse of the launch model

### 4.2 Lookup Table Optimization

While the physics model runs the solver, we can pre-compute a lookup table at boot for
common distances (e.g., every 0.25m from 1m to 10m). At runtime, interpolate from this
table for speed, and fall back to the full solver only if the robot is at an unusual
position.

---

## 5. Calibration Plan

### 5.1 Equipment Needed

- Shooter mechanism (mounted at competition launch height if possible)
- Tethered laptop running driver station + telemetry logging
- **Level-mounted camera** (tripod, positioned perpendicular to the shooting plane)
  - Camera should be far enough away to capture full trajectory without panning
  - Record at 60fps minimum (120fps preferred for better position resolution)
  - Place a **known-length reference object** in the frame (e.g., a meter stick taped to
    a stand at launch height) for pixel-to-meter calibration
- Tape measure for ground distances
- Masking tape for floor distance markers (every 1 meter from the shooter)
- Ball supply (minimum 10 balls for consistency averaging)

### 5.2 Camera Setup

The camera is our primary measurement instrument. Proper setup is critical.

1. **Position**: Place the camera perpendicular to the shooting direction, at approximately
   the midpoint height of the expected trajectories (~1.5m). Distance from the shooting
   lane: far enough to capture the full arc (10-15 feet to the side).

2. **Level**: Use a bubble level or phone level app on the tripod. The camera must be
   perfectly level so that "up" in the frame is truly vertical. Even 1-2 degrees of tilt
   corrupts angle measurements.

3. **Reference markers**: Place visible markers at known positions in the frame:
   - A vertical pole or stick of known length (for pixel-to-meter Y scaling)
   - Floor markers at known horizontal distances (for pixel-to-meter X scaling)
   - These don't need to be at the same depth as the ball — but should be in the same
     plane as the ball trajectory.

4. **Background**: A plain, contrasting background behind the trajectory makes the ball
   easier to track in video. A dark curtain or wall works well. Avoid cluttered
   backgrounds.

5. **Lighting**: Bright, even lighting. Avoid backlighting (windows behind the trajectory).
   Gym overhead lighting is usually fine.

### 5.3 Test Session 1: Exit Angle Confirmation

**Goal**: Confirm the actual ball exit angle at multiple flywheel speed combinations.

**Procedure**:

1. Set both flywheels to the **same RPM** (eliminates spin variable)
2. Run at 3 speed levels: low (2000 RPM), medium (4000 RPM), high (6000 RPM)
3. Fire 5 balls at each speed level
4. From the video, measure the angle of the ball's velocity vector in the first ~6 inches
   of travel after leaving the flywheels (before drag/gravity have significant effect)

**What to record**:

| Shot # | rpm_A | rpm_B | Measured exit angle | Exit speed (if measurable) |
|--------|-------|-------|---------------------|---------------------------|

**Analysis**: If the exit angle is consistent across speeds (within 2-3 degrees), the
fixed-angle assumption is validated and we have our `theta_0`. If it varies with speed,
we need an angle model as a function of velocity.

### 5.4 Test Session 2: Energy Transfer Efficiency

**Goal**: Determine `eta` — the ratio of ball exit speed to average flywheel surface speed.

**Procedure**:

1. Set both flywheels to equal RPM (no spin)
2. Test at 5 speed levels: 1500, 2500, 3500, 4500, 5500 RPM
3. Fire 5 balls at each level
4. From video, measure the ball's position at two frames shortly after launch to compute
   exit speed: `v = delta_position / delta_time`

**What to record**:

| Shot # | rpm_A | rpm_B | Calculated surface speed avg | Measured exit speed | eta |
|--------|-------|-------|------------------------------|--------------------|----|

**Analysis**: Plot measured exit speed vs. calculated average surface speed. The slope is
`eta`. If the relationship is nonlinear, we fit a curve instead of a constant.

### 5.5 Test Session 3: Drag Coefficient

**Goal**: Determine `C_d` from trajectory droop at known launch conditions.

**Procedure**:

1. Set both flywheels to equal RPM (no spin, eliminates Magnus)
2. Fire at medium-high speed (4000-5000 RPM) to get a clear trajectory arc
3. Fire 5 balls
4. From video, extract the full trajectory: ball position at every frame from launch to
   landing (or as far as visible)

**What to record**: Frame-by-frame `(x, y)` positions for each shot.

**Analysis**: With known `v_exit`, `theta_0`, and no Magnus (equal RPM = no spin), the only
unknown in the trajectory equations is `C_d`. Fit the model to the observed trajectory data
by adjusting `C_d` to minimize position error. Typical expected range: 0.3 to 0.5.

### 5.6 Test Session 4: Magnus Coefficient

**Goal**: Determine `C_M` from trajectory differences when spin is introduced.

**Procedure**:

1. Set rear flywheel (B) to a fixed RPM (e.g., 4000)
2. Vary front flywheel (A) to create spin differentials:
   - A = 3000 (rear-dominant, low backspin)
   - A = 4000 (equal, no backspin — baseline)
   - A = 5000 (front-dominant, moderate backspin)
   - A = 6000 (front-dominant, high backspin)
3. Fire 5 balls at each setting
4. Extract full trajectories from video

**What to record**: Frame-by-frame `(x, y)` positions at each spin setting, plus the
baseline (equal RPM) trajectory from Session 3.

**Analysis**: The difference between the spinning and non-spinning trajectories is due to
Magnus force. With `C_d` already known from Session 3, `C_M` is the only remaining unknown.
Fit to minimize trajectory error across all spin conditions simultaneously.

### 5.7 Test Session 5: Spin Transfer Efficiency

**Goal**: Determine `eta_spin` — how efficiently the flywheel speed difference translates
to ball spin.

**Procedure**: This may not require a separate session. If the Magnus coefficient fitting in
Session 4 produces consistent results when `eta_spin = eta`, then they're the same. If not,
`eta_spin` absorbs the discrepancy.

Alternatively, if a high-speed camera is available (240fps+), you can directly observe ball
spin rate by tracking markings on the ball.

### 5.8 Quick Validation Protocol

After calibrating all coefficients, validate the model end-to-end:

1. Place a target (bucket or box) at a known distance
2. Input the distance into the model, get predicted `(rpm_A, rpm_B)`
3. Fire 10 balls at those settings
4. Measure hit rate and average miss distance

**Repeat at 3 distances**: near (2m), medium (4m), far (6m).

**Acceptance criteria**: 80%+ hit rate at each distance on a target the size of the hub
opening. If the model is well-calibrated, this should be achievable.

---

## 6. Calibration Data Reduction (Video Analysis)

### 6.1 Frame-by-Frame Extraction

For each test shot recorded on video:

1. Import video into a frame-by-frame analysis tool (Tracker, Kinovea, or even a Python
   script with OpenCV)
2. Calibrate the pixel-to-meter scale using the reference object in the frame
3. Mark the ball center position in each frame from launch to landing
4. Export as a table of `(time, x, y)` values

### 6.2 Recommended Software

- **Tracker** (physlets.org/tracker) — free, designed for physics video analysis, has
  built-in calibration tools. Widely used in FRC and physics education.
- **Kinovea** — free, sports-oriented video analysis with angle and distance tools
- **Custom Python + OpenCV** — if you want automation, detect the ball by color/shape
  thresholding and extract positions programmatically

### 6.3 Accuracy Considerations

- At 60fps, a ball traveling 10 m/s moves ~17cm between frames. This limits position
  accuracy near the launch point. 120fps halves this to ~8cm.
- The ball will appear slightly blurred at high speed — use the leading edge consistently
  for position marking.
- Average multiple shots at the same settings to reduce measurement noise.

---

## 7. Implementation Sequence

1. **Build the trajectory simulator** (Java, runnable offline or in unit tests)
2. **Conduct calibration Sessions 1-4** in the gym
3. **Fit coefficients** from video data
4. **Validate** with the quick validation protocol (Session 5.8)
5. **Integrate the inverse solver** into robot code as a subsystem/utility
6. **Build the runtime pipeline**: pose estimator → distance calc → solver → flywheel
   commands
7. **Add move-and-shoot compensation** using chassis velocity from odometry
8. **Field test** with increasing robot speeds

---

## 8. Configuration Parameters in Code

All physical parameters should be centralized in a `ShooterModelContext` (following the
project's existing Context pattern) so they can be tuned without code changes:

```java
ShooterModelContext.builder()
    .ballMassKg(0.215)
    .ballDiameterMeters(0.15011)
    .frontFlywheelDiameterMeters(0.0762)
    .rearFlywheelDiameterMeters(0.1016)
    .launchHeightMeters(0.3956)
    .launchAngleDegrees(23.0)
    .targetHeightMeters(1.8288)
    .targetOpeningDiameterMeters(1.05994)
    .dragCoefficient(0.40)           // calibrated
    .magnusCoefficient(0.30)         // calibrated
    .energyTransferEfficiency(0.65)  // calibrated
    .spinTransferEfficiency(0.65)    // calibrated
    .build();
```

---

## Appendix A: Quick Reference — Surface Speed Formula

```
Surface speed (m/s) = pi * diameter_meters * RPM / 60

Front flywheel (3" = 0.0762m):
  v_A = 0.003990 * rpm_A

Rear flywheel (4" = 0.1016m):
  v_B = 0.005320 * rpm_B

At equal RPM, v_B / v_A = 1.333
```

## Appendix B: Spin Parameter

The **spin parameter** is a dimensionless number that characterizes the importance of
Magnus effect for a given shot:

```
S = omega * r / |v|
```

Where `r` is ball radius, `omega` is spin rate, and `|v|` is flight speed.

- S < 0.1: spin effects negligible
- S ~ 0.2-0.4: moderate Magnus influence (typical operating range)
- S > 0.5: spin-dominated flight (unlikely in our system)

This is useful for sanity-checking whether the model's spin effects are in a physically
reasonable range.
