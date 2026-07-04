# IEEE Environmental Track — Competition Notes

**Owner:** All teams (coordinated by Software lead)  
**Status:**  Research phase

---

## Why IEEE?

- Full design freedom — no theme lock, no arena restrictions
- Research paper submission required alongside demo
- Strong resume/portfolio value
- Aligns with project's Razorpay problem framing: *Urban Infrastructure — Inefficiencies in decentralized waste collection*

---

## Relevant IEEE Conference Targets

| Conference | Typical Deadline | Notes |
|---|---|---|
| IEEE ICRA (Int. Conf. on Robotics and Automation) | Sept–Oct (for May) | Top-tier, highly competitive |
| IEEE IROS (Int.elligent Robots and Systems) | Mar (for Oct) | Strong env/field robotics track |
| IEEE RAS India Chapter events | Varies | Regional, more accessible for first submission |
| IEEE Access (journal) | Rolling | Open-access, good for extended writeup |

> **Action item:** Software lead to identify the nearest upcoming deadline and back-calculate a paper-ready demo date.

---

## Paper Structure (Draft Outline)

1. **Abstract** — Autonomous urban waste collection rover with 3-class CV segregation
2. **Introduction** — Problem statement, urban waste stats, related work
3. **System Overview** — Architecture block diagram
4. **Hardware Design**
   - 4a. Rocker-bogie chassis
   - 4b. 4-DOF arm + hybrid gripper
   - 4c. Sensor suite (ZED 2, RPLiDAR, IMU)
5. **Perception Pipeline** — YOLOv8s + material sensor fusion + ArUco
6. **Navigation & SLAM** — Isaac ROS Visual SLAM + Nav2 TEB
7. **Safety Architecture** — Layered human avoidance (YOLO + TEB + ultrasonic)
8. **Manipulation** — IK solver + pick-and-deposit sequence
9. **Experimental Results** — Detection accuracy, pick success rate, navigation metrics
10. **Conclusion & Future Work**

---

## Key Metrics to Collect for Paper

| Metric | Target | Measurement method |
|---|---|---|
| Waste detection mAP | > 0.75 | YOLO validation set |
| Pick success rate | > 80% | Hardware trials (N=50) |
| False positive rate (non-waste picked) | < 10% | Hardware trials |
| Navigation success (10m outdoor run) | > 90% | Field test |
| Pedestrian avoidance response time | < 500ms | Timed test |
| Autonomy run time | > 30 min | Continuous operation |

---

## Competition Demo Checklist

- [ ] Robot navigates autonomously (no teleoperation)
- [ ] Detects and classifies at least 2 waste types correctly
- [ ] Arm picks up at least 3 objects in sequence
- [ ] Segregates into correct bins
- [ ] Avoids a static obstacle
- [ ] Avoids a walking person
- [ ] Returns to home base on command

---

## Files in this directory

- Place IEEE guidelines PDF, scoring rubrics, and paper drafts here
- `paper_draft_v1.md` / `paper_draft_v1.pdf` — working paper draft
