This guide walks through deploying the codebase to the test bot for the first time, with a focus on positioning and calibrating PhotonVision cameras.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Network & Hardware Setup](#network--hardware-setup)
- [Building & Deploying](#building--deploying)
- [First Boot Checklist](#first-boot-checklist)
- [PhotonVision Camera Setup](#photonvision-camera-setup)
- [Camera Calibration Workflow](#camera-calibration-workflow)
- [Updating Camera Transforms in Code](#updating-camera-transforms-in-code)
- [Vision Tuning Parameter Reference](#vision-tuning-parameter-reference)
- [Validating Vision Pose Estimation](#validating-vision-pose-estimation)
- [Monitoring & Telemetry](#monitoring--telemetry)
- [Troubleshooting](#troubleshooting)
- [Code Changes Checklist](#code-changes-checklist)

---

## Prerequisites

Before arriving at the test bot:

### On Your Laptop

| Tool | Purpose | Install |
|------|---------|---------|
| **WPILib 2026** | Build toolchain + Driver Station | [wpilib.org](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) |
| **FRC Driver Station** | Enable/disable robot | Comes with WPILib (Windows only) |
| **FRC Game Tools** | roboRIO imaging, DS | [NI FRC Game Tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html) |
| **PhotonVision Client** | Camera configuration UI | Access via browser at `http://photonvision.local:5800` |
| **Shuffleboard or SmartDashboard** | Live telemetry | Comes with WPILib |
| **AdvantageScope** | Log replay & field visualization | [github.com/Mechanical-Advantage/AdvantageScope](https://github.com/Mechanical-Advantage/AdvantageScope) |
| **JDK 17** | Build the code | Comes with WPILib |

### On the Robot

| Component | Details |
|-----------|---------|
| **roboRIO 2** | Imaged with 2026 firmware |
| **REV Power Distribution Hub** | CAN ID 20 |
| **NavX-MXP** | Plugged into MXP SPI port |
| **4x Swerve Modules** | REV SPARK MAX NEOs (CAN IDs: 1-8) |
| **4x PhotonVision Cameras** | USB or Ethernet to coprocessor(s) |
| **PhotonVision Coprocessor(s)** | Raspberry Pi / Orange Pi with PhotonVision installed |
| **Radio** | Programmed for team 2534 |

### Printed Materials

- Several **2026 FRC AprilTags** (36h11 family, printed at correct size - 6.5" for 2026)
- A **tape measure** and **angle finder/protractor** for measuring camera positions
- **Masking tape** to mark positions on the floor

---

## Network & Hardware Setup

### Robot Network

When connected to the robot's radio, the network follows the FRC convention:

| Device | Hostname / IP |
|--------|--------------|
| roboRIO | `roborio-2534-frc.local` or `10.25.34.2` |
| Driver Station laptop | `10.25.34.5` (or DHCP) |
| PhotonVision coprocessor(s) | `10.25.34.11`, `.12`, `.13`, `.14` (static recommended) |

### Connecting Your Laptop

1. Connect to the robot's radio WiFi or use a direct Ethernet cable to the radio
2. Verify connectivity: `ping roborio-2534-frc.local`
3. If using mDNS fails, use the IP directly: `ping 10.25.34.2`

### CAN Bus Wiring Reference

The deployed code expects these CAN IDs. Verify before deploying:

```
Swerve Drivetrain (SPARK MAX / NEO):
  Front Left:   Drive=3, Steer=4
  Front Right:  Drive=6, Steer=5
  Rear Left:    Drive=2, Steer=1
  Rear Right:   Drive=7, Steer=8

Turn Encoders (CTRE Mag Encoder, PWM on DIO):
  DIO 0: Rear Left
  DIO 1: Front Left
  DIO 2: Front Right
  DIO 3: Rear Right

Other:
  PDH: CAN 20
  Feeder Motor: CAN 13
  Intake/Launcher Motor: CAN 14
```

> **TEST BOT WARNING:** If your test bot has different CAN IDs than above, you will need to update `Constants.java` before deploying. See [Code Changes Checklist](#code-changes-checklist).

---

## Building & Deploying

### Step 1: Build Locally First

From the project root (`2026_Official/`):

```bash
# Windows
.\gradlew.bat build

# macOS/Linux
./gradlew build
```

This compiles the code, runs tests, and checks formatting. Fix any errors before deploying.

### Step 2: Deploy to the roboRIO

Make sure your laptop is on the robot's network, then:

```bash
# Windows
.\gradlew.bat deploy

# macOS/Linux
./gradlew deploy
```

**What happens:**
1. Code compiles into a fat JAR
2. Static files from `src/main/deploy/` are copied to `/home/lvuser/deploy/` on the roboRIO
3. The JAR is uploaded to the roboRIO
4. Robot code restarts automatically

### Step 3: Verify Deployment

1. Open **FRC Driver Station** on your laptop
2. The **Communications** light should go green (connected to roboRIO)
3. The **Robot Code** light should go green (code is running)
4. The robot should be in **Disabled** mode

If the Robot Code light stays red:
- Check Driver Station console (bottom pane) for Java exceptions
- SSH into the roboRIO and check logs: `ssh admin@10.25.34.2` then `cat /home/lvuser/FRC_UserProgram.log`

---

## First Boot Checklist

With the robot on blocks (wheels off the ground) and code deployed:

### 1. Driver Station Verification

- [ ] Communications light is green
- [ ] Robot Code light is green
- [ ] No errors in the DS console

### 2. Open Shuffleboard / SmartDashboard

Connect to NetworkTables at `roborio-2534-frc.local` or `10.25.34.2`.

- [ ] `Telemetry/Level` shows `LAB`
- [ ] `Telemetry/Initialized` shows `true`
- [ ] `Code Version` appears

### 3. Gamepad Setup (Driver Station)

Plug in controllers and assign:

```
USB 0: Driver Controller (swerve drive)
USB 1: Manipulator Controller (fuel subsystem)
USB 2: Debug Controller (reserved)
```

### 4. Basic Drive Test (on blocks)

1. Enable **TeleOp**
2. Push driver controller left stick forward - wheels should spin forward
3. Push right stick - robot should attempt to rotate
4. Press **B** on driver controller to reset the gyro
5. Press **right stick button** to toggle wheel lock (X-pattern)

### 5. Swerve Module Alignment Check

If wheels point the wrong direction at startup:
- The turn encoder offsets need recalibration for the test bot
- See [Code Changes Checklist](#code-changes-checklist) for how to measure new offsets

### 6. Vision System Status

Before cameras are set up, you should see:
- `Vision/Status` = `"No Cameras Connected"`
- `Vision/FrontRightCamera/Connected` = `false`
- `Vision/FrontLeftCamera/Connected` = `false`
- `Vision/RightSideCamera/Connected` = `false`
- `Vision/LeftSideCamera/Connected` = `false`

This is expected. Continue to the next section to set up the cameras.

---

## PhotonVision Camera Setup

### Physical Mounting

The code expects **4 cameras** in a quad configuration providing near-360-degree coverage. These are the default positions - you will measure and update the real values:

| Camera | Default Position | Default Angle | Coverage |
|--------|-----------------|---------------|----------|
| **Front-Right** | 30cm fwd, 25cm right, 22.9cm up | 15 deg down, 30 deg right | Forward-right sector |
| **Front-Left** | 30cm fwd, 25cm left, 22.9cm up | 15 deg down, 30 deg left | Forward-left sector |
| **Right-Side** | 30cm fwd, 25cm right, 22.9cm up | 15 deg down, 120 deg right | Right-rear sector |
| **Left-Side** | 30cm fwd, 25cm left, 22.9cm up | 15 deg down, 120 deg left | Left-rear sector |

The front-right and right-side cameras are co-located (same mount point), angled apart to cover the right hemisphere. Same for the left pair.

> **For initial testing**, even **one camera** is enough. You can start with just the front-right camera and add the others later.

### Coprocessor Setup

Each camera connects to a coprocessor running PhotonVision. For each coprocessor:

1. **Flash PhotonVision** onto the coprocessor if not already done
   - Download from [photonvision.org](https://photonvision.org)
   - Follow the official flashing guide for your hardware (Raspberry Pi, Orange Pi, etc.)

2. **Connect the camera** via USB to the coprocessor

3. **Connect the coprocessor** to the robot network (Ethernet to the radio/switch)

4. **Set a static IP** (recommended):
   - Access PhotonVision UI at `http://photonvision.local:5800`
   - Go to **Settings** > **Networking**
   - Set a static IP in the `10.25.34.x` range:
     - Front-Right / Right-Side coprocessor: `10.25.34.11`
     - Front-Left / Left-Side coprocessor: `10.25.34.12`
     - (If using a 3rd/4th coprocessor: `10.25.34.13`, `10.25.34.14`)
   - Set the **NetworkTables server** to `10.25.34.2` (roboRIO IP)

### PhotonVision Pipeline Configuration

For each camera in the PhotonVision UI:

1. **Name the camera** (Settings > Camera tab) to match the code:
   - `photonvision-front-right`
   - `photonvision-front-left`
   - `photonvision-right-side`
   - `photonvision-left-side`

   **CRITICAL:** These names must match **exactly** (case-sensitive). If they don't match, the robot code won't find the camera in NetworkTables.

2. **Create an AprilTag Pipeline:**
   - Click **+ New Pipeline**
   - Pipeline type: **AprilTag**
   - Tag family: **36h11**

3. **Enable multi-target mode:**
   - In the pipeline settings, enable **Multi-Target** (sometimes called 3D or SolvePNP)
   - This allows the coprocessor to compute pose from multiple tags simultaneously

4. **Tune exposure and brightness:**
   - Adjust until AprilTags are reliably detected
   - Lower exposure = sharper tags but darker image
   - Higher exposure = brighter but more motion blur
   - Aim for consistent detection at 1-4 meter range

5. **Camera calibration (intrinsics):**
   - Go to **Cameras** > **Camera Calibration**
   - Use a checkerboard pattern (print one from the PhotonVision docs)
   - Take 12-15 images from different angles
   - Run calibration - this computes lens distortion correction
   - **This is essential** for accurate pose estimation

### Verify Camera Connection from Robot Code

After setting up at least one camera:

1. Deploy robot code (if not already): `.\gradlew.bat deploy`
2. Open Shuffleboard
3. Check:
   - `Vision/FrontRightCamera/Connected` should be `true`
   - `Vision/Status` should change from "No Cameras Connected" to something else

If a camera shows `false`:
- Verify the camera name matches exactly in PhotonVision UI
- Check that the coprocessor can reach the roboRIO (ping test)
- Restart PhotonVision service on the coprocessor
- Check the DS console for NetworkTables connection errors

---

## Camera Calibration Workflow

This is the primary goal of this deployment: physically position cameras and measure their transforms so the code can accurately estimate the robot's position on the field.

### What You Need

- Tape measure (metric, in meters/centimeters)
- Angle finder or digital inclinometer (for pitch angle)
- Protractor or angle measurement tool (for yaw angle)
- Notepad to record measurements
- Several printed AprilTags placed at known positions

### Step 1: Mount Cameras and Measure Transforms

For **each camera**, measure these values from the **robot center** (center of rotation, at floor level):

1. **X (forward/backward):** Distance forward from robot center in meters
   - Positive = forward of center
   - Negative = behind center

2. **Y (left/right):** Distance left/right from robot center in meters
   - Positive = left of center
   - Negative = right of center

3. **Z (height):** Distance above the floor in meters
   - Always positive

4. **Pitch (tilt):** Camera tilt angle in degrees
   - 0 = looking straight ahead
   - Negative = tilted down (most cameras should be tilted 10-20 deg down)

5. **Yaw (rotation):** Camera horizontal angle in degrees
   - 0 = pointing straight forward
   - Positive = angled left
   - Negative = angled right
   - 180 = pointing straight backward

Record your measurements:

```
Front-Right Camera:
  X = ______ m    Y = ______ m    Z = ______ m
  Pitch = ______ deg    Yaw = ______ deg

Front-Left Camera:
  X = ______ m    Y = ______ m    Z = ______ m
  Pitch = ______ deg    Yaw = ______ deg

Right-Side Camera:
  X = ______ m    Y = ______ m    Z = ______ m
  Pitch = ______ deg    Yaw = ______ deg

Left-Side Camera:
  X = ______ m    Y = ______ m    Z = ______ m
  Pitch = ______ deg    Yaw = ______ deg
```

> **Note:** If the front-right and right-side cameras share a mount point (same physical location, different aim direction), their X/Y/Z values will be identical - only their yaw differs. Same for the left pair.

### Step 2: Place AprilTags at Known Positions

For calibration validation, set up a mini test field:

1. Pick a clear area of floor (at least 4m x 4m)
2. Mark an **origin point** with tape
3. Place 2-3 printed AprilTags at **measured distances** from the origin
4. Use tag IDs that exist in the 2026 field layout (e.g., tags 1-28)
5. Mount tags vertically (facing the robot) at roughly 1.1m height (hub tag height)
6. Record exact positions of each tag

### Step 3: Test Detection at Various Distances

With the robot enabled in TeleOp and cameras connected:

1. Place robot at a known distance from a tag (start at 1 meter)
2. Check Shuffleboard:
   - `Vision/{Camera}/TargetCount` > 0
   - `Vision/{Camera}/DetectedTags` shows the correct tag ID
   - `Vision/{Camera}/BestTargetYaw` changes as you move the robot laterally
3. Move to 2m, 3m, 4m and note when detection becomes unreliable
4. Record the **maximum reliable detection distance** for each camera

### Step 4: Validate Pose Estimation

The vision system already feeds pose estimates into the drivetrain's SwerveDrivePoseEstimator. To validate:

1. Place the robot at a known position relative to visible AprilTags
2. Open Shuffleboard and watch:
   - `Vision/{Camera}/EstimateStatus` should show "Accepted"
   - `Vision/{Camera}/EstimateX` and `EstimateY` should roughly match the known position
3. If estimates show "Rejected":
   - Single tags beyond 4m are rejected (distance filter)
   - High ambiguity tags are rejected (> 0.2 threshold)
   - This is working as intended
4. Drive the robot slowly and confirm the pose estimate tracks smoothly
5. Compare `CurrentPoseEstimator` (vision-fused) vs `CurrentPose` (odometry-only) in Shuffleboard

### Step 5: Iterate on Camera Positions

Based on testing:
- Adjust camera tilt (pitch) if tags aren't detected at desired ranges
- Adjust camera yaw if the field of view doesn't cover the right area
- Ensure no part of the robot frame blocks the camera view
- After each physical adjustment, **re-measure and update the transforms**

---

## Updating Camera Transforms in Code

Once you have final measurements, update `VisionSubsystemContext.java`:

### File: `src/main/java/frc/robot/subsystems/vision/VisionSubsystemContext.java`

The default transforms are at lines 61-93. Update them with your measured values:

```java
// Example: Front-Right camera measured at
// 28cm forward, 22cm right, 24cm up, tilted 12deg down, angled 25deg right
@Builder.Default
private final Transform3d frontRightCameraToRobot = new Transform3d(
        new Translation3d(0.28, -0.22, 0.24),
        new Rotation3d(0, Math.toRadians(-12), Math.toRadians(-25)));

// Example: Front-Left camera measured at
// 28cm forward, 22cm left, 24cm up, tilted 12deg down, angled 25deg left
@Builder.Default
private final Transform3d frontLeftCameraToRobot = new Transform3d(
        new Translation3d(0.28, 0.22, 0.24),
        new Rotation3d(0, Math.toRadians(-12), Math.toRadians(25)));

// Example: Right-Side camera co-located with front-right,
// same mount point but angled 115deg right
@Builder.Default
private final Transform3d rightSideCameraToRobot = new Transform3d(
        new Translation3d(0.28, -0.22, 0.24),
        new Rotation3d(0, Math.toRadians(-12), Math.toRadians(-115)));

// Example: Left-Side camera co-located with front-left,
// same mount point but angled 115deg left
@Builder.Default
private final Transform3d leftSideCameraToRobot = new Transform3d(
        new Translation3d(0.28, 0.22, 0.24),
        new Rotation3d(0, Math.toRadians(-12), Math.toRadians(115)));
```

After updating, redeploy: `.\gradlew.bat deploy`

---

## Vision Tuning Parameter Reference

`VisionSubsystemContext.java` contains many configurable values that control how vision data is processed, trusted, and fused into the robot's pose estimate. This section enumerates every tunable parameter, explains how they relate to each other, and provides concrete adjustment strategies.

### How the Parameters Flow Together

The vision pipeline has three stages, each controlled by a group of parameters:

```
Stage 1: DETECTION                Stage 2: REJECTION              Stage 3: TRUST WEIGHTING
(PhotonVision coprocessor)        (shouldRejectEstimate)          (calculateVisionStdDevs)

Camera HW props                   maxPoseEstimationDistance        singleTagStdDevFactor
  cameraResolutionWidth/Height      (4.0m)                        multiTagStdDevFactor
  cameraFovDegrees                poseAmbiguityThreshold          distanceScalingFactor
  cameraFps                         (0.2)                              |
  cameraAvgLatencyMs                                                   v
  cameraCalibError                       |                     xyStdDev = baseFactor
       |                                v                        * (1 + avgDist * scaling)
       v                          Accept or reject                     |
  Raw tag detections               the estimate                       v
       |                                |                     Passed to Drivetrain's
       v                                v                     SwerveDrivePoseEstimator
  PhotonPoseEstimator       If accepted, calculate               along with:
  (MULTI_TAG_PNP)           trust (std devs)                 stateStdDevs (odometry trust)
                                                             from DrivetrainContext
```

The key insight: **rejection parameters** decide *if* a measurement is used at all, while **trust parameters** decide *how much* a measurement is allowed to correct the odometry. Both must be tuned together.

### Parameter Groups

---

### Group 1: Camera Physical Properties (Simulation Only)

These values configure the simulated cameras. They do **not** affect real robot behavior, but should match your actual hardware for realistic simulation.

| Parameter | Default | Unit | Location (line) |
|-----------|---------|------|-----------------|
| `cameraResolutionWidth` | `960` | pixels | L112-113 |
| `cameraResolutionHeight` | `720` | pixels | L118-119 |
| `cameraFovDegrees` | `90.0` | degrees | L124-125 |
| `cameraFps` | `30` | frames/sec | L142-143 |
| `cameraAvgLatencyMs` | `50.0` | ms | L148-149 |
| `cameraLatencyStddevMs` | `15.0` | ms | L154-155 |
| `cameraCalibError` | `0.35` | pixels | L130-131 |
| `cameraCalibErrorStddev` | `0.10` | pixels | L136-137 |

**Relationships:**
- `cameraResolutionWidth/Height` and `cameraFovDegrees` together define the simulated camera's pixel-to-angle mapping. Higher resolution = more precise tag detection in sim.
- `cameraFps` controls how often the sim generates new detections. Lower FPS = more latency in sim pose updates.
- `cameraAvgLatencyMs` and `cameraLatencyStddevMs` simulate real-world processing delay. The pose estimator uses timestamps to compensate, but high latency still degrades accuracy.
- `cameraCalibError` and `cameraCalibErrorStddev` inject noise into simulated detections. Higher values make sim more realistic but noisier.

**Adjustment strategy:** Match these to your actual camera specs. Check PhotonVision UI > Camera tab for resolution and FPS. Measure real latency by comparing PhotonVision timestamps to roboRIO timestamps. For calibration error, use the reprojection error reported by PhotonVision's calibration tool.

---

### Group 2: Camera Transform Parameters (Physical Measurement)

These define where each camera is mounted on the robot. They are the most critical parameters for accurate pose estimation.

| Parameter | Default Value | Location (line) |
|-----------|--------------|-----------------|
| `frontRightCameraToRobot` | `Translation3d(0.30, -0.25, 0.2286)` + `Rotation3d(0, -15deg, -30deg)` | L61-63 |
| `frontLeftCameraToRobot` | `Translation3d(0.30, 0.25, 0.2286)` + `Rotation3d(0, -15deg, +30deg)` | L71-73 |
| `rightSideCameraToRobot` | `Translation3d(0.30, -0.25, 0.2286)` + `Rotation3d(0, -15deg, -120deg)` | L81-83 |
| `leftSideCameraToRobot` | `Translation3d(0.30, 0.25, 0.2286)` + `Rotation3d(0, -15deg, +120deg)` | L91-93 |

Each transform has 6 components:

| Component | Description | Sign Convention | Typical Range |
|-----------|-------------|-----------------|---------------|
| **X** (Translation) | Forward/backward from robot center | + forward, - backward | -0.40 to +0.40 m |
| **Y** (Translation) | Left/right from robot center | + left, - right | -0.30 to +0.30 m |
| **Z** (Translation) | Height above floor | always positive | 0.15 to 0.50 m |
| **Roll** (Rotation) | Tilt around forward axis | typically 0 | 0 rad |
| **Pitch** (Rotation) | Tilt up/down | - tilted down | -0.35 to 0 rad (-20 to 0 deg) |
| **Yaw** (Rotation) | Horizontal aim direction | + left, - right | -2.1 to +2.1 rad |

**Relationships:**
- The Translation (X, Y, Z) and Rotation (roll, pitch, yaw) are independent of each other but both feed into `PhotonPoseEstimator`. An error in either will produce a systematic offset in the pose estimate.
- The **yaw** determines which direction the camera faces and therefore which AprilTags it can see. The four cameras are arranged to provide near-360-degree coverage:
  - Front-Right (-30 deg) + Right-Side (-120 deg) cover the right hemisphere
  - Front-Left (+30 deg) + Left-Side (+120 deg) cover the left hemisphere
- **Z height** affects the geometry of the PnP solve. An incorrect Z causes distance-dependent errors (estimates worsen as distance increases).
- **Pitch** affects the vertical angle to tags, which matters most at close range.

**Adjustment strategy:**

1. **Measure physically first.** Use a tape measure for X/Y/Z (to the camera lens center) and an inclinometer for pitch. Yaw can be measured from the robot's forward axis with a protractor.

2. **Validate with the "known position" test.** Place the robot at a precisely known location relative to visible AprilTags. Compare the reported `Vision/{Camera}/EstimateX` and `EstimateY` to the known values.

3. **Fix one camera at a time.** Disconnect the other three (or cover them) so you can isolate errors per camera.

4. **Common error signatures:**
   - Pose estimate has a **constant offset** in X or Y → Translation X or Y is wrong by that amount
   - Pose estimate **rotates around the camera** when robot turns → Yaw is wrong
   - Pose error **grows with distance** to the tag → Z height or pitch is wrong
   - Pose error **grows when looking left/right** → Yaw offset is wrong

---

### Group 3: Rejection Gate Parameters

These determine whether a vision estimate is used at all. Estimates that fail these checks are discarded entirely.

| Parameter | Default | Unit | Location (line) |
|-----------|---------|------|-----------------|
| `poseAmbiguityThreshold` | `0.2` | ratio (0-1) | L162-163 |
| `maxPoseEstimationDistance` | `4.0` | meters | L168-169 |

**How they work in code** (`shouldRejectEstimate`, VisionSubsystem.java):

```
For each target used in the estimate:
  1. If target distance > maxPoseEstimationDistance → REJECT entire estimate
  2. If only 1 tag AND ambiguity > poseAmbiguityThreshold → REJECT entire estimate
  Otherwise → ACCEPT (proceed to trust weighting)
```

**Relationships:**
- `poseAmbiguityThreshold` only applies to **single-tag** estimates. Multi-tag (2+) estimates bypass the ambiguity check because the multi-tag PnP solve is inherently less ambiguous.
- `maxPoseEstimationDistance` applies to **every tag** in the estimate. If any single tag is beyond this distance, the entire estimate is rejected, even in multi-tag mode.
- These two parameters form the "first line of defense" against bad data. They should be **strict enough** to reject garbage but **loose enough** to not throw away useful data.

**Adjustment strategies:**

**`poseAmbiguityThreshold` (default: 0.2)**

| Scenario | Adjustment | New Value |
|----------|-----------|-----------|
| Many single-tag estimates rejected (watch `EstimateStatus`) | Loosen | 0.3 - 0.4 |
| Pose jumps from bad single-tag estimates | Tighten | 0.1 - 0.15 |
| Cameras are well-calibrated (low reprojection error) | Loosen slightly | 0.25 |
| Quick testing, accept more data | Loosen | 0.5 |

*How to measure: Monitor `Vision/{Camera}/EstimateStatus` in Shuffleboard. If you see mostly "Rejected" while tags are clearly visible, this threshold is too tight.*

**`maxPoseEstimationDistance` (default: 4.0m)**

| Scenario | Adjustment | New Value |
|----------|-----------|-----------|
| Testing in a small room (< 4m to walls) | No change needed | 4.0 |
| Need pose data from across the field | Increase | 5.0 - 6.0 |
| Distant estimates are inaccurate | Decrease | 3.0 |
| High-resolution cameras (better at distance) | Increase | 5.0 |

*How to measure: Watch `Vision/AvgDistance` while driving at various ranges. Note where `EstimateStatus` flips between "Accepted" and "Rejected".*

---

### Group 4: Trust Weighting Parameters (Standard Deviations)

These control how much the pose estimator trusts vision measurements relative to wheel odometry. They do **not** accept/reject data - they control the Kalman filter's blending ratio.

| Parameter | Default | Unit | Location (line) |
|-----------|---------|------|-----------------|
| `singleTagStdDevFactor` | `4.0` | meters (base) | L174-175 |
| `multiTagStdDevFactor` | `0.5` | meters (base) | L180-181 |
| `distanceScalingFactor` | `0.1` | per-meter scale | L186-187 |

**The formula** (from `calculateVisionStdDevs`):

```
baseFactor = (tagCount >= 2) ? multiTagStdDevFactor : singleTagStdDevFactor

xyStdDev = baseFactor * (1.0 + avgDistance * distanceScalingFactor)

thetaStdDev = 9999999  (vision heading is never trusted)
```

**Example calculations at various distances:**

| Tags | Distance | baseFactor | distanceScaling | Final xyStdDev |
|------|----------|-----------|----------------|----------------|
| 1 tag | 1.0 m | 4.0 | 1 + 1.0*0.1 = 1.1 | **4.40** |
| 1 tag | 2.0 m | 4.0 | 1 + 2.0*0.1 = 1.2 | **4.80** |
| 1 tag | 3.0 m | 4.0 | 1 + 3.0*0.1 = 1.3 | **5.20** |
| 2+ tags | 1.0 m | 0.5 | 1 + 1.0*0.1 = 1.1 | **0.55** |
| 2+ tags | 2.0 m | 0.5 | 1 + 2.0*0.1 = 1.2 | **0.60** |
| 2+ tags | 3.0 m | 0.5 | 1 + 3.0*0.1 = 1.3 | **0.65** |

**Relationship to DrivetrainContext odometry trust:**

The `SwerveDrivePoseEstimator` blends odometry and vision using their respective standard deviations. The drivetrain's odometry trust is set in `DrivetrainContext.java`:

```
stateStdDevs = (0.05, 0.05, 5 deg)   ← odometry trust (lower = more trusted)
```

The ratio between vision stdDevs and odometry stdDevs determines how aggressively vision corrects the pose:
- **Vision xyStdDev (0.55) vs Odometry stdDev (0.05):** Odometry is trusted ~11x more → vision applies gentle corrections
- **Vision xyStdDev (4.40) vs Odometry stdDev (0.05):** Odometry is trusted ~88x more → single-tag barely moves the estimate

**Adjustment strategies:**

**`singleTagStdDevFactor` (default: 4.0)**

| Scenario | Adjustment | New Value | Effect |
|----------|-----------|-----------|--------|
| Single-tag estimates cause pose jitter | Increase (less trust) | 6.0 - 8.0 | Smooths but slower correction |
| Single-tag estimates are accurate but ignored | Decrease (more trust) | 2.0 - 3.0 | Faster correction but noisier |
| Camera intrinsics well-calibrated | Decrease moderately | 2.5 - 3.0 | Trust the better calibration |
| Only single tags available (sparse field) | Decrease carefully | 2.0 | Need the data, accept some noise |

**`multiTagStdDevFactor` (default: 0.5)**

| Scenario | Adjustment | New Value | Effect |
|----------|-----------|-----------|--------|
| Multi-tag estimates cause small jumps | Increase slightly | 0.8 - 1.0 | Smoother but less responsive |
| Multi-tag estimates are rock solid | Decrease | 0.2 - 0.3 | Near-instant correction |
| Odometry drifts significantly over time | Decrease | 0.2 - 0.3 | Vision dominates more |
| Multi-tag available but unreliable | Increase | 1.5 - 2.0 | Reduce vision authority |

**`distanceScalingFactor` (default: 0.1)**

This parameter controls how fast trust degrades with distance. At 0.1, each additional meter adds 10% to the stdDev.

| Scenario | Adjustment | New Value | Effect |
|----------|-----------|-----------|--------|
| Far detections (3-4m) are as good as close ones | Decrease | 0.03 - 0.05 | Flatter trust curve |
| Far detections are notably worse | Increase | 0.2 - 0.3 | Sharp drop-off with distance |
| High-res cameras (less distance sensitivity) | Decrease | 0.05 | Trust far measurements more |
| Low-res cameras (bad at distance) | Increase | 0.3 | Quickly distrust far tags |

**Hardcoded value - `thetaStdDev = 9999999`:**

This is hardcoded in `VisionSubsystem.java` (not in Context). It means vision **never** corrects the robot's heading - only X/Y position. This is intentional because:
- The NavX gyro is much more reliable for heading than vision
- Single-tag yaw estimates are very noisy
- Changing this requires modifying `VisionSubsystem.calculateVisionStdDevs()` directly

---

### Group 5: Drivetrain Pose Estimator Baseline (in DrivetrainContext.java)

These are not in `VisionSubsystemContext` but directly interact with the vision trust parameters.

| Parameter | Default | Unit | File:Line |
|-----------|---------|------|-----------|
| `stateStdDevs` | `(0.05, 0.05, 5 deg)` | meters, meters, radians | `DrivetrainContext.java:85` |
| `visionMeasurementStdDevs` | `(0.5, 0.5, 30 deg)` | meters, meters, radians | `DrivetrainContext.java:88` |

**Important:** `visionMeasurementStdDevs` in `DrivetrainContext` is the **default** trust for vision, but the `VisionSubsystem` overrides this per-measurement by passing calculated stdDevs to `addVisionMeasurement()`. So `visionMeasurementStdDevs` is only used if vision were to call the two-argument version of `addVisionMeasurement()` (which it currently does not).

**`stateStdDevs` matters for tuning:**

This is the odometry baseline trust. The ratio `visionStdDev / stateStdDev` determines the blending:
- If you lower `stateStdDevs` (trust odometry more), vision has less influence
- If you raise `stateStdDevs` (trust odometry less), vision has more influence

| Scenario | Adjustment | New stateStdDevs |
|----------|-----------|-------------------|
| Swerve odometry is very accurate (fresh wheels, good encoders) | Keep or lower | `(0.03, 0.03, 3 deg)` |
| Swerve odometry drifts fast (worn wheels, carpet slip) | Raise | `(0.10, 0.10, 8 deg)` |
| Want vision to dominate the estimate | Raise significantly | `(0.20, 0.20, 10 deg)` |
| Want odometry to dominate (vision is unreliable) | Lower | `(0.02, 0.02, 2 deg)` |

---

### Group 6: FOV Visualization (Simulation/Debug Only)

These affect only the visual representation of camera cones, not detection behavior.

| Parameter | Default | Unit | Location (line) |
|-----------|---------|------|-----------------|
| `fovVisualizationRayLength` | `2.0` | meters | L197-198 |
| `enableFovVisualization` | `true` | boolean | L203-204 |

No tuning needed for these - they are purely cosmetic for AdvantageScope/Mechanism2d overlays.

---

### Recommended Tuning Order

When calibrating vision for the first time, tune parameters in this order:

1. **Camera transforms** (Group 2) - Get these right first. Everything else is pointless if the cameras aren't where the code thinks they are.

2. **Rejection gates** (Group 3) - Start loose (`poseAmbiguityThreshold = 0.4`, `maxPoseEstimationDistance = 5.0`) so you can see data flowing. Tighten later.

3. **Trust weighting** (Group 4) - Start with defaults. If vision makes the pose jump, increase `singleTagStdDevFactor`. If vision doesn't correct drift fast enough, decrease `multiTagStdDevFactor`.

4. **Odometry baseline** (Group 5) - Only touch if the blending ratio feels wrong after adjusting Group 4.

5. **Sim properties** (Group 1) - Last priority. Only matters if sim accuracy is needed for testing.

### Telemetry Keys for Tuning

Monitor these values in Shuffleboard while adjusting parameters:

| Key | What It Tells You | Relates To |
|-----|-------------------|------------|
| `Vision/{Camera}/EstimateStatus` | "Accepted" vs "Rejected" | Group 3 (rejection gates) |
| `Vision/StdDev/XY` | Current trust level (lower = more trusted) | Group 4 (trust weighting) |
| `Vision/TagCount` | Single-tag (1) vs multi-tag (2+) | Groups 3 & 4 (switches behavior) |
| `Vision/AvgDistance` | How far away detected tags are | Groups 3 & 4 (distance effects) |
| `Vision/{Camera}/EstimateX/Y` | Raw vision pose output | Group 2 (transform accuracy) |
| `CurrentPoseEstimator` | Final blended pose | All groups combined |
| `Drivetrain/Pose` | Odometry-only pose (no vision) | Group 5 baseline |

---

## Validating Vision Pose Estimation

### Using AdvantageScope

AdvantageScope gives you the best visualization of whether your camera transforms are correct.

1. **Plug a USB stick** (FAT32 formatted) into the roboRIO USB port
2. Run the robot for a few minutes, driving near AprilTags
3. Retrieve the USB stick - logs are in `FRC_LOGS/` folder
4. Open the `.wpilog` file in AdvantageScope

In AdvantageScope:
- Add `Drivetrain/Pose` to the **Field 2D** view (odometry-only pose)
- Add `CurrentPoseEstimator` (vision-fused pose)
- If the vision-fused pose jumps wildly, the camera transforms may be wrong
- If the vision-fused pose is smooth and corrects drift, the calibration is good

### Using Shuffleboard Live

Key values to monitor during a calibration run:

| NetworkTables Key | What to Look For |
|-------------------|------------------|
| `Vision/Status` | "Tracking (FR+FL+RS+LS)" when all cameras see tags |
| `Vision/TotalTagsDetected` | Number of tags currently visible |
| `Vision/FrontRightCamera/EstimateStatus` | "Accepted" means pose was used |
| `Vision/StdDev/XY` | Lower = more trusted. Multi-tag should be ~0.5-1.0 |
| `Vision/TagCount` | 2+ tags = multi-tag mode (more accurate) |
| `Vision/AvgDistance` | Distance to detected tags in meters |
| `CurrentPoseEstimator` | Robot pose with vision corrections applied |

### Signs of Good Calibration

- Vision-fused pose (`CurrentPoseEstimator`) is stable and doesn't jump
- Pose corrections are small and smooth when tags become visible
- Multi-tag estimates (2+ tags) produce especially stable poses
- Robot pose on the AdvantageScope field matches physical position

### Signs of Bad Calibration

- Pose jumps wildly when vision estimates are accepted
- Robot appears to be in the wrong location on the field visualization
- `EstimateStatus` frequently shows "Rejected"
- Large discrepancy between odometry-only and vision-fused poses

---

## Monitoring & Telemetry

### Telemetry Level

The deployed code defaults to `LAB` level, which captures detailed data useful for testing. This is configured in `src/main/deploy/telemetry.properties`:

```properties
telemetry.level=LAB
```

You can change the level live via Shuffleboard by editing `Telemetry/Level`.

### Key Telemetry to Watch

#### Drivetrain Health
- `Drivetrain/Pose` - Odometry-only robot position
- `CurrentPoseEstimator` - Vision-fused position
- `Drivetrain/Heading` - Current gyro heading

#### Vision Health
- `Vision/Status` - Quick overview of camera status
- `Vision/{Camera}/Connected` - Per-camera connection status
- `Vision/{Camera}/TargetCount` - How many tags each camera sees
- `Vision/{Camera}/DetectedTags` - Which tag IDs are visible

#### Turret Tracker (for hub targeting)
- `TurretTracker/AngleDeg` - Computed aim angle
- `TurretTracker/DistanceM` - Distance to target hub
- `TurretTracker/Mode` - SHOOTING or PASSING mode

### Log Collection

For post-session analysis:

1. **USB stick** (recommended): Insert FAT32 USB into roboRIO before testing
   - Logs auto-save to `FRC_LOGS/` on the stick
   - File format: `FRC_YYYYMMDD_HHMMSS.wpilog`
2. **Internal storage** (fallback): Logs go to `/home/lvuser/logs/`
   - SSH in to retrieve: `scp admin@10.25.34.2:/home/lvuser/logs/*.wpilog .`

Open logs in **AdvantageScope** for full replay with field visualization.

---

## Troubleshooting

### Robot Code Won't Start

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Robot Code light stays red | Java exception on startup | Check DS console for stack trace |
| CAN errors in DS console | Wrong CAN IDs for test bot | Update `Constants.java` Port class |
| "HAL: Resource already allocated" | DIO channel conflict | Check encoder DIO assignments |

### Cameras Not Detected

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `Connected = false` for all cameras | Coprocessor not on network | Check Ethernet, ping coprocessor IP |
| `Connected = false` for one camera | Camera name mismatch | Check PhotonVision UI > camera name matches exactly |
| Camera connected but no targets | Pipeline not active | Check PhotonVision UI > pipeline is running (green) |
| Intermittent detection | Poor lighting or focus | Adjust exposure in PhotonVision UI |

### Swerve Drive Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Wheels point wrong direction | Turn encoder offsets wrong for test bot | Re-measure offsets (see code changes) |
| Robot drives sideways | Module assignment mismatch | Verify CAN IDs match physical positions |
| Robot spins in circles | Gyro not calibrated | Wait 10 sec after boot, press B to reset |
| Very slow or no movement | Right trigger not pressed | Right trigger = gas pedal |

### Vision Pose Estimation Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Pose jumps wildly | Camera transform is wrong | Re-measure physical camera positions |
| All estimates rejected | Tags too far or too ambiguous | Move closer, add more tags |
| Estimates only from one camera | Other cameras misconfigured | Check each camera individually |

---

## Code Changes Checklist

These are changes you **may** need to make before or during the test bot deployment.

### Required If Test Bot Has Different CAN IDs

Update motor CAN IDs in `Constants.java` (`Port` class, lines 107-130):

```java
public static class Port {
    public static final int REAR_LEFT_TURN_CHANNEL = 1;      // Update if different
    public static final int REAR_LEFT_DRIVE_CHANNEL = 2;      // Update if different
    public static final int FRONT_LEFT_DRIVE_CHANNEL = 3;     // Update if different
    // ... etc
}
```

### Required: Measure Turn Encoder Offsets for Test Bot

The current offsets are for the 2025 robot. The test bot will have different values.

**How to measure offsets:**

1. Deploy the code with all offsets set to `0`:
   ```java
   // In Constants.java, temporarily:
   public class RobotVersion2025 extends RobotVersionConstants {
       public static final double flTurnEncoderOffset = 0;
       public static final double frTurnEncoderOffset = 0;
       public static final double rlTurnEncoderOffset = 0;
       public static final double rrTurnEncoderOffset = 0;
   }
   ```
2. Deploy and enable the robot
3. Physically straighten all wheels to point forward (use a straight edge)
4. Read the raw encoder values from Shuffleboard for each module
5. The offset = the raw value when wheels are straight forward
6. Update the constants and redeploy

### Required: Update Camera Transforms After Measurement

As described in [Updating Camera Transforms in Code](#updating-camera-transforms-in-code), update `VisionSubsystemContext.java` with measured camera positions.

### Optional: Starting With Fewer Than 4 Cameras

If you only have 1, 2, or 3 cameras to start with, the code handles this gracefully - unconnected cameras simply show `Connected = false` and produce no data. The pose estimator only uses cameras that provide valid data.

No code changes needed - just physically connect however many cameras you have.

### Optional: Adjusting Vision Tuning Parameters

See the full [Vision Tuning Parameter Reference](#vision-tuning-parameter-reference) section for a detailed guide to every tunable value, how they interact, and specific adjustment strategies.

### Optional: Telemetry Level for Verbose Debugging

If you need maximum diagnostic data during calibration, edit `src/main/deploy/telemetry.properties`:

```properties
telemetry.level=VERBOSE
```

This logs per-tag yaw/pitch/area/skew data for every detected AprilTag. Useful during calibration, but generates large log files.

---

## Quick Reference: Deploy Cycle

```
1. Make code changes
2. Build:     .\gradlew.bat build
3. Deploy:    .\gradlew.bat deploy
4. Open Driver Station
5. Open Shuffleboard (connect to 10.25.34.2)
6. Enable robot (TeleOp for driving, Test for diagnostics)
7. Monitor telemetry
8. Disable robot
9. Retrieve USB logs if needed
10. Repeat
```

## Quick Reference: Camera Names

| Code Name | PhotonVision NetworkTables Name |
|-----------|-------------------------------|
| Front-Right Camera | `photonvision-front-right` |
| Front-Left Camera | `photonvision-front-left` |
| Right-Side Camera | `photonvision-right-side` |
| Left-Side Camera | `photonvision-left-side` |

## Quick Reference: Controller Layout

```
DRIVER (USB 0):
  Left Stick  = Drive (translation)
  Right Stick = Rotate
  Right Trigger = Gas (acceleration)
  Left Trigger  = Half-speed (hold > 50%)
  B Button    = Reset gyro
  R-Stick Click = Wheel lock toggle

MANIPULATOR (USB 1):
  Left Bumper  = Fuel intake (hold)
  Right Bumper = Fuel launch (hold: 1s spinup then launch)
  X Button     = Fuel eject (hold)
```
