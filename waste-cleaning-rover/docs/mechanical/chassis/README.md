# Chassis — Rocker-Bogie Mechanism

**Owner:** Mechanical Team  
**Status:**  Design phase

--- ## Overview

The rover uses a **6-wheel rocker-bogie passive suspension system** — the same kinematic architecture used on NASA's Mars rovers (Curiosity, Perseverance). It allows all 6 wheels to maintain ground contact over obstacles up to the wheel diameter without any active actuation.

## Key Design Parameters (TBD)

| Parameter | Target | Notes |
|---|---|---|
| Wheel count | 6 | 2× front, 2× middle, 2× rear |
| Drive type | Differential (skid steer) | No steering servo — turn by speed differential |
| Max obstacle height | ~wheel radius | Design constraint |
| Ground clearance | > 80mm | For urban kerbs and roots |
| Total rover mass | < 15 kg | Battery + compute + arm included |
| Footprint | TBD | Must fit through standard gate (900mm) | ## Sub-components

- `bogie_link.urdf.xacro` — passive bogie arm kinematic chain
- `rocker_link.urdf.xacro` — rocker arm linking front and bogie
- `wheel.urdf.xacro` — wheel geometry + friction parameters
- `chassis_base.urdf.xacro` — top plate mounting the compute, arm, and sensors

## Material Considerations

- Frame: 20×20mm aluminium extrusion or 3mm aluminium sheet
- Bogies/rockers: CNC-cut aluminium or heavy-duty 3D print (PETG/ASA)
- Wheels: Custom rubber-tyred hubs or repurposed RC wheels

## CAD Reference

Place exported CAD files (`.step`, `.f3d`, `.sldprt`) in this directory.

## Interface with Other Teams

- **→ Electrical:** Wheel motor mounting hole pattern, motor shaft spec (for motor driver selection)
- **→ Software:** URDF file must be placed in `simulation/urdf/chassis/` before simulation can proceed
- **→ Electrical:** Encoder cable routing path must be agreed before chassis fabrication
