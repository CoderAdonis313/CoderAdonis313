# Abhinav Tembulkar

I use this account for robotics research and experiments. I work with physical TurtleBots at the University at Buffalo, where I earned my M.S. in Computer Science and Engineering.

[Watch the robot demos](https://abhinavtembulkar.github.io/abhinavtembulkar/#videos) · [Main GitHub profile](https://github.com/abhinavtembulkar)

## What I’m working on

- **Cooperative signal-source localization.** I’m restoring a multi-robot testbed to study how TurtleBots can find a radio transmitter from signal-strength readings. I integrate the LoRa radios, robot navigation, and ROS 2 logging so we can compare search strategies in the same arena.
- **Camera-based pose tracking.** I adapted MegaPose to track a moving TurtleBot from an RGB camera. The tracker uses the previous pose to initialize the next frame, recovers after losing the target, and publishes 6-DoF poses to ROS 2.
- **Language-guided navigation.** I built a ROS 2 controller that sends an arena image, Vicon robot poses, and a text instruction to Qwen. My code checks the proposed waypoints and drives the TurtleBots after I approve the plan.
