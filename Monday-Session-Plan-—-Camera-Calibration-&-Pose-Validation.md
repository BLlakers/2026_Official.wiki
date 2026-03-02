**4:30pm – 9:00pm (~4.5 hours)**

---

## Time Budget

| Time        | Task                                             |
|-------------|--------------------------------------------------|
| 4:30–6:00   | Calibrate all 4 cameras (~20 min/camera)         |
| 6:00–6:30   | Deploy robot code, verify NT data is flowing     |
| 6:30–9:00   | Pose estimation validation                       |

---

## Pre-Session Checklist

- [ ] CharUco board printed and large enough to fill ~50% of camera frame
- [ ] AprilTag IDs on test field elements match the 2026 field layout JSON
- [ ] Know which NT key the estimated pose is published under (check telemetry code)
- [ ] AdvantageScope field layout set to **2026 Reefscape**
- [ ] Camera transform measurements written down for reference (from `VisionSubsystemContext.java`)

---

## Phase 0: Align to latest (4:00–4:30)
1. Pull and deploy the latest [task/integration]() code
2. Ensure that cameras are renamed within PhotonVision to align to the latest naming convention
    - `pv-right-front`
    - `pv-left-front`
    - `pv-right-side`
    - `pv-left-side`

## Phase 1: Camera Calibration (4:30–6:00)

**Run Pi-A and Pi-B simultaneously with two people** — each person on their own PhotonVision UI.
This cuts the calibration block roughly in half.

- Pi-Front UI: `http://photonvision-front.local:5800` → front-right + front-left cameras
    - *Document the statically assigned IP here*
- Pi-Side UI: `http://photonvision-side.local:5800` → right-side + left-side cameras
    - *Document the statically assigned IP here*

### Per-Camera Calibration Steps
1. Go to **Cameras tab** → select camera → **Calibration tab**
2. Select **CharUco** board
3. Capture **~30 snapshots** with varied poses (see board movement guide below)
4. Click **Calibrate** → target RMS < 1.0 px (< 0.5 px is excellent)
5. After calibrating: enable **3D mode** and **Do Multi-Target Estimation** in the Output tab
6. **Immediately verify** 3D detection: hold an AprilTag in front of the camera and confirm a pose appears in the UI

> ⚠️ Do not move on from a camera until 3D detection is confirmed working.

### Board Movement Guide (30 shots)
| Shots | Movement |
|-------|----------|
| 5     | Flat board, moved to frame center + 4 corners |
| 8     | Tilt top/bottom/left/right ~30–45° toward camera |
| 8     | Diagonal tilts at various frame positions |
| 5     | In-plane rotation: 15°, 30°, 45°, 60°, 90° |
| 4     | Close distance (~60–70% frame fill) with tilts |

**Avoid:** near-identical shots, angles > 60°, board partially out of frame.

### RMS Targets
| RMS      | Assessment                          |
|----------|-------------------------------------|
| < 0.5 px | Excellent                           |
| 0.5–1.0  | Good, usable                        |
| 1.0–1.5  | Acceptable, recalibrate if possible |
| > 1.5 px | Redo — will hurt multi-tag accuracy |

---

## Phase 2: Deploy & Verify NT (6:00–6:30)

1. Build and deploy robot code
2. Connect AdvantageScope to robot NT
3. Confirm vision pose data is flowing:
   - Check the NT key where estimated pose is published
   - Confirm it's updating when an AprilTag is in view
4. Add a **Field** widget in AdvantageScope → set to 2026 Reefscape → add robot pose source

---

## Phase 3: Pose Estimation Validation (6:30–9:00)

### Known-Position Tests
Rather than just driving around, do structured position checks:

1. Place robot at a **measured location** relative to a tag (e.g., 2m directly in front, facing it)
2. Observe where the robot appears on the AdvantageScope field diagram
3. Compare to actual position
4. Repeat from multiple known positions and headings

### Diagnosing Errors
| Error Type                        | Likely Cause                                 |
|-----------------------------------|----------------------------------------------|
| Consistent X/Y offset             | Camera transform translation is wrong        |
| Rotated / skewed estimate         | Camera transform rotation is wrong           |
| Noisy/jumpy but roughly correct   | Marginal calibration RMS or ambiguity too loose |
| Way off for specific tags only    | Those tag IDs missing from field layout JSON |

> ⚠️ **Biggest risk:** Camera transforms in `VisionSubsystemContext.java` not matching physical
> mounting. Even perfect calibration produces wrong poses if transforms are off.
> Verify X/Y/Z offsets and pitch/yaw/roll for each camera before the session.

### What "Good Enough" Looks Like Tonight
This session is about **confirming the pipeline is alive end-to-end**, not sub-centimeter accuracy.
Call it a success if:
- Robot appears on the correct side of the field when a tag is visible
- Pose snaps to a reasonable estimate when driving into tag view
- Error at a known position is within **~15–20cm**

Precision transform tuning comes after this baseline is confirmed.

---

## Camera Reference

| Camera          | Pi   | Name in Code                    |
|-----------------|------|---------------------------------|
| Front-Right     | Pi-A | `photonvision-front-right`      |
| Front-Left      | Pi-A | `photonvision-front-left`       |
| Right-Side      | Pi-B | `photonvision-right-side`       |
| Left-Side       | Pi-B | `photonvision-left-side`        |
