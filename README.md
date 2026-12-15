# DrishtiNav-iQOO-Builders-Cup-2026

# DrishtiNav 🧭👁️
**Zero-Cloud, Sub-50ms 3D Spatial Audio & Vision Co-Pilot Built for the iQOO 16**

> **Track:** Open Innovation | **Event:** iQOO Builders Cup – India Edition 2026  
> **Core Stack:** Kotlin · Jetpack Compose · C++20 (NDK/Oboe) · LiteRT (Qualcomm QNN NPU Delegate) · `llama.cpp` (SmolVLM-2B INT4) · Whisper.cpp

---

## 1. The Problem
India is home to **12+ million blind and 50+ million visually impaired citizens**—the largest population globally. Existing mobile assistive apps fail on real Indian streets due to three critical bottlenecks:
1. **Fatal Cloud Latency:** Uploading camera frames to cloud VLMs introduces **1.5–4 seconds of round-trip delay**—far too slow when a user walking at 1.2 m/s approaches an uncovered drain, parked scooter on a footpath, or silent electric vehicle.
2. **Connectivity Dropouts:** Dense markets, subways, basements, and rural roads suffer from erratic cellular coverage.
3. **Cognitive Overload:** Slow text-to-speech descriptions (*"There is an obstacle ahead"*) cannot convey real-time **3D distance, azimuth angle, or closing velocity**.

External LiDAR canes and smart glasses cost ₹40,000–₹2,50,000 and require carrying and charging separate hardware.

---

## 2. Our Solution: DrishtiNav
**DrishtiNav** transforms the **iQOO 16** into an **autonomous, zero-cloud spatial perception engine**—requiring zero external hardware.

Running entirely on-device via the **Snapdragon 8 Elite Extreme Gen 6 Hexagon NPU**, **5GHz Oryon CPU**, **Triple 50MP Camera System**, and **100Hz IMU sensors**, DrishtiNav fuses monocular depth estimation, Indian street-hazard object tracking, and step-stabilized odometry at **35–60 FPS**, translating 3D obstacle geometry into intuitive **binaural 3D spatial audio pings** and **X-axis linear haptic alerts**—paired with an on-demand **local Vision-Language Model (VLM)** for offline Hindi/English scene Q&A and distant signboard reading.

---

## 3. Why iQOO 16 Hardware Is Essential (Mobile Relevance)
| iQOO 16 Hardware Capability | How DrishtiNav Exploits It |
| :--- | :--- |
| **Hexagon NPU + 5GHz CPU** | Concurrent INT8 inference for `DepthAnything-V2` + `YOLOv11-Nano` (<35ms total latency) alongside 4-bit `SmolVLM-2B` scene reasoning with zero cloud calls. |
| **Triple 50MP Camera System** | **Ultra-Wide lens** provides 110° peripheral hazard coverage; **3x Periscope Telephoto lens** auto-zooms to read distant bus numbers and street signs up to 30m away. |
| **100Hz Accelerometer & Gyroscope** | Filters walking body-sway to keep 3D spatial audio beacons anchored in world space; powers **IMU-Gated FPS Scaling** (drops NPU load when stationary to save battery). |
| **Stereo Speakers + C++ Oboe DSP** | Renders real-time HRTF spatial earcons: **stereo pan = azimuth angle**, **pitch = distance**, **pulse rate = closing velocity**. |
| **X-Axis Linear Haptic Motor** | Distinct tactile warning primitives (gentle directional tap vs. urgent double-pulse stop alert) for noisy street environments. |
| **6.85" 2K 165Hz AMOLED** | Renders real-time Depth Heatmap + 3D Bounding Box telemetry HUD for sighted guardians/judges, and switches to pure OLED-black mode during daily blind use. |

---

## 4. System Architecture

```text
[ iQOO 16 Hardware Layer ]
 ├── CameraX (Ultra-Wide 60FPS + 3x Telephoto) ──► Zero-Copy YUV Buffer
 │      ├──► [Hexagon NPU: DepthAnything-V2 INT8] ──► Dense Depth Map (Z) ──┐
 │      ├──► [Hexagon NPU: YOLOv11 Hazard INT8] ───► 2D Boxes + Labels ────┼──► [5GHz CPU: 3D Spatial Fusion & Kalman TTC]
 │      └──► [Hexagon NPU: SmolVLM-2B INT4] ───────► On-Demand Scene/OCR ──┘              │
 ├── IMU (100Hz Accel + Gyro) ─────────────────────► Step & Yaw Stabilizer ───────────────┤
 └── Mic (Whisper.cpp INT8) ───────────────────────► Voice Intent Trigger ────────────────┘
                                                                                          ▼
                                                                           [Multimodal Feedback Engine]
                                                                    ┌─────────────────────┼─────────────────────┐
                                                                    ▼                     ▼                     ▼
                                                          C++ Oboe 3D Audio      X-Axis Haptic Pulse   165Hz Judge HUD
