## CAN ID Assignments

Confirm every ID with the build team's wiring diagram before first power-on. Two devices
sharing a CAN ID will cause unpredictable failures that are difficult to diagnose.

| ID | Subsystem | Motor | Controller | Notes |
|---|---|---|---|---|
| 1 | Drivetrain — FL Drive | NEO Vortex | SparkFlex | |
| 2 | Drivetrain — FL Turn | NEO | SparkMax | |
| 3 | Drivetrain — FR Drive | NEO Vortex | SparkFlex | |
| 4 | Drivetrain — FR Turn | NEO | SparkMax | |
| 5 | Drivetrain — BR Drive | NEO Vortex | SparkFlex | |
| 6 | Drivetrain — BR Turn | NEO | SparkMax | |
| 7 | Drivetrain — BL Drive | NEO Vortex | SparkFlex | |
| 8 | Drivetrain — BL Turn | NEO | SparkMax | |
| 9 | Intake — Roller | NEO Vortex | SparkFlex | |
| 10 | Intake — Lift Motor 1 (right) | NEO | SparkMax | |
| 11 | Intake — Lift Motor 2 (left) | NEO | SparkMax | Likely inverted — confirm on first power-on |
| 12 | Climb | NEO | SparkMax | |
| 13 | Relay | NEO | SparkMax | |
| 14 | Indexer | NEO | SparkMax | |
| 15 | Turret Rotation | NEO | SparkMax | Motor-side gear ratio 20:1; full ratio TBD from CAD |
| 16 | Shooter — Rear Flywheel B (4") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 17 | Shooter — Front Flywheel A (3") | NEO | SparkMax | One of 16/17 must be inverted — confirm before enabling |
| 20 | PDH | N/A | REV PD Hub | Configured in Robot.java |