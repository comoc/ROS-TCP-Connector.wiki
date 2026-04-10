# ROS-TCP-Connector — Action Support

This fork adds **ROS 2 Action client and server support** to Unity's ROS-TCP-Connector. Actions enable long-running tasks with feedback (e.g. navigation, manipulation) — a key ROS 2 communication pattern alongside topics and services.

## Pages

- [[Setup Guide]] — How to install the patched endpoint and connector
- [[Action Client]] — Sending goals from Unity to a ROS 2 action server
- [[Action Server]] — Implementing an action server in Unity
- [[Examples]] — Complete copy-paste ready code examples (client, server, feedback, timeout)
- [[API Reference]] — ROSActionClient, ROSActionServer, ActionGoalHandle classes
- [[Troubleshooting]] — Common issues and solutions