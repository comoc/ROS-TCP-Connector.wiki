# Action Server

Implement a ROS 2 action server in Unity that can be called from any ROS 2 action client.

## Quick Start

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class MyActionServer : MonoBehaviour
{
    void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        // Create the action server
        var server = ros.CreateActionServer<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/unity_fibonacci",
            "action_tutorials_interfaces/Fibonacci");

        // Handle incoming goals
        server.GoalReceived += (goal, handle) =>
        {
            Debug.Log($"Received goal: order={goal.order}");
            StartCoroutine(ExecuteGoal(goal, handle));
        };
    }

    IEnumerator ExecuteGoal(
        FibonacciGoal goal,
        ActionServerGoalHandle<FibonacciResult, FibonacciFeedback> handle)
    {
        var sequence = new List<int> { 0, 1 };

        for (int i = 1; i < goal.order; i++)
        {
            sequence.Add(sequence[sequence.Count - 1] + sequence[sequence.Count - 2]);

            // Publish feedback
            handle.PublishFeedback(new FibonacciFeedback
            {
                partial_sequence = sequence.ToArray()
            });

            yield return new WaitForSeconds(1.0f);
        }

        // Set the final result
        handle.SetResult(new FibonacciResult
        {
            sequence = sequence.ToArray()
        });
    }
}
```

## Testing from ROS 2

```bash
ros2 action send_goal /unity_fibonacci \
    action_tutorials_interfaces/action/Fibonacci "{order: 5}" --feedback
```

Expected output:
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

## API

### `ROSConnection.CreateActionServer<TGoal, TResult, TFeedback>(actionName, actionType)`

Creates an action server and registers it with the endpoint via `__action_server`.

### `server.GoalReceived` event

Fired when a ROS 2 action client sends a goal. Receives the deserialized goal and a `ActionServerGoalHandle`.

### `handle.PublishFeedback(feedback)`

Publishes feedback for this goal. Can be called multiple times during execution. The endpoint forwards it to the ROS 2 action client via `goal_handle.publish_feedback()`.

### `handle.SetResult(result)`

Sends the final result and completes the goal. The endpoint's `execute_callback` unblocks, calls `goal_handle.succeed()`, and returns the result to the ROS 2 client.

**Important**: Call `SetResult` exactly once per goal. After this call, the goal handle should not be used again.

## Notes

- All goals are automatically accepted. Custom accept/reject logic would require endpoint-side changes.
- Cancel requests are automatically accepted by the endpoint. The Unity side does not currently receive cancel notifications (the coroutine continues running).
- Use `StartCoroutine` for goals that take multiple frames. The `GoalReceived` event fires on the main thread.