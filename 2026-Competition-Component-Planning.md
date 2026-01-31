This document is intended to prepare the programming team to lead an architectural discussion with the build team so that we can:

1. Establish a comprehensive architecture per-subsystem to answer questions like:
    * What motors, sensors, control strategy and automation strategies are required in order to realize our desired discreet subsystem behavior and overall robot behavior.


## Drive Train

### Motors
| Component | Controller | CAN ID | Notes |
|-----------|------------|--------|-------|
| FL Drive | Spark Max (NEO) | 3 | Implemented |
| FL Turn | Spark Max (NEO) | 4 | Implemented |
| FR Drive | Spark Max (NEO) | 6 | Implemented |
| FR Turn | Spark Max (NEO) | 5 | Implemented |
| RL Drive | Spark Max (NEO) | 2 | Implemented |
| RL Turn | Spark Max (NEO) | 1 | Implemented |
| RR Drive | Spark Max (NEO) | 7 | Implemented |
| RR Turn | Spark Max (NEO) | 8 | Implemented |

**Considerations:**
- Current gear ratio: 8.14:1 drive, 12.8:1 turn
- Max speed: 3.81 m/s - is this sufficient for 2026 game?
- Consider current limiting profiles for different game phases (auto vs teleop)

#### Questions

##### Cameras and Localization (Proof of Life)  **CRITICAL**

 - We need to get things on a test bot with the photon cameras and make sure we can get camera feeds, see the tags, get the cam feeds onto a dashboard/localhost etc. over wifi, .
    - When will our cameras arrive?
    - Where will we be mounting them?
    - How many cameras will we have?
    - Cam-to-robot transform for the photon localization - we need the **EXACT** position and orientation in space per-camera. An estimate is OK to get started with...we eventually will on the real bot.
    - **NOTE:** This is ASAP and can be done on the test bot
    - **NOTE:** Consider a Limelight based backup plan

##### Vortex Support Plan
 - We need to understand the impact of using the Vortex motors on the drivetrain.
      - Probably just [research](https://www.revrobotics.com/rev-21-1652/).
      - Motor controllers are different?
           - If they are.. that's a drive train rewrite probably


### Sensors
| Sensor | Type | Port | Purpose |
|--------|------|------|---------|
| NavX AHRS | IMU/Gyro | SPI-MXP | Heading, acceleration |
| Azimuth Encoders | DutyCycleEncoder | DIO 0-3 | Absolute wheel angle |
| Drive Encoders | Built-in NEO | CAN | Wheel velocity/position |

**Potential Additions:**
- Second IMU (Pigeon 2.0) for redundancy/comparison
- Wheel slip detection via encoder-to-gyro comparison

##### Establish our Control Themes
We need to schedule and holistic discussion with build and code leads to establish per-subsystem the sensing and control strategy and components.
 - Limit switches
     - Intake
 - IR Sensors
     - Fuel detection
 - Automation in response to sensor triggers
     - This is really a discussion of robot behavior and one which we can probably as a programming team take stab at first

---

## Shooter/Turret

### Current State
The `FuelSubsystem` has a fixed intake/launcher - no turret. If 2026 requires a turret:

### Motors (Proposed)
| Component | Controller | CAN ID | Notes |
|-----------|------------|--------|-------|
| Turret Azimuth | Spark Max (NEO) | TBD | Position control with Motion Magic? |
| Shooter Flywheel (L) | Spark Max (NEO) | TBD | Velocity control |
| Shooter Flywheel (R) | Spark Max (NEO) | TBD | Differential spin for curve shots |
| Hood/Angle Adjust | Spark Max (NEO) | TBD | Shot trajectory control |



### Sensors
| Sensor | Type | Purpose |
|--------|------|---------|
| Turret Encoder | CANcoder (absolute) | Turret position feedback |
| Flywheel Encoders | Built-in motor | Velocity control loop |
| Hood Encoder | Absolute encoder or potentiometer | Shot angle |
| Beam Break | IR sensor | Game piece detection in chamber |
| Limit Switches | Magnetic/mechanical | Turret soft limits |

**Design Questions:**
1. Does 2026 require variable shot angles or fixed trajectory?
2. Turret range: 180deg, 270deg, or continuous rotation?
3. Shot distance requirements affecting flywheel speed range?

---

## Climb

### Current State
Hardware allocated (CAN 12, DIO 4/7/8) but no subsystem code exists.

### Motors (Proposed)
| Component | Controller | CAN ID | Notes |
|-----------|------------|--------|-------|
| Climb Main | Spark Max/TalonFX | 12 | Already allocated |
| Elevator L | TalonFX | 11 | Already allocated |
| Elevator R | TalonFX | 15 | Already allocated |

### Sensors
| Sensor | Type | Port | Purpose |
|--------|------|------|---------|
| Climb Limit | Magnetic | DIO 4 | Allocated |
| Hanger Left | Magnetic | DIO 7 | Allocated |
| Hanger Right | Magnetic | DIO 8 | Allocated |
| String Potentiometer | Analog | AIO TBD | Arm extension measurement |
| Current Sensing | Motor controller | - | Detect engagement/stall |

**Design Considerations:**
- What climb style for 2026? (Hook, elevator, telescope, winch)
- Need synchronized dual-motor control for elevator?
- Ratchet mechanism for hold without power?

---

## Vision

### Cameras
| Camera | Name | Position | Purpose |
|--------|------|----------|---------|
| Front | `photonvision-front` | Forward-facing | AprilTag localization |
| Rear | `photonvision-rear` | Rear-facing | AprilTag localization |
| Game Piece? | TBD | Intake-facing | Note detection/tracking |

**Current Config:**
- Resolution: 960x720
- Strategy: `MULTI_TAG_PNP_ON_COPROCESSOR`
- Max distance: 4.0m rejection threshold

### Compute
| Platform | Current | Notes |
|----------|---------|-------|
| Orange Pi 5 / Raspberry Pi 5 | PhotonVision | Runs AprilTag detection |
| roboRIO 2.0 | Pose estimation | Fuses vision with odometry |

**Potential Upgrades:**
- Dedicated GPU coprocessor (Jetson Orin Nano) for ML-based game piece detection
- Higher resolution cameras for longer-range tag detection
- Global shutter cameras to reduce motion blur

---

## Intake (And Hopper)

### Current State (`FuelSubsystem`)
| Component | Controller | CAN ID | Control |
|-----------|------------|--------|---------|
| Feeder Roller | Spark Max (Brushed) | 13 | 6V intake, 12V launch |
| Launcher Roller | Spark Max (Brushed) | 14 | 6V intake, 12V launch |

### Sensors (Current + Proposed)
| Sensor | Type | Purpose | Status |
|--------|------|---------|--------|
| Beam Break Entry | IR | Detect piece entering | Add |
| Beam Break Chamber | IR | Detect piece ready to fire | Add |
| Current Sensing | Motor | Detect jams/stalls | Via Spark Max |
| Color Sensor | REV Color Sensor V3 | Game piece identification | If needed |

**Improvements to Consider:**
- State machine for intake states (empty, intaking, holding, launching)
- Anti-jam logic using current sensing
- Indexing system if hopper holds multiple pieces

---

## Telemetry

### Monitoring During Match

**Current Implementation:**
- SmartDashboard/NetworkTables publishing
- Vision telemetry (tag IDs, connection status, pose)
- Drivetrain odometry visualization

**Recommended Additions:**
| Data | Purpose | Tool |
|------|---------|------|
| Motor temperatures | Prevent thermal shutdown | Elastic/Shuffleboard |
| Current draw per motor | Detect issues, optimize | PDH logging |
| Loop timing | Detect code performance issues | Built-in WPILib |
| Match state machine | Debug auto/teleop transitions | Custom NT entries |
| Vision latency | Tune pose estimation trust | Already partially there |

**Driver Station Displays:**
- AdvantageScope real-time (if bandwidth allows)
- Elastic dashboard for critical alerts
- LED feedback for robot state (via `LedStrand`)

### Replay and Simulation

**Current Simulation:**
- `SwerveModuleSim` with DCMotorSim physics
- `VisionSystemSim` for camera simulation
- PathPlanner auto builder integration

**Recommended Logging Stack:**
```
AdvantageKit / URCL (Unified Robot Code Logs)
+-- All motor inputs/outputs
+-- All sensor values
+-- Pose estimation data
+-- Vision measurements
+-- Commands and state machines
```

**Benefits:**
- Replay matches offline in simulation
- Debug issues post-match with full context
- Compare expected vs actual behavior

---

## Autonomous

### How to Validate Vision Pose Estimation in Sim?

**Current Approach:**
The `VisionSubsystem.initializeSimulation()` creates a `VisionSystemSim` that:
1. Updates simulated camera with robot pose from drivetrain
2. Generates synthetic AprilTag detections
3. Feeds back through same pose estimation pipeline

**Validation Strategies:**

1. **Ground Truth Comparison**
   ```java
   // In simulationPeriodic:
   Pose2d simGroundTruth = drivetrain.getSimulatedPose();
   Pose2d estimatedPose = drivetrain.getPoseEstimate();
   double error = simGroundTruth.getTranslation()
       .getDistance(estimatedPose.getTranslation());
   SmartDashboard.putNumber("Vision/PoseErrorMeters", error);
   ```

2. **Inject Known Noise**
   - Add configurable gaussian noise to simulated tag positions
   - Verify pose estimator converges despite noise
   - Test rejection thresholds with outliers

3. **Scenario-Based Testing**
   - Run auto paths in sim, compare final pose to expected
   - Test with single tag, multi-tag, no tags visible
   - Simulate temporary vision dropout

4. **Unit Tests for Vision Math**
   ```java
   @Test
   void testStdDevCalculation() {
       // Test that std devs scale properly with distance
       var stdDev = VisionSubsystem.calculateStdDev(
           numTags: 1, avgDistance: 3.0);
       assertTrue(stdDev.get(0) > baseStdDev);
   }
   ```

5. **Log Replay Validation**
   - Record real match vision data
   - Replay in sim, compare to actual robot motion
   - Identify divergence points

---

## Simulation

### Simulation of Turret and Shooting

**Turret Simulation Model:**
```java
public class TurretSim {
    private final DCMotorSim azimuthSim;
    private double currentAngleRad = 0;

    public TurretSim() {
        azimuthSim = new DCMotorSim(
            DCMotor.getFalcon500(1),
            100.0,  // Turret gear ratio
            0.05    // Moment of inertia kg*m^2
        );
    }

    public void update(double voltage, double dtSeconds) {
        azimuthSim.setInputVoltage(voltage);
        azimuthSim.update(dtSeconds);
        currentAngleRad = azimuthSim.getAngularPositionRad();
    }
}
```

**Shooting Physics Simulation:**
```java
public class ShooterSim {
    private final DCMotorSim leftFlywheel;
    private final DCMotorSim rightFlywheel;

    // Projectile physics
    public Translation2d simulateShot(
            double flywheelRPM,
            double hoodAngleDeg,
            Pose2d robotPose,
            double turretAngleRad) {

        double exitVelocity = rpmToExitVelocity(flywheelRPM);
        double launchAngle = Math.toRadians(hoodAngleDeg);

        // Projectile motion with optional air resistance
        // Returns predicted landing position
    }
}
```

**Integration with Vision Sim:**
- Simulated shots can create "virtual game pieces" in field sim
- Vision system can then detect these for scoring validation
- Useful for auto routine development

**What to Simulate:**
| Component | Physics Model | Purpose |
|-----------|---------------|---------|
| Turret azimuth | DCMotorSim | Test tracking algorithms |
| Flywheel spinup | DCMotorSim | Test ready-to-fire logic |
| Hood angle | DCMotorSim or linear | Test interpolation tables |
| Projectile flight | Kinematic equations | Validate shot calculations |
| Game piece in chamber | State machine | Test intake to shoot handoff |

---

## Summary: What's Next?

| System | Status | Priority Action |
|--------|--------|-----------------|
| Drivetrain | Complete | Tune for 2026 game requirements |
| Vision | Complete | Add game piece detection camera? |
| Intake/Fuel | Basic | Add beam breaks, state machine |
| Climb | Hardware only | Implement subsystem once mechanism designed |
| Shooter/Turret | Not started | Design based on game requirements |
| Telemetry | Basic | Add AdvantageKit logging |
| Simulation | Good foundation | Extend for new mechanisms |

---

## Schedule

### Overview

| Phase | Dates | Duration | Notes |
|-------|-------|----------|-------|
| **Mechanical Build + Integration Planning** | Jan 30 - Feb 4 | 6 days | Parallel work - programming involved in sensor/mount decisions |
| **Mechanical Finalization** | Feb 5 - Feb 8 | 4 days | Robot ready to program by Feb 9 |
| **Code** | Feb 9 - Feb 22 | 14 days | All subsystems, teleop, autonomous |
| **Test & Tune** | Feb 23 - Feb 28 | 6 days | PID tuning, auto validation, driver practice |
| **Freeze** | Mar 1 - Mar 5 | 5 days | Stabilize, prepare for travel |
| **Competition #1** | Mar 6-8 | Weekend | First event |
| **Iteration Window** | Mar 9 - Mar 26 | 18 days | Apply lessons learned |
| **Competition #2** | Mar 27-29 | Weekend | Second event - peak performance |

### Available Development Time

**Code Phase (Feb 9 - Feb 22)**
| Day Type | Days | Hours/Day | Total Hours |
|----------|------|-----------|-------------|
| Weekends | 4 | 7-12 hrs | 28-48 hrs |
| Weekdays | 10 | 2.5-5.5 hrs | 25-55 hrs |
| **Total** | **14 days** | | **53-103 hrs** |

**Test & Tune (Feb 23 - Feb 28)**
| Day Type | Days | Hours/Day | Total Hours |
|----------|------|-----------|-------------|
| Weekends | 2 | 7-12 hrs | 14-24 hrs |
| Weekdays | 4 | 2.5-5.5 hrs | 10-22 hrs |
| **Total** | **6 days** | | **24-46 hrs** |

**Combined: ~75-150 hours before freeze**

---

## Critical Path

### Week of Jan 30 - Feb 8 (Mechanical Build + Sim Development)

```
PARALLEL TRACKS:

[Mechanical Team]                    [Programming Team]
        |                                    |
        v                                    v
  Robot Assembly  <-- Integration -->  Sim Development
        |              Planning              |
        v                                    v
  Sensor Mounting                    Camera Proof-of-Life (Test Bot)
        |                                    |
        v                                    v
  Wiring/CAN Bus                     Climb Subsystem Scaffolding
        |                                    |
        v                                    v
  Robot Ready (Feb 8)                Intake State Machine Design
                                             |
                                             v
                                     Auto Path Prototypes (Sim)
```

**Key Deliverables by Feb 8:**
- [ ] Camera proof-of-life on test bot (feeds, tags visible, dashboard working)
- [ ] Climb subsystem sim scaffolding (if CAD available)
- [ ] Intake state machine design document
- [ ] Vortex motor GO/NO-GO decision
- [ ] Robot dimensions for sim (from CAD or measurements)

### Code Week 1: Feb 9-15 (Hardware Integration)

| Priority | Task | Dependencies |
|----------|------|--------------|
| P0 | Vision system on competition bot | Cameras mounted, calibrated |
| P0 | Drivetrain validation on real hardware | Robot operational |
| P1 | Climb subsystem integration | Mechanism complete |
| P1 | Intake sensor integration (beam breaks) | Sensors wired |
| P2 | Port sim-tested code to real bot | Sim work complete |

### Code Week 2: Feb 16-22 (Integration & Autonomous)

| Priority | Task | Dependencies |
|----------|------|--------------|
| P0 | Vision pose estimation validation | Vision working |
| P0 | Autonomous routines (real hardware) | Drivetrain tuned |
| P1 | Drivetrain PID tuning | Robot driving |
| P1 | Teleop controls finalization | All subsystems operational |
| P2 | Full system integration testing | All subsystems coded |

### Test & Tune: Feb 23-28

| Day | Focus |
|-----|-------|
| Feb 23 (Sat) | Auto routine validation, initial driver practice |
| Feb 24 (Sun) | PID refinement, edge case testing |
| Feb 25-27 (M-W) | Bug fixes, driver practice, strategy refinement |
| Feb 28 (Fri) | Final validation, pre-freeze checklist |

---

## Risk Matrix

| Risk | Likelihood | Impact | Mitigation | Owner |
|------|------------|--------|------------|-------|
| **Cameras not working** | Medium | Critical | Proof-of-life on test bot THIS WEEK; Limelight backup plan | Programming |
| **Climb mechanism not ready** | Medium | High | Start sim scaffolding now; prioritize early in Code phase | Programming + Mech |
| **Vision pose estimation unreliable** | Low | High | Validate in sim NOW; fallback to odometry-only mode | Programming |
| **Autos don't work on real field** | Medium | High | Build simple, reliable autos first; fancy ones later | Programming |
| **CAD not finalized for sim** | Medium | Medium | Get "good enough" dimensions; iterate as CAD updates | Mech → Programming |
| **Vortex motor switch required** | Low | Critical | Research NOW; decision by Feb 4 | Programming + Mech |
| **Test & Tune time insufficient** | High | High | Extend into Mar 9-26 gap if needed | All |

---

## Immediate Actions (This Week: Jan 30 - Feb 4)

| Priority | Task | Owner | Deadline | Status |
|----------|------|-------|----------|--------|
| 🔴 P0 | Camera proof-of-life on test bot | Programming | Feb 4 | [ ] |
| 🔴 P0 | Get robot dimensions for sim | Mech → Programming | Feb 2 | [ ] |
| 🟡 P1 | Climb subsystem sim scaffolding | Programming | Feb 8 | [ ] |
| 🟡 P1 | Intake state machine design doc | Programming | Feb 4 | [ ] |
| 🟡 P1 | Vortex research - GO/NO-GO decision | Programming + Mech | Feb 4 | [ ] |
| 🟢 P2 | Draft auto routine strategies | Programming | Feb 8 | [ ] |
| 🟢 P2 | Identify beam break sensor locations | Mech + Programming | Feb 4 | [ ] |

---

## Open Questions (Require Team Discussion)

### Climb Mechanism
- [ ] What is the climb style for 2026? (Hook, elevator, telescope, winch)
- [ ] Is there enough CAD/design info to start sim work?
- [ ] Synchronized dual-motor control needed?

### Shooter/Turret
- [ ] Is a turret confirmed for 2026, or still uncertain?
- [ ] If yes: turret range (180°, 270°, continuous)?
- [ ] Variable shot angles or fixed trajectory?

### Autonomous
- [ ] How many auto routines are needed for Comp #1?
- [ ] Starting positions to support?
- [ ] Scoring patterns required?

### Vortex Motors
- [ ] Is this a "might happen" or "will happen"?
- [ ] When is the final decision deadline?
- [ ] If switching, what's the code impact? (Motor controller differences?)

---

## Competition Strategy

### Competition #1 (Mar 6-8): Learning Event
**Goal:** Functional robot, reliable basics, gather data

**Minimum Viable Robot:**
- [x] Drivetrain (complete)
- [ ] Vision localization (validated)
- [ ] Intake (basic functionality)
- [ ] 1-2 reliable auto routines
- [ ] Teleop controls (all subsystems)

**Nice to Have:**
- [ ] Climb (if ready)
- [ ] Advanced auto routines
- [ ] Shooter tuning refinements

### Iteration Window (Mar 9-26)
**Goal:** Apply lessons learned from Comp #1

- Fix bugs discovered in competition
- Add features that were cut for time
- Refine autonomous routines based on real field experience
- Additional driver practice
- Climb tuning (if not ready for Comp #1)

### Competition #2 (Mar 27-29): Peak Performance
**Goal:** Optimized robot, refined strategy, confident drivers

- All subsystems fully tuned
- Multiple auto routines for different scenarios
- Drivers comfortable with all controls
- Backup strategies prepared
