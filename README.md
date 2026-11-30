# Abhinav Tembulkar

I use this account for robotics research and experiments. I work with physical TurtleBots at the University at Buffalo, where I earned my M.S. in Computer Science and Engineering.

[Watch the robot demos](https://abhinavtembulkar.github.io/abhinavtembulkar/#videos) · [Main GitHub profile](https://github.com/abhinavtembulkar)

## What I’m working on

- **Cooperative signal-source localization.** I’m restoring a multi-robot testbed to study how TurtleBots can find a radio transmitter from signal-strength readings. I integrate the LoRa radios, robot navigation, and ROS 2 logging so we can compare search strategies in the same arena.
- **Camera-based pose tracking.** I adapted MegaPose to track a moving TurtleBot from an RGB camera. The tracker uses the previous pose to initialize the next frame, recovers after losing the target, and publishes 6-DoF poses to ROS 2.
- **Language-guided navigation.** I built a ROS 2 controller that sends an arena image, Vicon robot poses, and a text instruction to Qwen. My code checks the proposed waypoints and drives the TurtleBots after I approve the plan.

## Selected robotics projects

| Project | Contribution | Explore |
| --- | --- | --- |
| **Real-time 6-DoF tracking with MegaPose** | Adapted MegaPose to track a moving TurtleBot from an RGB camera, recover after losing track, and stream poses to ROS 2. | [Project overview](https://abhinavtembulkar.github.io/abhinavtembulkar/#work) |
| **Cooperative radio-source localization** | Restoring a multi-TurtleBot testbed for Bayes-Swarm experiments by integrating LoRa signal readings, robot navigation, and ROS 2 logging to compare search strategies on hardware. | [Research overview](https://abhinavtembulkar.github.io/abhinavtembulkar/#research) · [Testbed setup video](https://abhinavtembulkar.github.io/abhinavtembulkar/media/arena-setup.mp4) |
| **Gesture-guided cup handover** | Developed MediaPipe gesture recognition modules and camera-to-world transforms for the team’s xArm6 cup-handover demo. | [Team code](https://github.com/N-Raghav/Gesture-Controlled-Cup-Handover) · [Watch the handover](https://youtube.com/shorts/Q8n1Ia-qGjA) |
| **3D fiducial markers for pose estimation** | Designed 3D markers and compared pose errors against an AprilTag baseline as viewing angle and occlusion changed. | [Thesis on ProQuest](https://www.proquest.com/docview/3385814679) · [Thesis overview and defense](https://abhinavtembulkar.github.io/abhinavtembulkar/#thesis-defense) |
| **Language-guided TurtleBot navigation** | Connected Qwen to an arena camera and Vicon poses, then built a ROS 2 controller that checks proposed waypoints and executes them after operator approval. | [Source code](https://github.com/CoderAdonis313/qwen_controller) · [Watch the four-robot run](https://abhinavtembulkar.github.io/abhinavtembulkar/media/four-robot-run.mp4) |
