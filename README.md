# ML-Based Fall Detection System (Arduino Uno + MPU6050)

A lightweight, wearable fall-detection system built using an **Arduino Uno**, an **MPU6050** (accelerometer + gyroscope), and a **Logistic Regression** machine learning model. 

Traditional threshold-based fall detectors frequently trigger false alarms during normal activities like bending, sitting, or walking. This project replaces fixed thresholds with a lightweight ML model trained in Python that runs directly on the Arduino Uno's limited memory (2 KB RAM, 32 KB Flash) using only mathematical weights and bias.

---

## Features
- **Accurate Fall Detection:** Uses 6-axis motion data (acceleration and angular velocity) over a 2-second sliding window (~160 samples at ~80–85 Hz).
- **Low False Alarms:** Trained to distinguish real falls from everyday movements (walking, sitting, bending).
- **Edge ML Deployment:** Runs Logistic Regression directly on Arduino Uno with **>90% accuracy** on the Walker Fall Detection dataset—no internet or heavy hardware required.
- **Audio & Visual Alerts:** Triggers a passive buzzer and LED indicator via an NPN transistor circuit when fall probability exceeds the threshold.

---

## Hardware Components
| Component | Role |
| :--- | :--- |
| **Arduino Uno** | Main microcontroller; reads sensor data, computes 10 features, and runs the ML equation. |
| **MPU6050 Sensor** | Measures 3-axis acceleration (`ax, ay, az`) and 3-axis angular velocity (`gx, gy, gz`) via I²C. |
| **Passive Buzzer** | Produces an audible alarm using `tone()` when a fall is detected. |
| **NPN Transistor (BC547 / CTBC 548B / 2N2222)** | Acts as a switch to safely drive the buzzer from the Arduino pin. |
| **Red LED** | Visual indicator that lights up alongside the buzzer. |
| **Resistors (1 kΩ & 160 Ω)** | `1 kΩ` limits base current to the transistor; `160 Ω` protects the LED from excess current. |
| **Jumper Wires & USB Cable** | Connections, power supply, and code uploading. |

---

## Circuit Connections

### MPU6050 → Arduino Uno (I²C)
| MPU6050 Pin | Arduino Uno Pin | Purpose |
| :--- | :--- | :--- |
| `VCC` | `5V` | Power supply |
| `GND` | `GND` | Common ground |
| `SDA` | `A4` | I²C Serial Data |
| `SCL` | `A5` | I²C Serial Clock |

### Buzzer & LED → Arduino Uno
| Component | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **Buzzer Control Signal** | `Digital Pin 13` | Connected to NPN transistor Base via `1 kΩ` resistor |
| **LED Indicator** | `Digital Pin 13` | Connected via `160 Ω` current-limiting resistor |
| **Negative (`-`)** | `GND` | Common ground via transistor Emitter |

---

## How It Works
```text
MPU6050 (ax, ay, az, gx, gy, gz)
        ↓
Windowing (N = 160 samples, ~2 seconds)
        ↓
Feature Extraction (10 features)
        ↓
Standardization (mean / scale from Python StandardScaler)
        ↓
Logistic Regression (Weights × Features + Bias → Sigmoid)
        ↓
Probability > Threshold (0.8)?
   ├── YES → Trigger Buzzer (Pin 13, 1000 Hz) + LED
   └── NO  → Continue Monitoring
