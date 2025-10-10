# Sensor_Fusion_Slam_Simulator

A Java-based simulator for autonomous robot perception and SLAM-style mapping using camera, LiDAR, and GPS/IMU data.  
Built as part of the SPL course at Ben-Gurion University.

## Features

- Microservices framework with MessageBus
- Event/Broadcast system with round-robin dispatch
- Concurrent processing using Java threads
- SLAM-style mapping with pose transformation
- JSON input/output

## Technologies

- Java 8
- Maven
- GSON
- JUnit

## Run Instructions

1. Make sure Maven is installed.
2. Place all input files in `example_input/`.
3. Run the simulation:
mvn -q exec:java \
  -Dexec.mainClass=bgu.spl.mics.application.GurionRockRunner \
  -Dexec.args="example_input/configuration_file.json"

## Output

- `output_file.json` containing:
  - Statistics (runtime, detections, landmarks)
  - World map (landmarks with coordinates)
  - Error info (if a crash occurred)

## Author

Stav Balaish  
Computer Science B.Sc., Ben-Gurion University
