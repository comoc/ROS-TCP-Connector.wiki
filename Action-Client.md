# Action Client

Send goals from Unity to a ROS 2 action server and receive feedback + results.

## Quick Start

```csharp
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.ActionTutorialsInterfaces;

public class MyActionClient : MonoBehaviour
{
    async void Start()
    {
        var ros = ROSConnection.GetOrCreateInstance();

        // Create the action client
        var client = ros.CreateActionClient<FibonacciGoal, FibonacciResult, FibonacciFeedback>(
            "/fibonacci",                                    // action name
            "action_tutorials_interfaces/Fibonacci");        // action type

        // Register feedback subscription (required for FeedbackReceived events)
        client.RegisterFeedbackSubscription<FibonacciFeedbackMessage>(
            msg => msg.goal_id,
            msg => msg.feedback);

        // Wait for connection
        await System.Threading.Tasks.Task.Delay(3000);

        // Send a goal
        var goal = new FibonacciGoal { order = 10 };
        var handle = await client.SendGoal(goal);

        if (handle == null || !handle.Accepted)
        {
            Debug.LogError("Goal rejected or server unavailable");
            return;
        }

        // Listen for feedback
        handle.FeedbackReceived += feedback =>
        {
            Debug.Log($"Feedback: [{string.Join(", ", feedback.partial_sequence)}]");
        };

        // Wait for the result
        var result = await handle.GetResult();
        Debug.Log($"Result: [{string.Join(", ", result.sequence)}]");
    }
}
```

## API

### `ROSConnection.CreateActionClient<TGoal, TResult, TFeedback>(actionName, actionType)`

Creates an action client. The `actionType` parameter is the ROS 2 action type name without the `_Goal`/`_Result` suffix (e.g. `"action_tutorials_interfaces/Fibonacci"`).

If `actionType` is omitted, it's derived from `TGoal.RosMessageName` by stripping the `_Goal` suffix.

### `client.RegisterFeedbackSubscription<TFeedbackMessage>(getGoalId, getFeedback)`

Required to enable `FeedbackReceived` events. The two lambda parameters extract the goal UUID and feedback body from the FeedbackMessage wrapper.

### `client.SendGoal(goal)` → `Task<ActionGoalHandle>`

Sends a goal to the action server. Returns a handle or `null` if the server is unreachable. Check `handle.Accepted` to see if the server accepted the goal.

### `handle.GetResult()` → `Task<TResult>`

Awaits the final result. Blocks until the action server completes execution.

### `handle.Cancel()` → `Task<bool>`

Requests cancellation. Returns `true` if the cancel was accepted.

### `handle.FeedbackReceived` event

Fires each time the action server publishes feedback for this goal.

## Prerequisites

1. The patched endpoint must be running (see [[Setup Guide]])
2. A ROS 2 action server must be running:
   ```bash
   ros2 run action_tutorials_py fibonacci_action_server
   ```
3. The endpoint needs ~2-3 seconds after connection to register the ActionClient and discover the action server via DDS. Add a delay before calling `SendGoal`.