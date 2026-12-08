# 📷 Arjuna Demo Workspace: OAK-D Lite + ROS 2

A ROS 2 workspace that connects the **OAK-D Lite** depth camera on the **ARJUNA** robot to ROS. It streams RGB and stereo-depth frames from the camera into ROS 2 topics. ARJUNA's person-following model uses these camera frames, together with LiDAR data.

![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![DepthAI](https://img.shields.io/badge/DepthAI-OAK--D_Lite-6C2DC7?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/YOLOv8n-ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## What's inside

| Path | What it does |
|---|---|
| `demo_camera/demo_camera/publisher_node.py` | Starts a DepthAI pipeline (1080p color sensor → 640×480 preview, 30 FPS, stereo depth with sub-pixel accuracy) and publishes to `/camera/image_raw` (`bgr8`) and `/camera/depth/image_raw` (`16UC1`) |
| `demo_camera/demo_camera/subscriber_node.py` | Subscribes to `/camera/image_raw` and logs information about each frame |
| `demo_camera/launch/demo.launch.py` | Starts both nodes and a static TF from `base_link` to `camera_optical_frame` for RViz |
| `demo_camera/scripts/detect_sensor.py` | Checks whether an OAK-D device is connected |
| `yolov8n.onnx` | YOLOv8n detector in ONNX format, used for detection on the robot |

## Quick start

```bash
pip install depthai opencv-python
colcon build --packages-select demo_camera
source install/setup.bash
ros2 launch demo_camera demo.launch.py
```

Check that the camera is connected first:

```bash
python3 demo_camera/scripts/detect_sensor.py
```

📖 Package details: [`demo_camera/README.md`](demo_camera/README.md)

## Related
- [Arjuna-SIMULATOR](https://github.com/SairajBhise2005/Arjuna-SIMULATOR): Gazebo simulator for the same robot

---
Built by [Sairaj Bhise](https://github.com/SairajBhise2005) · [LinkedIn](https://www.linkedin.com/in/sairaj-bhise/)
