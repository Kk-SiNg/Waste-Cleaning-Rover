# Obstacle Avoidance - Layered Safety

**Owner:** Software Team

Layer 1 (proactive): YOLO person detection > Nav2 costmap inflation > TEB replanning
Layer 2 (reactive): Nav2 TEB treats all obstacles as cost field, replans at 10Hz
Layer 3 (hardware fallback): ESP32 ultrasonic ring < 25cm > STM32 cuts motor rail