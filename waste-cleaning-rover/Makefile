# Waste Cleaning Rover — Makefile
# Usage: make <target> .PHONY: help build clean sim launch train test lint setup

SHELL := /bin/bash
ROS_WS := $(shell pwd)
COLCON_FLAGS := --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

help: ## Show this help message
	@echo "Waste Cleaning Rover — Available targets:"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-18s\033[0m %s\n", $$1, $$2}'

# ── ROS 2 ─────────────────────────────────────────────────────

build: ## Build all ROS 2 packages
	@echo "Building ROS 2 workspace..."
	source /opt/ros/humble/setup.bash && \
	colcon build $(COLCON_FLAGS)

build-perception: ## Build perception packages only
	source /opt/ros/humble/setup.bash && \
	colcon build $(COLCON_FLAGS) --packages-select waste_detection material_classifier aruco_handler

build-nav: ## Build navigation packages only
	source /opt/ros/humble/setup.bash && \
	colcon build $(COLCON_FLAGS) --packages-select slam path_planning obstacle_avoidance

clean: ## Remove build artifacts
	rm -rf build/ install/ log/
	@echo "Build artifacts removed."

# ── Simulation ────────────────────────────────────────────────

sim: ## Launch full robot in Gazebo Ignition Fortress
	source /opt/ros/humble/setup.bash && \
	source install/setup.bash && \
	ros2 launch simulation gazebo_bringup.launch.py

sim-nav: ## Launch simulation with Nav2 + SLAM
	source /opt/ros/humble/setup.bash && \
	source install/setup.bash && \
	ros2 launch simulation nav_sim.launch.py

pybullet-arm: ## Run arm IK prototyping in PyBullet
	python3 simulation/pybullet/arm_ik_proto.py

# ── Hardware Launch ───────────────────────────────────────────

launch: ## Launch full stack on real hardware (Jetson)
	source /opt/ros/humble/setup.bash && \
	source install/setup.bash && \
	ros2 launch src/control/motor_interface/launch/bringup.launch.py

launch-perception: ## Launch perception stack only
	source /opt/ros/humble/setup.bash && \
	source install/setup.bash && \
	ros2 launch src/perception/waste_detection/launch/detection.launch.py

# ── ML / Training ─────────────────────────────────────────────

train: ## Train YOLOv8s waste detection model
	python3 scripts/data/train_yolo.py \
		--data config/yolo/waste_dataset.yaml \
		--model yolov8s.pt \
		--epochs 100 \
		--imgsz 640

export-trt: ## Export trained model to TensorRT engine (run on Jetson)
	python3 scripts/deploy/export_tensorrt.py \
		--weights models/weights/best.pt \
		--output models/weights/best.engine

download-data: ## Download TACO dataset base
	python3 scripts/data/download_taco.py

# ── Testing ───────────────────────────────────────────────────

test: ## Run all tests (unit + integration)
	source /opt/ros/humble/setup.bash && \
	colcon test && colcon test-result --verbose

test-unit: ## Run unit tests only
	pytest tests/unit/ -v --cov=src

test-integration: ## Run integration tests in simulation
	pytest tests/integration/ -v

# ── Code Quality ──────────────────────────────────────────────

lint: ## Run linters (ruff + black check)
	ruff check src/ scripts/ simulation/pybullet/
	black --check src/ scripts/ simulation/pybullet/

format: ## Auto-format Python code
	black src/ scripts/ simulation/pybullet/
	isort src/ scripts/ simulation/pybullet/

# ── Setup ─────────────────────────────────────────────────────

setup: ## Install Python dependencies and pre-commit hooks
	pip install -r requirements.txt
	pre-commit install
	@echo "Setup complete. Source ROS 2: source /opt/ros/humble/setup.bash"

setup-jetson: ## Install Jetson-specific packages (run on Jetson only)
	bash scripts/setup/jetson_setup.sh
