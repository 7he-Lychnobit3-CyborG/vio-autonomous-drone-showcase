# GPS-Denied Autonomous RTL Fail-Safe

**VIO · LiDAR · Terrain-Memory Corridor Retrace** — an interactive 3D simulation of a drone that flies itself home when GPS and the radio link are jammed.

**Live demo:** https://vioautonomousdrone.vercel.app

![Simulation running: a full mission from take-off to jammed zone to autonomous retrace and landing](vio-simulation-demo.gif)

*Animated capture of a full simulated mission (5x speed). Everything shown is a simulation.*

## About the project

A normal return-to-launch (RTL) depends on GPS. When GPS and the control link are jammed or spoofed, the drone has nothing to navigate by and either drifts, crashes or flies away. This project demonstrates a fail-safe that does not need either signal.

The operator flies the drone manually from Home to point A to point B. While flying, the drone continuously logs its path and builds a map of the terrain around it. If the jammers take away GPS and the RC link, the drone switches to visual-inertial odometry (VIO), follows the path it logged, and brings itself back to the launch point and lands.

## How it works

• **Passive map and log:** during normal flight the drone records its path every second and builds a 3D voxel map of the surroundings.<br>
• **Fail-safe trigger:** loss of GPS and/or the RC link starts the recovery sequence.<br>
• **Immediate position hold:** the drone stops and holds its position while the navigation source switches over.<br>
• **Corridor retrace:** VIO and LiDAR localise the drone against the logged corridor and it flies the recorded route back toward Home.<br>
• **Terminal hold and precision landing:** the drone matches the Home keyframe and lands on the launch marker.<br>
• **Dual-link hand-off:** if either link comes back, control returns to the operator.

## What you can try in the simulation

• **Scenarios:** jammer zone on the route, GPS-only jamming, RC-only jamming, multi-jammer routes, GPS spoof with instant takeover, and more.<br>
• **Sensor option:** switch the sensor suite used for navigation.<br>
• **Environment:** day, night and fog.<br>
• **Wind:** speed, direction, gusts and wind streaks.<br>
• **Jammer:** pick which links are jammed, set the zone radius, and choose whether to hand off when links return.<br>
• **Live controls:** pause, force the jammers on or off, GPS spoof, override, resume outbound, reset and change simulation speed.<br>
• **Camera views:** orbit, chase, top and first-person view, with toggles for the corridor, sensor field of view, voxel map, follow-drone and RF / GPS links.<br>
• **Safeguard state panel:** live status of GPS fix, RC link, VIO and LiDAR confidence, breadcrumbs, logged distance, altitude, speed, wind and retrace progress, plus a recovery sequence and an event log.<br>
• **Mission timeline:** the whole corridor Home → A → B with the jammed segments marked.

## Screenshots

### Scenario setup
![Scenario setup](1-scenario-setup.jpg)

### Normal flight: passive mapping and logging
![Normal flight](2-flight-mapping.jpg)

### Corridor retrace after the links are lost
![Corridor retrace](3-corridor-retrace.jpg)

### Precision landing and disarm
![Landing](4-landing.jpg)

## Planned hardware

The concept targets a companion-computer setup: Jetson Orin Nano, Intel RealSense D435i, additional independent IMUs, a 2D LiDAR and a GPS module, on a heavy-lift quadcopter frame. The simulation shows the behaviour of the fail-safe logic; it does not use real flight data.

## Technology

HTML, CSS and JavaScript with a 3D WebGL scene, deployed on Vercel.

## Source code

The source code is private. A demonstration is available on request.

## Author

Designed and developed by **Subhamoy Paul**<br>
GitHub: [7he-Lychnobit3-CyborG](https://github.com/7he-Lychnobit3-CyborG)

Copyright (c) 2026 Subhamoy Paul. All rights reserved.

## Contact

📞 **Phone:** +91 72783 18398<br>
📧 **Email:** [subhamoy.paul7278318398@gmail.com](mailto:subhamoy.paul7278318398@gmail.com)<br>
💼 **LinkedIn:** [Subhamoy Paul](https://www.linkedin.com/in/subhamoy-paul-b65179294)

#makeinindia #drone #vio #gpsdenied #robotics
