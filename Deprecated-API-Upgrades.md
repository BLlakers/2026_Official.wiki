This document tracks deprecated APIs in the codebase and provides guidance for upgrading to current implementations.

## Summary

| Priority | Count | Description |
|----------|-------|-------------|
| High | 2 | WPILib Gyro interface deprecation (marked for removal) |
| Medium | 4 | REV SparkMax configuration pattern changes |
| Low | 2 | Verify PhotonVision/WPILib API compatibility |

---

## Dependency Updates

Before addressing code deprecations, ensure vendor dependencies are current.

### Vendor Dependency Checklist

| Vendor | Current File | Action Required |
|--------|--------------|-----------------|
| REV Robotics | `vendordeps/REVLib.json` | Verify version 2026.x.x |
| Studica (NavX) | `vendordeps/Studica.json` | Verify version 2026.x.x; note: renamed from `navx` |
| PhotonVision | `vendordeps/photonlib.json` | Verify version 2026.x.x |
| PathPlannerLib | `vendordeps/PathplannerLib.json` | Verify version 2026.x.x |

**Update Command:**
```
WPILib: Manage Vendor Libraries > Check for Updates (online)
```

---

## High Priority - Address First

These deprecations are marked for removal and may break in future WPILib versions.

### 1. WPILib Gyro Interface Deprecation

**Impact:** The `edu.wpi.first.wpilibj.interfaces.Gyro` interface is deprecated for removal. The NavX `AHRS` class implements this interface, so inherited methods should be migrated.

**Affected Files:**

| File | Line | Current Code | Replacement |
|------|------|--------------|-------------|
| `Drivetrain.java` | 259 | `navXSensorModule.getAngle()` | `navXSensorModule.getRotation2d().getDegrees()` |
| `Drivetrain.java` | 262 | `navXSensorModule.getRate()` | `navXSensorModule.getRawGyroZ()` |
| `Drivetrain.java` | 272 | `navXSensorModule.getAngleAdjustment()` | Remove or use alternative |
| `Drivetrain.java` | 711 | `navXSensorModule.getAngle()` | `navXSensorModule.getRotation2d().getDegrees()` |
| `Drivetrain.java` | 714 | `navXSensorModule.getAngleAdjustment()` | Remove or use alternative |

**Migration Steps:**

1. Replace `getAngle()` calls with `getRotation2d().getDegrees()`:
   ```java
   // Before
   Telemetry.record(prefix + "/GyroAngle", this.navXSensorModule.getAngle(), TelemetryLevel.LAB);

   // After
   Telemetry.record(prefix + "/GyroAngle", this.navXSensorModule.getRotation2d().getDegrees(), TelemetryLevel.LAB);
   ```

2. Replace `getRate()` with `getRawGyroZ()`:
   ```java
   // Before
   Telemetry.record(prefix + "/GyroRate", this.navXSensorModule.getRate(), TelemetryLevel.LAB);

   // After
   Telemetry.record(prefix + "/GyroRate", this.navXSensorModule.getRawGyroZ(), TelemetryLevel.LAB);
   ```

3. Remove or replace `getAngleAdjustment()`:
   ```java
   // Before
   Telemetry.record(prefix + "/NavX/AngleAdjustment", this.navXSensorModule.getAngleAdjustment(), TelemetryLevel.VERBOSE);

   // After - Remove entirely, or if needed for debugging:
   // This method is deprecated with no direct replacement. Consider removing this telemetry.
   ```

**Reference:**
- [WPILib Gyroscopes Documentation](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/gyros-software.html)
- [Studica NavX GitHub](https://github.com/Studica-Robotics/NavX)

---

### 2. Studica NavX Import Path (2025+)

**Impact:** The NavX vendor dependency was renamed from `navx` to `Studica` in 2025.

**Current Code (verify):**
```java
import com.studica.frc.AHRS;
```

**Constructor Pattern (2025+):**
```java
// New constructor pattern
navx = new AHRS(AHRS.NavXComType.kMXP_SPI);

// With custom update rate
navx = new AHRS(AHRS.NavXComType.kMXP_SPI, AHRS.NavXUpdateRate.k50Hz);
```

**Status:** Verify `Drivetrain.java` line 162 uses the current constructor pattern.

---

## Medium Priority

These deprecations still work but should be updated for best practices.

### 3. REV SparkMax smartCurrentLimit() Configuration

**Impact:** The `smartCurrentLimit()` method on `SparkMaxConfig` is deprecated in favor of the nested configuration pattern.

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `FuelSubsystem.java` | 72 | `feederConfig.smartCurrentLimit(...)` |
| `FuelSubsystem.java` | 78 | `launcherConfig.smartCurrentLimit(...)` |

**Migration:**

```java
// Before
SparkMaxConfig feederConfig = new SparkMaxConfig();
feederConfig.smartCurrentLimit(this.context.getFeederMotorCurrentLimit());

// After
SparkMaxConfig feederConfig = new SparkMaxConfig();
feederConfig.smartCurrentLimit(this.context.getFeederMotorCurrentLimit());
// Note: Verify with REV 2026 documentation - the API may use:
// feederConfig.secondaryCurrentLimit(limit) or
// feederConfig.currentLimit.smartCurrentLimit(limit)
```

**Reference:**
- [REV Robotics Documentation](https://docs.revrobotics.com/brushless/revlib)

---

### 4. REV SparkMax getAlternateEncoder()

**Impact:** The `getAlternateEncoder()` method signature may have changed.

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `TeamSparkMax.java` | 16 | Interface method `getAlternateEncoder()` |
| `TeamSparkMaxImpl.java` | 55-56 | `sparkMax.getAlternateEncoder()` |

**Migration:**

```java
// Verify current REV API - may need:
sparkMax.getAlternateEncoder(SparkMaxAlternateEncoder.Type.kQuadrature, countsPerRev)
// or use the new configuration-based approach
```

**Reference:**
- [REV SparkMax API Documentation](https://codedocs.revrobotics.com/java/com/revrobotics/spark/sparkmax)

---

## Low Priority - Verify Compatibility

These items should be verified against current documentation but may not require changes.

### 5. DutyCycleEncoder Constructor

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `SwerveModule.java` | 91-92 | `new DutyCycleEncoder(channel, fullRange, offset)` |

**Status:** The 3-parameter constructor was updated in WPILib 2025. Verify parameter meanings:
- Parameter 1: DIO channel
- Parameter 2: Full range (e.g., `2 * Math.PI` for radians)
- Parameter 3: Expected zero position

**Current Code:**
```java
this.turningMotorEncoder = new DutyCycleEncoder(
    this.context.getTurnEncoderPWMChannel(),
    TOTAL_ROTATIONAL_RANGE,
    this.context.getTurnOffset()
);
```

This appears to match the 2025+ API. Verify behavior is correct.

**Reference:**
- [WPILib Encoders Documentation](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/encoders-software.html)

---

### 6. PhotonVision SimCameraProperties

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `VisionSubsystem.java` | 116-134 | `SimCameraProperties` setter methods |

**Status:** Verify these setter methods are still valid in PhotonVision 2026:
- `setCalibration()`
- `setCalibError()`
- `setFPS()`
- `setAvgLatencyMs()`
- `setLatencyStdDevMs()`

**Reference:**
- [PhotonVision Documentation](https://docs.photonvision.org/)

---

### 7. PhotonVision Camera Stream Methods

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `VisionSubsystem.java` | 130-131 | `enableRawStream()`, `enableProcessedStream()` |
| `VisionSubsystem.java` | 148-149 | Same methods (disabled for rear camera) |

**Status:** Verify these methods are still valid in PhotonVision 2026.

---

### 8. AprilTagFieldLayout.loadField()

**Affected Files:**

| File | Line | Current Code |
|------|------|--------------|
| `VisionSubsystem.java` | 87 | `AprilTagFieldLayout.loadField(AprilTagFields.kDefaultField)` |
| `VisionAlignmentTestCommand.java` | 205 | Same usage |

**Status:** Verify `AprilTagFields.kDefaultField` is the correct enum for the 2026 game. This typically changes each season.

---

## Recommended Upgrade Order

### Phase 1: Dependencies (Before Code Changes)
1. Update all vendor dependencies to 2026 versions
2. Run `./gradlew build` to identify any immediate breaking changes
3. Review release notes for each vendor library

### Phase 2: High Priority (Breaking Changes)
1. Fix NavX `Gyro` interface deprecations in `Drivetrain.java`
2. Verify NavX constructor pattern is current
3. Test drivetrain functionality after changes

### Phase 3: Medium Priority (Best Practices)
1. Update SparkMax current limit configuration in `FuelSubsystem.java`
2. Review `getAlternateEncoder()` usage if applicable
3. Test fuel subsystem after changes

### Phase 4: Low Priority (Verification)
1. Verify `DutyCycleEncoder` behavior is correct
2. Confirm PhotonVision simulation APIs are current
3. Update `AprilTagFields` enum if needed for 2026 game

---

## Testing Checklist

After completing upgrades, verify:

- [ ] Robot code compiles without warnings
- [ ] Drivetrain responds correctly to joystick input
- [ ] NavX heading is accurate and continuous
- [ ] Vision system detects AprilTags in simulation
- [ ] Pose estimation updates correctly
- [ ] Swerve modules turn to correct angles
- [ ] Fuel subsystem motors respond correctly
- [ ] Autonomous routines execute properly

---

## References

- [WPILib 2026 Changelog](https://docs.wpilib.org/en/stable/docs/yearly-overview/yearly-changelog.html)
- [WPILib Deprecated List](https://github.wpilib.org/allwpilib/docs/release/java/deprecated-list.html)
- [REV Robotics REVLib Documentation](https://docs.revrobotics.com/brushless/revlib)
- [Studica NavX GitHub](https://github.com/Studica-Robotics/NavX)
- [PhotonVision Documentation](https://docs.photonvision.org/)
- [PathPlanner Documentation](https://pathplanner.dev/home.html)
