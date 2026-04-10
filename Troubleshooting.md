# Troubleshooting

## "Failed to resolve message name" on the endpoint

```
[ERROR] Failed to resolve message name 'action_tutorials_interfaces/Fibonacci_SendGoal' in extensions 'srv' and 'action'
```

**Cause**: You're using the stock ROS-TCP-Endpoint, not the patched fork.

**Fix**: Install the patched endpoint from `comoc/ROS-TCP-Endpoint` (see [[Setup Guide]]).

---

## "Action server /fibonacci not available"

```
[ERROR] Action server /fibonacci not available (waited 10s — is the server running?)
```

**Cause**: The ROS 2 action server is not running, or DDS discovery hasn't completed yet.

**Fix**:
1. Ensure the action server is running: `ros2 action list` should show `/fibonacci`
2. Increase the delay before `SendGoal` (the endpoint needs time for DDS discovery after creating the ActionClient)

---

## "No registered publisher on topic" when calling SendGoal

```
Exception: No registered publisher on topic /fibonacci for type ...
```

**Cause**: You're using `ROSConnection.Publish()` instead of the internal `QueueRawMessage()`. This happens if the ROSActionClient code calls Publish directly.

**Fix**: This was fixed in the current version. Make sure you have the latest `comoc/ROS-TCP-Connector`.

---

## "Inconsistent declaration of topic" warning

```
Inconsistent declaration of topic '/fibonacci/_action/feedback': was '...Fibonacci_FeedbackMessage', switching to '.../action/Fibonacci_FeedbackMessage'.
```

**Cause**: The endpoint's `__topic_list` reports the feedback topic with the full ROS 2 type path (including `/action/`), which differs from the type name used during `__subscribe`. This is cosmetic.

**Fix**: This is a harmless warning. Feedback still works correctly. The `FibonacciFeedbackMessage` class registers both type name variants to handle this.

---

## "SysCommand.subscribe - Unknown message class" on reconnect

```
SysCommand.subscribe - Unknown message class 'action_tutorials_interfaces/action/Fibonacci_FeedbackMessage'
```

**Cause**: After endpoint restart, Unity reconnects and re-subscribes using the `/action/` type name that `__topic_list` previously reported. The old endpoint couldn't parse 3-segment names.

**Fix**: Update to the latest `comoc/ROS-TCP-Endpoint` which handles 3-segment type names (`pkg/action/Type`).

---

## Feedback not received (FeedbackReceived event never fires)

**Cause**: `RegisterFeedbackSubscription` was not called.

**Fix**: Call it after creating the client and before sending the goal:

```csharp
client.RegisterFeedbackSubscription<FibonacciFeedbackMessage>(
    msg => msg.goal_id,
    msg => msg.feedback);
```

You also need a `FibonacciFeedbackMessage` class that contains `byte[] goal_id` and `FibonacciFeedback feedback` fields. See `Runtime/Messages/ActionTutorialsInterfaces/action/FibonacciFeedbackMessage.cs` for an example.

---

## GetResult returns wrong values

**Cause**: The `GetResult_Response` CDR includes an `int8 status` field + 3 bytes of alignment padding before the Result body. If these aren't skipped, the deserialization offset is wrong.

**Fix**: This was fixed in the current `ActionGoalHandle.GetResult()`. Make sure you have the latest version.

---

## In-flight goal lost on disconnect

**Behavior**: If the endpoint restarts while a goal is in progress, the `await handle.GetResult()` will never resolve.

**This is expected**. In-flight goals are lost on disconnect. Starting a new goal after reconnect works normally.

**Workaround**: Use a timeout or check `ROSConnection`'s connection state:

```csharp
var resultTask = handle.GetResult();
var timeoutTask = Task.Delay(30000); // 30 second timeout
var completed = await Task.WhenAny(resultTask, timeoutTask);
if (completed == timeoutTask)
    Debug.LogWarning("Goal timed out (connection may have dropped)");
```

---

## QoS incompatibility warning for /tf_static

```
[WARN] New publisher discovered on topic '/tf_static', offering incompatible QoS. Last incompatible policy: DURABILITY
```

**Cause**: The endpoint creates all publishers with RELIABLE + VOLATILE QoS. `/tf_static` requires TRANSIENT_LOCAL.

**This is an endpoint limitation**, not specific to Actions. Workaround: publish TF on `/tf` (VOLATILE) every tick instead of `/tf_static`.