# Setup Guide

Action support requires **both** the patched ROS-TCP-Endpoint and the patched ROS-TCP-Connector.

## 1. Install the patched ROS-TCP-Endpoint

The stock `main-ros2` endpoint cannot bridge ROS 2 Actions because `rclpy.action.ActionServer`/`ActionClient` use a different DDS endpoint kind than plain services. The patched endpoint adds dedicated Action syscommands.

```bash
cd ~/ros2_ws/src
git clone -b main-ros2 https://github.com/comoc/ROS-TCP-Endpoint.git ros_tcp_endpoint
cd ~/ros2_ws
colcon build --packages-select ros_tcp_endpoint
source install/setup.bash
```

Start the endpoint:

```bash
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0
```

## 2. Install the patched ROS-TCP-Connector in Unity

### Option A: Local package (recommended for development)

1. Clone the fork:
   ```bash
   git clone https://github.com/comoc/ROS-TCP-Connector.git
   ```

2. In your Unity project, edit `Packages/manifest.json` and add:
   ```json
   "com.unity.robotics.ros-tcp-connector": "file:../../path/to/ROS-TCP-Connector/com.unity.robotics.ros-tcp-connector"
   ```
   (Adjust the relative path to match your directory layout.)

3. Unity will automatically import the package on next focus.

### Option B: Git URL

Add to `Packages/manifest.json`:
```json
"com.unity.robotics.ros-tcp-connector": "https://github.com/comoc/ROS-TCP-Connector.git?path=com.unity.robotics.ros-tcp-connector"
```

## 3. Configure ROSConnection

1. Add a `ROSConnection` component to any GameObject in your scene
2. Set **ROS IP Address** to the machine running the endpoint (e.g. `127.0.0.1` for localhost, or your ROS machine's IP)
3. Set **ROS Port** to `10000` (default)

## 4. Generate Action message classes

The patched ROS-TCP-Connector's **Generate ROS Messages** tool now supports `.action` files.

### Using the generator

1. In Unity, go to **Robotics → Generate ROS Messages...**
2. Browse to a directory containing `.action` files (e.g. `action_tutorials_interfaces/action/`)
3. Click **Build**

For each `.action` file, the generator produces:
- `FibonacciGoal.cs` — the Goal message
- `FibonacciResult.cs` — the Result message
- `FibonacciFeedback.cs` — the Feedback message
- `FibonacciFeedbackMessage.cs` — the FeedbackMessage wrapper (UUID + Feedback), needed for Action client feedback routing. Automatically registers both the short name and the `/action/` variant.
- ROS1-style wrapper classes (ActionGoal, ActionResult, ActionFeedback, Action) — not needed for ROS 2 Actions but generated for backwards compatibility

### Alternative: hand-written classes

If you prefer to write message classes manually, see `Runtime/Messages/ActionTutorialsInterfaces/action/` for a complete example. Key points:

- Inherit from `Message`
- Set `RosMessageName` to the rclpy-style name (e.g. `action_tutorials_interfaces/Fibonacci_Goal`)
- Implement `SerializeTo(MessageSerializer)` and a `Deserialize(MessageDeserializer)` static method
- Call `MessageRegistry.Register(k_RosMessageName, Deserialize)` in an `[InitializeOnLoadMethod]` or `[RuntimeInitializeOnLoadMethod]` attributed static method
- For `FibonacciFeedbackMessage`, register **both** the short name and the `/action/` variant (see [[Troubleshooting]] for why)