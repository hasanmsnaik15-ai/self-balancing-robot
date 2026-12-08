
# Self-Balancing Robot Using ESP32 and PID Control

## Project Overview

A two-wheeled self-balancing robot developed using the inverted pendulum principle.

The robot uses an ESP32 microcontroller and an MPU6050 sensor to estimate its tilt angle. A PID controller processes the sensor data and adjusts two geared DC motors to maintain an upright position.

## Technologies Used

- ESP32 Microcontroller
- MPU6050 Accelerometer and Gyroscope
- L298N Motor Driver
- Geared DC Motors
- C++ (Arduino Framework)
- PID Control
- Complementary Filter

## How It Works

1. MPU6050 measures acceleration and angular velocity.
2. ESP32 processes sensor readings.
3. Complementary filter estimates the tilt angle.
4. PID controller calculates the required correction.
5. Motor driver adjusts wheel speed and direction.
6. The feedback loop continuously corrects the robot's tilt.

## Control Parameters

| Parameter | Value |
|---|---:|
| Target Angle | 9° |
| Kp | 7.0 |
| Ki | 0.05 |
| Kd | 0.9 |
| Control Frequency | 200 Hz |
| Maximum PWM | 120 |

## Safety Features

- Automatic motor arming.
- Tilt-based motor shutdown.
- Sensor failure detection.
- Motor shutdown when the robot falls.

## Project Cost

Total estimated expenditure: ₹6,000.

## Future Improvements

- Kalman or Madgwick filtering.
- Wheel encoder integration.
- Bluetooth and Wi-Fi control.
- Remote PID tuning interface.
- More efficient motor driver.

## Project Team

Team project developed by six members.

## Documentation

Detailed project report, hardware connections, firmware and bill of materials will be added to this repository.

---

**Project Domain:** Robotics | Embedded Systems | Control Engineering
