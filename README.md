# Perceiving Vehicle Deceleration in Virtual Reality

**A virtual reality research platform for investigating human perception of vehicle motion.**

Developed using Unity and C# at the University of Iowa.

![Unity](https://img.shields.io/badge/Unity-2021.3-000000?style=flat-square&logo=unity)
![C#](https://img.shields.io/badge/C%23-Programming-512BD4?style=flat-square)
![Virtual Reality](https://img.shields.io/badge/Virtual%20Reality-XR-355C7D?style=flat-square)
![Research Software](https://img.shields.io/badge/Research-Software-355C7D?style=flat-square)

## Overview

How do pedestrians determine whether an approaching vehicle 
is slowing down?

This project investigates how humans perceive changes in
vehicle motion using controlled virtual reality experiments.
The platform simulates approaching vehicles under different
motion and environmental conditions, allowing researchers
to examine how visual information influences the detection
of vehicle deceleration.

Developed in Unity, the system integrates vehicle motion
simulation, experimental trial management, VR interaction,
and behavioral and optical data collection within a
controlled experimental environment.

The project brings together computer science, perceptual
psychology, and human factors research to study the
perception of motion in pedestrian-vehicle interactions.

## Simulation Preview

The experimental platform includes three virtual
environments designed to provide different sources of
visual information.

### Air

An isolated vehicle presented without a surrounding
ground surface or environmental reference.

<div align="center">
   <h3>Condition: Air | V = 13.04 m/s | D = -3.4 m/s^2 </h3>
  <img src="./Images/AIR.gif" alt="Condition:AIR" />
</div>

### Ground

A vehicle approaching across a ground surface with a
visible horizon, providing additional spatial references.

<div align="center">
   <h3>Condition: Ground | V = 15.17 m/s | D = 0 m/s^2 </h3>
  <img src="./Images/GROUND.gif" alt="Condition:GROUND" />
</div>

### Road

A road environment containing contextual visual
information associated with real-world traffic scenarios.

<div align="center">
   <h3>Condition: Road | V = 17.46 m/s | D = -6.1 m/s^2 </h3>
  <img src="./Images/ROAD.gif" alt="Condition:ROAD" />
</div>

## Technical Features

- **Vehicle Motion Simulation**  
  Controlled vehicle trajectories with different initial
  velocities, deceleration rates, and stopping distances.

- **Virtual Environment Development**  
  Multiple immersive environments designed to manipulate
  the availability of visual information.

- **Experimental Trial Management**  
  Randomized presentation of constant-velocity and
  decelerating vehicle trajectories.

- **VR Interaction**  
  Controller-based participant responses for recording
  the detection of changes in vehicle motion.

- **Behavioral Data Collection**  
  Recording of participant responses, response times, and
  trial conditions.

- **Haptic Feedback**  
  Controller-based haptic feedback using the Meta XR
  Haptics SDK, providing tactile confirmation when
  participants press the trigger button to register
  a response.
  
## Experimental Design

Participants observe an approaching vehicle through a
virtual reality headset and respond when they perceive
the vehicle beginning to slow down.

The experiment manipulates several properties of vehicle
motion and visual context.

| Variable | Conditions |
| --- | --- |
| Visual environment | Air, Ground, Road |
| Deceleration magnitude | 1.4, 3.4, 4.6, 6.1 m/s² |
| Deceleration distance | 25 m, 40 m |
| Vehicle motion | Constant velocity, deceleration |

## System Workflow

```mermaid
flowchart TD
    A[Experimental Configuration] --> B[Trial Management]
    B --> C[Vehicle Motion Simulation]
    B --> D[Virtual Environment]
    C --> E[VR Presentation]
    D --> E
    E --> F[Participant Response]
    C --> G[Optical Variable Computation]
    F --> H[Data Collection]
    G --> H
    H --> I[Behavioral and Perceptual Analysis]
```

The platform controls the experimental conditions,
presents vehicle trajectories, records participant
responses, and computes optical variables for subsequent
analysis.

## Getting Started

### Prerequisites

- Unity Hub
- Unity Editor 2021.3.26f1
- Meta Quest 3 or compatible VR headset
- Meta XR Haptics SDK
- Required Unity and XR packages

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ImanNoferesti/Deceleration_Study_VR.git
   ```

2. Open Unity Hub.

3. Add the `Deceleration` directory as an existing
   Unity project.

4. Open the project using the required Unity Editor
   version and allow Unity to resolve its dependencies.

### Installing the Meta XR Haptics SDK

The experimental platform uses the Meta XR Haptics SDK
to provide tactile feedback when participants press
the controller trigger to register a response.

The required package is included in the repository
and must be imported into the Unity project.

1. In Unity, navigate to **Window > Package Manager**.
2. Click the **+** button in the upper-left corner.
3. Select **Add package from disk...**
4. Navigate to the following file:

   ```text
   com.meta.xr.sdk.haptics/package.json
   ```

5. Select `package.json` and open it.
6. Wait for Unity to install the package and resolve
   its dependencies.

**Important:** Keep the `com.meta.xr.sdk.haptics`
directory in its original location to preserve the
local package reference.

### Running the Experiment

1. Connect and configure your VR headset.
2. Open the appropriate experimental scene in Unity.
3. Enter Play Mode.
4. Verify that the headset display, controller tracking,
   trigger input, and haptic feedback are functioning
   correctly before conducting an experimental session.

## Research Applications

This platform provides an experimental framework for
investigating questions related to:

- Human perception and decision-making
- Pedestrian-vehicle interaction
- Vehicle motion and yielding behavior
- Human factors and transportation safety
- Human interaction with automated vehicles
- Virtual reality as a behavioral research tool

## Research Status

This repository contains software developed as part of
ongoing research on human perception of vehicle
deceleration at the University of Iowa.

Publication information will be added when the associated
manuscript becomes available.

## Developer

**Iman Noferesti**  
Computer Science PhD Researcher  
University of Iowa

[Personal Website](https://imannoferesti.com) ·
