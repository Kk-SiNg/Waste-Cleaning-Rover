# Material Classifier

**Owner:** Software Team

Disambiguates waste class using IR reflectance + load cell when YOLO confidence is low.

Logic: if YOLO conf > 0.7 use YOLO, else use sensor fusion (IR for metal, weight for glass, default plastic)