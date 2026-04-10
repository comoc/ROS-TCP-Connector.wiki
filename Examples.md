# Examples

Complete working examples for Action client and server. Copy-paste ready.

## Prerequisites

All examples assume:
1. Patched endpoint running (see [[Setup Guide]])
2. ROSConnection component in the scene with correct IP/port
3. Action message classes generated or hand-written (see [[Setup Guide#4-generate-action-message-classes]])

---

## Example 1: Fibonacci Action Client (basic)

Sends a goal, prints the result. No feedback handling.

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class FibonacciClient : MonoBehaviour
{
    async void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        var client = ros.CreateActionClient<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/fibonacci",
            "action_tutorials_interfaces/Fibonacci");

        // Wait for connection
        await System.Threading.Tasks.Task.Delay(3000);

        // Send goal
        var handle = await client.SendGoal(new FibonacciGoal { order = 10 });

        if (handle != null && handle.Accepted)
        {
            var result = await handle.GetResult();
            Debug.Log($"Result: [{string.Join(", ", result.sequence)}]");
        }
    }
}
```

**ROS 2 side:**
```bash
ros2 run action_tutorials_py fibonacci_action_server
```

**Expected output:**
```
Result: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

---

## Example 2: Fibonacci Action Client with Feedback

Receives feedback during execution.

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class FibonacciClientWithFeedback : MonoBehaviour
{
    async void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        var client = ros.CreateActionClient<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/fibonacci",
            "action_tutorials_interfaces/Fibonacci");

        // Register feedback subscription (required for FeedbackReceived events)
        client.RegisterFeedbackSubscription<FibonacciFeedbackMessage>(
            msg => msg.goal_id,
            msg => msg.feedback);

        await System.Threading.Tasks.Task.Delay(3000);

        var handle = await client.SendGoal(new FibonacciGoal { order = 10 });

        if (handle == null || !handle.Accepted)
        {
            Debug.LogError("Goal rejected or server unavailable");
            return;
        }

        // Subscribe to feedback
        handle.FeedbackReceived += fb =>
        {
            Debug.Log($"Progress: [{string.Join(", ", fb.partial_sequence)}]");
        };

        // Wait for final result
        var result = await handle.GetResult();
        Debug.Log($"Done: [{string.Join(", ", result.sequence)}]");
    }
}
```

**Expected output:**
```
Progress: [0, 1, 1, 2]
Progress: [0, 1, 1, 2, 3]
Progress: [0, 1, 1, 2, 3, 5]
...
Progress: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
Done: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

---

## Example 3: Fibonacci Action Server

Unity implements the action server. ROS 2 clients can send goals.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class FibonacciServer : MonoBehaviour
{
    void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        var server = ros.CreateActionServer<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/unity_fibonacci",
            "action_tutorials_interfaces/Fibonacci");

        server.GoalReceived += (goal, handle) =>
        {
            Debug.Log($"Goal received: order={goal.order}");
            StartCoroutine(ExecuteGoal(goal, handle));
        };

        Debug.Log("Fibonacci server ready on /unity_fibonacci");
    }

    IEnumerator ExecuteGoal(
        FibonacciGoal goal,
        ActionServerGoalHandle<FibonacciResult, FibonacciFeedback> handle)
    {
        var seq = new List<int> { 0, 1 };

        for (int i = 1; i < goal.order; i++)
        {
            seq.Add(seq[seq.Count - 1] + seq[seq.Count - 2]);

            // Publish feedback at each step
            handle.PublishFeedback(new FibonacciFeedback
            {
                partial_sequence = seq.ToArray()
            });

            // Simulate work (1 second per step)
            yield return new WaitForSeconds(1.0f);
        }

        // Send final result
        handle.SetResult(new FibonacciResult
        {
            sequence = seq.ToArray()
        });

        Debug.Log($"Goal complete: [{string.Join(", ", seq)}]");
    }
}
```

**Test from ROS 2:**
```bash
ros2 action send_goal /unity_fibonacci \
    action_tutorials_interfaces/action/Fibonacci "{order: 5}" --feedback
```

**Expected ROS 2 output:**
```
Sending goal: order: 5
Goal accepted with ID: ...
Feedback: Fibonacci_Feedback(partial_sequence=[0, 1, 1])
Feedback: Fibonacci_Feedback(partial_sequence=[0, 1, 1, 2])
Feedback: Fibonacci_Feedback(partial_sequence=[0, 1, 1, 2, 3])
Feedback: Fibonacci_Feedback(partial_sequence=[0, 1, 1, 2, 3, 5])
Result: Fibonacci_Result(sequence=[0, 1, 1, 2, 3, 5])
Goal finished with status: SUCCEEDED
```

---

## Example 4: Action Client with Timeout

Handle connection drops gracefully.

```csharp
using System.Threading.Tasks;
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class FibonacciClientWithTimeout : MonoBehaviour
{
    public int order = 10;
    public float timeoutSeconds = 30f;

    async void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        var client = ros.CreateActionClient<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/fibonacci",
            "action_tutorials_interfaces/Fibonacci");

        await Task.Delay(3000);

        var handle = await client.SendGoal(new FibonacciGoal { order = order });

        if (handle == null || !handle.Accepted)
        {
            Debug.LogError("Goal not accepted");
            return;
        }

        // Race: GetResult vs timeout
        var resultTask = handle.GetResult();
        var timeoutTask = Task.Delay((int)(timeoutSeconds * 1000));
        var winner = await Task.WhenAny(resultTask, timeoutTask);

        if (winner == timeoutTask)
        {
            Debug.LogWarning("Goal timed out — connection may have dropped");
            // Optionally try to cancel
            await handle.Cancel();
        }
        else
        {
            var result = await resultTask;
            Debug.Log($"Result: [{string.Join(", ", result.sequence)}]");
        }
    }
}
```

---

## Example 5: Navigation-style Action (conceptual)

How you would use Actions for robot navigation (e.g. Nav2's NavigateToPose).

> **Note**: This requires Nav2 message classes to be generated. The pattern is the same as Fibonacci.

```csharp
// Conceptual — requires nav2_msgs Action message classes
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;

public class NavigationClient : MonoBehaviour
{
    async void NavigateToPosition(Vector3 worldPosition)
    {
        var ros = ROSConnection.GetOrCreateInstance();

        // var client = ros.CreateActionClient<NavigateToPoseGoal, NavigateToPoseResult, NavigateToPoseFeedback>(
        //     "/navigate_to_pose",
        //     "nav2_msgs/NavigateToPose");

        // var goal = new NavigateToPoseGoal();
        // goal.pose.header.frame_id = "map";
        // goal.pose.pose.position.x = worldPosition.z;  // Unity Z -> ROS X
        // goal.pose.pose.position.y = -worldPosition.x;  // Unity -X -> ROS Y
        // goal.pose.pose.orientation.w = 1.0;

        // var handle = await client.SendGoal(goal);
        // handle.FeedbackReceived += fb => {
        //     // Update robot visualization with current pose
        //     Debug.Log($"Distance remaining: {fb.distance_remaining}");
        // };
        // var result = await handle.GetResult();
        // Debug.Log("Navigation complete!");
    }
}
```

---

## Scene Setup Checklist

For any Action example:

1. **Create an empty GameObject** → attach your script
2. **Ensure ROSConnection exists** — `ROSConnection.GetOrCreateInstance()` creates one if missing, but you may want to configure IP/port in the Inspector
3. **Generate message classes** — Robotics → Generate ROS Messages → select your `.action` directory
4. **Start the endpoint** — `ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0`
5. **Start the action server** (for client examples) — e.g. `ros2 run action_tutorials_py fibonacci_action_server`
6. **Press Play** in Unity