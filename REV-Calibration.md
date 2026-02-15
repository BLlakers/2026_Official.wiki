There are two methods for calibrating swerve module absolute encoders. **You must choose one method and stick with it.** Mixing both methods will cause inconsistent behavior and calibration failures.

---

## Method 1: Hardware Zeroing (RECOMMENDED)

### What It Does
Burns the zero offset directly into the SPARK MAX controller's firmware. The absolute encoder will natively report 0.0 when the wheel is aligned forward.

### Benefits
- ✅ **Simplest workflow** - Align wheel, click button, done
- ✅ **One-time setup** - Persists permanently, survives code updates and power cycles
- ✅ **Cleaner code** - No offset math needed in your swerve module classes
- ✅ **Less error-prone** - No copying floating point values or risk of swapping module offsets
- ✅ **Industry standard** - What most competitive FRC teams use

### Calibration Process

1. **Install REV Hardware Client** on your laptop (if not already installed)

2. **Connect to SPARK MAX**
   - Use USB-C cable directly to SPARK MAX, OR
   - Use CAN bridge/USB-CAN adapter to access via CAN bus

3. **For Each Module** (Front Left, Front Right, Rear Left, Rear Right):
   
   a. **Select the steering motor's SPARK MAX** in REV Hardware Client
   
   b. **Verify "Inverted" setting** 
      - Navigate to motor configuration
      - Ensure inversion is correct for your setup
   
   c. **Physically align the module**
      - Insert 1/8" or 3mm hex key into alignment pocket on top of module
      - This locks the wheel pointing straight forward
   
   d. **Navigate to "Absolute Encoder" tab** in REV Hardware Client
   
   e. **Click "Set Zero Offset" button**
      - This reads the current absolute position and stores it as the zero point
   
   f. **Click "Burn Flash"**
      - **CRITICAL**: Changes are not permanent until you burn to flash
      - Without this step, calibration will be lost on power cycle
   
   g. **Remove hex key and verify**
      - Rotate the module by hand
      - Watch the position value in REV Hardware Client
      - It should read approximately 0.0 when aligned forward

4. **Repeat for all 4 modules**

5. **Deploy your code** (no offset values needed in code)

6. **Final verification**
   - Power cycle robot
   - Check SmartDashboard - all modules should show near 0.0 when aligned forward

### Code Implementation
```java
// With hardware zeroing, your code is simple:
public class SwerveModule {
    private final CANSparkMax steeringMotor;
    private final SparkAbsoluteEncoder absoluteEncoder;
    
    public SwerveModule(...) {
        steeringMotor = new CANSparkMax(canId, MotorType.kBrushless);
        absoluteEncoder = steeringMotor.getAbsoluteEncoder(Type.kDutyCycle);
        
        // No offset needed!
    }
    
    public double getAngle() {
        // Encoder already reports 0.0 when aligned forward
        return absoluteEncoder.getPosition() * 2 * Math.PI; // Convert to radians if needed
    }
}
```

---

## Method 2: Software Offsets

### What It Does
Stores the absolute encoder positions in your code and subtracts them mathematically to calculate the true wheel angle.

### Benefits
- ✅ **No REV Hardware Client needed** - Can recalibrate at competition without special software
- ✅ **Version controlled** - Calibration values stored in code repository
- ✅ **Flexible** - Easy to swap modules during development without recalibrating hardware

### Drawbacks
- ❌ **More complex workflow** - Must capture values, edit code, redeploy
- ❌ **Error-prone** - Easy to transpose values or make typos
- ❌ **Clutters code** - Offset constants and math in every swerve module
- ❌ **Requires redeployment** - Any calibration change means code change

### Calibration Process

1. **Clear any existing hardware offsets**
   - Open REV Hardware Client
   - Connect to each SPARK MAX
   - Navigate to "Absolute Encoder" tab
   - Set "Zero Offset" to 0.0
   - Burn flash
   - This ensures hardware offsets don't interfere with software offsets

2. **Set all software offsets to 0.0 in code**
   ```java
   private static final double FRONT_LEFT_OFFSET = 0.0;
   private static final double FRONT_RIGHT_OFFSET = 0.0;
   private static final double REAR_LEFT_OFFSET = 0.0;
   private static final double REAR_RIGHT_OFFSET = 0.0;
   ```

3. **Deploy code to robot**

4. **Physically align all modules**
   - Use 1/8" or 3mm hex key in alignment pockets
   - All wheels pointing straight forward

5. **Record absolute positions from SmartDashboard**
   - Example values:
     - Front Left: 3.815
     - Front Right: 5.982
     - Rear Left: 1.720
     - Rear Right: 4.853

6. **Update offsets in code**
   ```java
   private static final double FRONT_LEFT_OFFSET = 3.815;
   private static final double FRONT_RIGHT_OFFSET = 5.982;
   private static final double REAR_LEFT_OFFSET = 1.720;
   private static final double REAR_RIGHT_OFFSET = 4.853;
   ```

7. **Redeploy code**

8. **Verify**
   - With wheels aligned forward, SmartDashboard should show angles near 0.0

### Code Implementation
```java
public class SwerveModule {
    private final CANSparkMax steeringMotor;
    private final SparkAbsoluteEncoder absoluteEncoder;
    private final double offset;
    
    public SwerveModule(int canId, double offsetRadians) {
        steeringMotor = new CANSparkMax(canId, MotorType.kBrushless);
        absoluteEncoder = steeringMotor.getAbsoluteEncoder(Type.kDutyCycle);
        this.offset = offsetRadians;
    }
    
    public double getAngle() {
        double rawPosition = absoluteEncoder.getPosition();
        return (rawPosition - offset) * 2 * Math.PI; // Apply offset and convert to radians
    }
}
```

---

## CRITICAL: Don't Mix Methods!

### Why Mixing Fails

If you have:
- Hardware offset burned to SPARK MAX: 3.815
- Software offset in code: 3.815

Your calculation becomes:
```
actual_angle = (hardware_adjusted_position - software_offset)
actual_angle = (0.0 - 3.815) = -3.815  ❌ WRONG!
```

### Symptoms of Mixed Calibration
- Modules pointing in wrong directions after calibration
- Inconsistent behavior between power cycles
- Different modules behaving differently
- Calibration "working" then mysteriously breaking

### How to Fix Mixed Calibration

1. **Choose one method** (hardware recommended)
2. **Clear the other method completely**:
   - If using hardware: Set all software offsets to 0.0 in code
   - If using software: Reset all hardware offsets to 0.0 in REV Hardware Client and burn flash
3. **Start calibration fresh** using only your chosen method

---

## Troubleshooting

### "My calibration worked, then stopped working after power cycle"
- **Cause**: Used hardware method but forgot to burn flash
- **Fix**: Recalibrate and ensure you click "Burn Flash" in REV Hardware Client

### "Different modules behave differently"
- **Cause**: Mixed calibration methods across modules
- **Fix**: Check REV Hardware Client for each SPARK MAX, ensure all are using same method

### "Can't capture SmartDashboard values, they change too fast"
- **Cause**: Trying to use software method with noisy readings
- **Fix**: Switch to hardware method (recommended) or temporarily add logging to capture values

### "REV Hardware Client can't connect to SPARK MAX"
- **Cause**: CAN bus issues, wrong device selected, or connectivity problems
- **Fix**: 
  - Try USB-C direct connection to SPARK MAX
  - Check CAN bus wiring and termination
  - Verify SPARK MAX CAN IDs are unique and correct

### "Calibration values drift over time"
- **Cause**: Mechanical issue - module alignment changing due to loose hardware
- **Fix**: Check all bolts and set screws on swerve modules, especially on steering axis

---

## Recommendation

**Use Hardware Zeroing (Method 1)** unless you have a specific reason not to.

It's simpler, less error-prone, and the industry standard. The workflow of using REV Hardware Client is much easier than capturing floating point values from SmartDashboard and editing code.

The only valid reasons to use software offsets are:
1. You're at competition without REV Hardware Client access (rare)
2. You frequently swap modules between robots during development
3. Team policy requires all configuration in code (organizational preference)

For 99% of teams, hardware zeroing is the right choice.

---

## Quick Reference Card

### Hardware Method Checklist
- [ ] Install REV Hardware Client
- [ ] Connect to SPARK MAX (USB-C or CAN)
- [ ] Align module with hex key
- [ ] Click "Set Zero Offset"
- [ ] Click "Burn Flash" ⚠️ DON'T FORGET THIS
- [ ] Repeat for all modules
- [ ] Verify in SmartDashboard

### Software Method Checklist
- [ ] Clear hardware offsets in REV Hardware Client
- [ ] Set code offsets to 0.0
- [ ] Deploy code
- [ ] Align all modules with hex keys
- [ ] Record all absolute positions
- [ ] Update offsets in code
- [ ] Redeploy
- [ ] Verify in SmartDashboard

---

*Document prepared for FRC team swerve drive calibration training*
