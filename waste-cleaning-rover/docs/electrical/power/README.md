# Power System

**Owner:** Electrical Team  
**Status:**  Design phase

---

## Battery Specification

| Parameter | Value |
|---|---|
| Chemistry | LiPo (Lithium Polymer) |
| Cell configuration | 6S (6 cells in series) |
| Nominal voltage | 22.2V |
| Capacity | 10,000–15,000mAh |
| Discharge rate | ≥ 20C continuous |
| Connector | XT90 (main) + XT30 (balance) |
| Estimated runtime | 33–60 minutes at average load |

---

## Power Distribution Board (PDB)

The PDB takes the raw 22.2V LiPo and provides regulated rails:

| Rail | Voltage | Consumers |
|---|---|---|
| Rail 1 | 19V (regulated) | Jetson Orin NX (barrel jack / USB-C PD) |
| Rail 2 | 12V (regulated) | Wheel motor drivers, conveyor belt motor |
| Rail 3 | 7.4V (regulated) | Arm servos (J0, J1 — high torque) |
| Rail 4 | 5V (regulated) | Arm servos (J2, J3), sensors, STM32F4 |
| Rail 5 | 3.3V (regulated) | ESP32, ultrasonic sensors, IMU |

**Critical:** Motor and compute rails MUST be electrically isolated (separate regulators or DC-DC converters). Motor current spikes can crash the Jetson if shared.

---

## Battery Monitoring

- ESP32 reads LiPo cell voltage via resistor divider network
- Publishes `/battery_status` (ROS 2 topic, `sensor_msgs/BatteryState`)
- Software triggers return-to-base behaviour below 20% capacity
- Hardware buzzer alert below 15% (independent of software)

## Low Battery Return-to-Base

Implemented in Nav2 behaviour tree — see `config/nav2/`.

## Safety

- LiPo main fuse: 80A blade fuse on positive rail
- Per-rail fuses on PDB outputs
- Emergency stop relay: STM32F4 GPIO → cuts motor rail only (Jetson stays alive)
- LiPo storage voltage: 3.8V/cell. Never discharge below 3.3V/cell.

## Files in this directory

- `pdb_schematic.pdf` — KiCad schematic export
- `bom_power.csv` — Bill of materials for power system
- `wiring_harness.md` — Connector and cable gauge guide
