# Waste Detection — YOLOv8s Node

**Owner:** Software Team — Perception  
**Status:**  Not started

--- ## Overview

ROS 2 package that runs the YOLOv8s waste detection model on the ZED 2 camera feed and publishes detected waste object locations with class labels.

## Detection Pipeline

```
ZED 2 RGB stream
      ↓
  YOLOv8s inference (TensorRT, Jetson Orin NX GPU)
      ↓
  3-class detection: Plastic | Metal | Other
      ↓
  Depth lookup from ZED 2 (object → 3D position in map frame)
      ↓
  /waste_detections topic  →  Navigation (go-to-waste behaviour)
                           →  Manipulation (arm pick trigger)
```

## Model Details

| Parameter | Value |
|---|---|
| Architecture | YOLOv8s |
| Input size | 640×640 |
| Classes | 3: `plastic`, `metal`, `other` |
| Base training data | TACO dataset + OpenLitterMap |
| Domain adaptation | Custom outdoor litter images (Indian urban environments) |
| Inference backend | TensorRT `.engine` (Jetson) / ONNX (development) |
| Target FPS | ≥ 15 FPS on Jetson Orin NX | ## ROS 2 Interface

### Subscribed Topics
| Topic | Type | Description |
|---|---|---|
| `/zed2/zed_node/rgb/image_rect_color` | `sensor_msgs/Image` | RGB camera feed |
| `/zed2/zed_node/depth/depth_registered` | `sensor_msgs/Image` | Depth aligned to RGB | ### Published Topics
| Topic | Type | Description |
|---|---|---|
| `/waste_detections` | `vision_msgs/Detection3DArray` | 3D bounding boxes + class + confidence |
| `/waste_detections/image` | `sensor_msgs/Image` | Annotated debug image | ## Config

See `config/yolo/inference_params.yaml`:
```yaml
model_path: models/weights/best.engine
confidence_threshold: 0.45
nms_threshold: 0.4
input_size: [640, 640]
classes: [plastic, metal, other]
device: cuda:0
```

## Training

See `models/training/` for training scripts and dataset config. Run:
```bash
make train
```

## Dataset Sources

- [TACO](http://tacodataset.org/) — Trash Annotations in Context
- [OpenLitterMap](https://openlittermap.com/) — Geotagged litter dataset
- Custom collection: urban outdoor images (parks, roadsides, campuses)

## Files

```
src/perception/waste_detection/
├── waste_detection/
│   ├── __init__.py
│   ├── detector_node.py        # Main ROS 2 node
│   ├── yolo_inference.py       # TensorRT/ONNX inference wrapper
│   └── depth_projector.py      # 2D bbox → 3D position using ZED depth
├── launch/
│   └── detection.launch.py
├── config/                     # (symlink to config/yolo/)
├── package.xml
├── setup.py
└── README.md (this file)
```
