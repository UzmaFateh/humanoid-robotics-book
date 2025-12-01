---
title: "Sensors and Actuators"
id: "sensors-actuators"
sidebar_label: "Sensors & Actuators"
---

# Sensors and Actuators

## Introduction
Sensors and actuators are the fundamental components that enable humanoid robots to perceive their environment and interact with it. Sensors provide robots with information about the world, much like human senses, while actuators allow robots to move and manipulate objects, mimicking human muscles and joints. This chapter delves into the various types of sensors and actuators crucial for humanoid robotics.

## Sensors
Sensors are devices that detect and respond to physical input from the environment. In humanoid robots, a wide array of sensors is used to gather diverse information.

### Vision Sensors
Vision sensors, primarily cameras, allow robots to "see." They are essential for navigation, object recognition, facial recognition, and understanding human gestures.
- **Types:** Monocular cameras, stereo cameras, depth cameras (e.g., LiDAR, time-of-flight).
- **Examples in Humanoid Robots:** Used for mapping environments, detecting obstacles, and interacting with users (e.g., recognizing faces).

### Force and Torque Sensors
These sensors measure forces and torques exerted by or on the robot. They are crucial for stable manipulation, safe interaction with humans, and maintaining balance.
- **Types:** Strain gauges, load cells, multi-axis force/torque sensors.
- **Examples in Humanoid Robots:** Integrated into robot wrists for grasping objects, in feet for balance control, and in joints for compliant motion.

### Tactile Sensors
Tactile sensors provide robots with a sense of touch, allowing them to detect contact, pressure, and texture. This is vital for delicate manipulation and human-robot physical interaction.
- **Types:** Resistive, capacitive, piezoresistive, optical sensors.
- **Examples in Humanoid Robots:** Covering fingertips or entire hand surfaces to improve grip and sensitivity.

### Proprioceptive Sensors
Proprioceptive sensors provide information about the robot's own state, such as joint angles, motor speeds, and body orientation. This internal feedback is critical for precise control and movement.
- **Types:** Encoders (for joint position/velocity), accelerometers, gyroscopes, inclinometers.
- **Examples in Humanoid Robots:** Joint encoders for precise limb positioning, IMUs (Inertial Measurement Units) in the torso and head for orientation and balance.

### Other Important Sensors
- **Proximity Sensors:** Detect the presence of objects without physical contact (e.g., ultrasonic, infrared).
- **Audio Sensors:** Microphones for speech recognition and sound localization.
- **Temperature Sensors:** For monitoring internal component health or environmental conditions.

## Actuators
Actuators are components that convert energy into mechanical motion, enabling the robot to move its limbs, hands, and other parts.

### Electric Motors
Electric motors are the most common type of actuator in humanoid robots due to their precision, efficiency, and ease of control.
- **Types:** DC motors, servo motors, stepper motors, brushless DC motors (BLDC).
- **Examples in Humanoid Robots:** Used in almost every joint (shoulders, elbows, knees, ankles) to provide controlled movement. High-torque motors are used for powerful movements, while smaller, precise motors are used for delicate hand manipulation.

### Hydraulic and Pneumatic Actuators
These actuators use pressurized fluids (hydraulic) or gases (pneumatic) to generate powerful forces. They are typically used in robots requiring high strength and speed, though less common in smaller humanoids due to complexity and weight.
- **Types:** Hydraulic cylinders, pneumatic cylinders.
- **Examples in Humanoid Robots:** Often found in heavy-duty or industrial humanoids, or research platforms where high power-to-weight ratio is critical.

### Compliant Actuators
Compliant actuators incorporate elastic elements to provide flexibility and shock absorption, making interactions safer and more natural. This is particularly important for human-robot collaboration.
- **Types:** Series Elastic Actuators (SEAs), Variable Stiffness Actuators (VSAs).
- **Examples in Humanoid Robots:** Used in joints that might encounter impacts or need to share physical space with humans, allowing for graceful and forgiving movements.

## Examples of Sensors and Actuators in Humanoid Robots

| Robot | Key Sensors                                  | Key Actuators                                        |
|-------|----------------------------------------------|------------------------------------------------------|
| ASIMO | Cameras, force sensors (feet), encoders, IMUs | Electric servo motors (all joints)                   |
| Atlas | LiDAR, stereo cameras, force sensors, IMUs   | Hydraulic actuators (for high power and dynamic motion)|
| Pepper| 3D cameras, sonar sensors, tactile sensors   | Electric motors, some compliant joints               |

## Diagram Placeholders

### Sensor System Diagram
![Sensor System Diagram](images/sensor_system_diagram.png "Conceptual diagram of a humanoid robot's sensor system.")

### Actuator Mechanism Diagram
![Actuator Mechanism Diagram](images/actuator_mechanism_diagram.png "Conceptual diagram of a humanoid robot joint with an electric motor actuator.")

## References

- [Reference 1: Robotics Handbook](https://example.com/robotics-handbook)
- [Reference 2: Sensor Technologies](https://example.com/sensor-technologies)
- [Reference 3: Actuator Design Principles](https://example.com/actuator-design)
