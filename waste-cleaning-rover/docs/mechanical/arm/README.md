# Robotic Arm — 4-DOF Design

**Owner:** Mechanical Team  
**Status:**  Design phase

--- ## Overview

A **4-DOF robotic arm** mounted on the rover's front plate. Reaches down to ground level to pick up litter and deposit it onto the internal conveyor belt tray.

## Degrees of Freedom

| Joint | Type | Range | Actuator |
|---|---|---|---|
| J0 — Base yaw | Revolute | ±90° | High-torque servo (e.g., MG996R or DS3225) |
| J1 — Shoulder | Revolute | 0°–135° | High-torque servo |
| J2 — Elbow | Revolute | 0°–150° | Medium servo |
| J3 — Gripper | Prismatic/Revolute | Open/close | Small servo | ## Gripper Design: Hybrid Jaw + Scoop

The gripper has two modes:
- **Jaw mode:** Parallel jaws close around rigid objects (bottles, cans)
- **Scoop mode:** Lower jaw acts as a flat scoop plate for flat/flexible litter (wrappers, paper)

```
      ┌─────────────┐
      │  Upper jaw  │ ← closes down
      │─────────────│
      │  Scoop/base │ ← flat plate, scoops under litter
      └─────────────┘
```

## Reach Requirement

- Arm must reach from mount height (~250mm above ground) to ground level
- Horizontal reach: ~350–400mm from rover body face
- Must clear the conveyor belt tray on deposit (inward fold motion)

## Interface with Other Teams

- **→ Electrical:** Servo specs (voltage, current, stall torque) required for power rail sizing
- **→ Electrical:** Servo PWM signal wiring → STM32F4 timer channels
- **→ Software:** URDF joint limits must match physical servo ranges exactly
- **→ Software:** ArUco marker on arm workspace tray for IK reference — coordinate with `src/perception/aruco_handler/`

## CAD Files

Place `.step` and `.f3d` files here. Export URDF to `simulation/urdf/arm/`.
