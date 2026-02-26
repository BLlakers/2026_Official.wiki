## Dual Raspberry Pi 5 Vision System with AprilTag Detection

---

## Overview

This document analyzes the power demands of an FRC robot equipped with a dual Raspberry Pi 5 vision system running four cameras with AprilTag detection pipelines. It covers the full robot power budget, the contribution of the vision system, and key considerations for stable power delivery.

---

## FRC Battery Specifications

The FRC rules mandate a single sealed lead-acid (SLA) battery meeting the following specs:

| Parameter | Value |
|---|---|
| Nominal Voltage | 12V |
| Capacity (20-hr rate) | 17–18 Ah |
| Total Energy | ~216 Wh |
| Peak Current (brief) | >180A |
| Internal Resistance (healthy) | ~15–20 mΩ |

A healthy, fully charged battery reads approximately **12.6–13.0V** at rest. Under heavy load, voltage sag due to internal resistance is the primary concern — not capacity.

---

## Vision System Power Draw

### Component Breakdown

| Component | Voltage | Current Draw | Power |
|---|---|---|---|
| Raspberry Pi 5 (×2, full load) | 5V | ~3–5A each | ~6W each / **12W total** |
| USB Cameras (×4) | 5V (via Pi) | ~0.5–1A each | ~0.5–1W each / **~3W total** |
| Buck Converter Inefficiency (~12%) | — | — | ~1.8W overhead |
| **Vision System Total** | **12V input** | **~1.3–1.5A** | **~15–18W** |

### Notes on Pi 5 Power Requirements

The Raspberry Pi 5 is significantly more power-hungry than previous generations:

- The official Raspberry Pi 5 power supply is rated at **5V/5A (25W)**
- Under heavy AprilTag detection compute load, the Pi 5 can draw **3–5A at 5V**
- Two Pi 5s simultaneously running vision pipelines should be budgeted at **5A each** to avoid under-voltage throttling
- The older CTRE Voltage Regulator Module (VRM) is rated at only 5V/2A — **this is insufficient** for a Pi 5 and will cause the Pi to throttle or reboot under load

---

## Full Robot Power Budget

### Typical Match Current Draws

| System | Sustained Draw | Peak Draw | Notes |
|---|---|---|---|
| Swerve Drivetrain (4 motors) | 20–40A | 100–160A | Per motor: 40–50A at wheel slip |
| Shooter / Manipulator Motors | 10–40A | 40–80A | Mechanism dependent |
| roboRIO | ~1A | ~2A | Core control system |
| FRC Radio (OpenMesh / Vivid) | ~1A | ~1.5A | |
| Vision System (2× Pi 5 + 4 cameras) | **~1.3–1.5A** | **~2A** | See above |
| LEDs, Servos, Pneumatics | 1–5A | 5–10A | Configuration dependent |
| **Total (typical sustained)** | **~35–90A** | **~120–180A** | Highly match-dependent |

### Match Energy Consumption Estimate

A typical FRC match lasts **2 minutes 30 seconds (150 seconds)**.

At an average sustained draw of **40A**:

```
Energy consumed = 40A × (150s / 3600) = 1.67 Ah
```

This represents roughly **9% of the 18Ah battery capacity** — demonstrating that capacity is almost never the limiting factor in a single match.

---

## The Real Risk: Voltage Sag

### Why Sag Matters

SLA batteries have internal resistance. Under high current draw, the terminal voltage drops:

```
Voltage sag = Current × Internal Resistance
At 100A draw: sag = 100A × 0.018Ω = 1.8V
Effective terminal voltage: 12.6V - 1.8V = ~10.8V
```

At extreme peak draws (160A+):

```
sag = 160A × 0.018Ω = 2.9V
Effective terminal voltage: ~9.7V
```

### roboRIO Brownout Thresholds

| Voltage | Event |
|---|---|
| Below 6.8V | 6V PWM rail starts to drop |
| Below 6.3V (roboRIO 1) / 6.75V (roboRIO 2) | Brownout protection activates; PWM outputs disabled |
| Below 4.5V | Device may blackout entirely |

Brownout protection kicks in to protect the roboRIO — **it is caused by drivetrain motor spikes, not vision coprocessors.**

---

## Impact of the Dual Pi 5 Vision System

### Direct Power Impact: Minimal

| Metric | Value |
|---|---|
| Vision system current at 12V | ~1.3–1.5A |
| Percentage of battery capacity per match | < 0.5% |
| Contribution to voltage sag | ~0.03V (negligible) |
| Brownout risk from vision system | **None** |

The vision system draws approximately the same current as the robot's radio. It has no meaningful impact on battery life or voltage stability during a match.

### The Real Pi 5 Risk: Local Power Delivery

The concern with Pi 5s is not the battery — it's ensuring **clean, adequately-rated 5V power delivery** to the Pi itself. If the buck converter or VRM is undersized, the Pi will:

1. Throttle its CPU, degrading AprilTag detection frame rate
2. Reboot unexpectedly, causing loss of pose estimation mid-match
3. Display the low-voltage lightning bolt icon (if a display is connected)

None of these events will harm the battery or cause a robot brownout — but they will cause vision system failures at the worst possible moment.

---

## Power Delivery Recommendations

### Buck Converter / VRM Selection

| Option | Rating | Suitable for Pi 5? |
|---|---|---|
| CTRE VRM (legacy) | 5V/2A per channel | ❌ No — insufficient |
| REV Robotics PDH + dedicated 5V/5A buck | 5V/5A | ✅ Yes |
| Pololu D24V50F5 (5V/5A buck) | 5V/5A | ✅ Yes |
| Official RPi 5V/5A USB-C PSU via USB-PD circuit | 5V/5A | ✅ Yes |

### Wiring Best Practices

- **Fuse the vision circuit at 10A** at the PDH/PDP — adequate headroom above ~3A draw without risk of nuisance trips
- Run vision power on a **dedicated PDH channel**, isolated from motor controller circuits
- Use **minimum 18 AWG wire** for 5V runs to the Pi; shorter runs are better
- A **capacitor or small UPS buffer** (e.g., a small LiPo with a UPS HAT) can ride out brief voltage sags on the 12V bus, though verify legality under R602

### PhotonVision / Limelight Note

If using PhotonVision on the Pi 5, the PhotonVision team recommends a **5V/5A minimum supply** and has documented Pi 5 power issues at lower ratings. Budget for worst-case pipeline load, not idle consumption.

---

## Summary

| Concern | Verdict |
|---|---|
| Will 2× Pi 5 + 4 cameras drain the battery? | No — consumes < 1% of match energy |
| Will the vision system cause brownouts? | No — drivetrain motors are the brownout risk |
| Will the battery last a full match? | Yes, with significant capacity to spare |
| What is the actual Pi 5 power risk? | Undersized 5V buck converter causing Pi throttle/reboot |
| Recommended 5V supply per Pi 5 | 5V / 5A minimum |
| Recommended PDH fuse for vision circuit | 10A |

The FRC 12V 18Ah battery is more than adequate for a robot running a dual Pi 5 vision system. The focus should be on **clean local 5V power delivery** to the Pis, and **motor current limiting** on the drivetrain to manage voltage sag — both of which are independent of the vision system's power demands.

---

*Document prepared for FRC team use. Battery specifications per FIRST Game Manual R601. Pi 5 power figures per Raspberry Pi Foundation official documentation.*
