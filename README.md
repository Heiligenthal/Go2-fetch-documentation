# Autonomous Fetch Robot – Unitree Go2

This repository contains the documentation of a robotics project
carried out as part of my Bachelor's degree in Computer Science
at THWS.

The project implements an autonomous fetching system for a Unitree
Go2 EDU equipped with a D1-550 robotic arm. The robot identifies
a 50 mm cube as its mission target, tracks its position, retrieves
it and returns it to a UWB-enabled remote controller.

## Technical Scope

- Object detection using YOLOX
- Object tracking and Kalman filtering
- Depth-based 6D object pose estimation
- Mapping and localization using RTAB-Map
- Autonomous navigation using Nav2
- Body orientation independent of the direction of travel
- Robotic manipulation using MoveIt 2 and Pilz
- Autonomous mission execution and system integration in ROS 2 Humble

## Evaluation

The system was evaluated through software tests, quantitative
measurements and experiments on the physical robot. Multiple
recorded autonomous runs demonstrate the complete fetching mission.

## Documentation

The project report describes the system architecture, implementation,
experimental evaluation and technical limitations.

The documentation is provided in German.
