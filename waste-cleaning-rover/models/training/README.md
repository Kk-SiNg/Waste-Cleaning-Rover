# Model Training

**Owner:** Software Team

Setup: make download-data (TACO base dataset)
Annotate custom images with LabelMe, convert to YOLO format.

Train: make train
Export TensorRT (on Jetson): make export-trt

Weights (gitignored) stored in models/weights/