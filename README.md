# Autonomous Tracked Robotic System for Citrus Tree Pruning

`Systems Engineering` `Robotics` `Structural Analysis` `Drivetrain Sizing` `QFD` `Pugh Matrix`

## Overview
Designed a conceptual autonomous agricultural robot for pruning citrus orchards, addressing manual labor fatigue and operational efficiency. Applied systematic engineering design methodologies—including customer personas, QFD/engineering requirements, and Pugh concept selection matrices—to develop a tracked mobile platform equipped with a telescopic robotic arm, a rotary electric saw, an Intel RealSense D455 depth camera for computer vision branch detection, and an integrated waste-collection ramp. Conducted 3D center-of-mass stability analysis, structural bending stress calculations (6061-T6 Aluminum arm), bolted joint shear analysis, and drivetrain power sizing (5 kW BLDC motor).

## Key Engineering Specifications & Analysis
| Parameter / Subsystem | Value / Design Choice | Engineering Notes |
| :--- | :--- | :--- |
| **Target Branch Capacity** | Up to Ø 40 mm, height up to 4.0 m | Cutting rate: ≥ 25 trees/hour |
| **Mobility & Drivetrain** | Rubber-tracked chassis, 5 kW BLDC motor | Sized for 800 kg load at max 15 km/h on agricultural terrain |
| **Vision & Sensing** | Intel RealSense D455 Depth Camera | 3D branch mapping and target identification |
| **3D Center of Mass** | $(X, Y, Z) = (1.00, 0.51, 0.52)\text{ m}$ | Low CoM ensures stability during full arm extension |
| **Arm Bending Stress** | 12.66 MPa (Allowable: 184 MPa) | 6061-T6 Aluminum hollow boom ($FS = 1.5$) |
| **Gripper Jaw Stress** | 0.23 MPa (Allowable: 276 MPa) | 6061-T6 Aluminum rectangular hollow profile |

## Repository Contents
* `פרויקט תכן הנדסי מתקדם-גיזום עצים.pdf` – Complete systems & mechanical design report including market research, personas, Pugh selection matrix, CAD sketches, and structural/power calculations
