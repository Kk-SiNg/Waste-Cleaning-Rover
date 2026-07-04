# ESP32 — Telemetry & Wireless Diagnostics

**Owner:** Electrical Team  
**Status:**  Not started

---

## Role

The ESP32 handles **non-real-time telemetry and wireless diagnostics**. It publishes system health data to the Jetson via micro-ROS over serial (or MQTT over WiFi) and polls the ultrasonic safety ring.

## Responsibilities

| Task | Detail |
|---|---|
| Battery voltage monitoring | Resistor divider → ADC → `/battery_status` |
| Ultrasonic ring polling | 4–6× HC-SR04 → `/ultrasonic/distances` |
| Wireless diagnostics | WiFi AP or client → live status dashboard |
| Temperature monitoring | CPU/motor driver temp sensors |
| Low-battery alert | Hardware buzzer at < 15% |

---

## micro-ROS / MQTT Interface

### Published Topics

| Topic | Type | Description |
|---|---|---|
| `/battery_status` | `sensor_msgs/BatteryState` | LiPo voltage, percentage, current |
| `/ultrasonic/distances` | `sensor_msgs/Range` (×N) | Distance readings from safety ring |
| `/diagnostics/temperature` | `diagnostic_msgs/DiagnosticArray` | System temperatures |

## Hardware Setup

- **Board:** ESP32-WROOM-32 or ESP32-S3
- **Toolchain:** ESP-IDF or Arduino framework with micro-ROS
- **Connection to Jetson:** USB Serial (micro-ROS) or WiFi (MQTT → ROS 2 bridge)
- **Ultrasonic sensors:** HC-SR04 ×4–6 around rover perimeter (front, sides, rear)

## Ultrasonic Safety Ring

```text
      [US_FRONT_L] [US_FRONT_R]
             ↓         ↓
[US_LEFT]←  [   ROVER   ] →  [US_RIGHT]
                  ↑
              [US_REAR]
```

- If any sensor reads < 25cm → publish `/e_stop: True` → STM32 cuts motor rail
- Threshold is configurable via `config/hardware/ultrasonic_params.yaml`

## Firmware Structure

```text
hardware/embedded/esp32/
├── main/
│   ├── main.c                  # ESP-IDF app_main
│   ├── battery_monitor.c/.h    # ADC + LiPo cell voltage
│   ├── ultrasonic.c/.h         # HC-SR04 trigger/echo
│   └── wifi_diag.c/.h          # WiFi + MQTT/HTTP dashboard
├── CMakeLists.txt
├── sdkconfig
└── README.md (this file)
```

## Getting Started

1. Install ESP-IDF: <https://docs.espressif.com/projects/esp-idf/en/latest/>
2. Configure WiFi credentials in `main/wifi_diag.c`
3. Flash: `idf.py build flash monitor`
