# API Reference

## ROSConnection extensions

### `CreateActionClient<TGoal, TResult, TFeedback>(actionName, actionType?)`

```csharp
public ROSActionClient<TGoal, TResult, TFeedback> CreateActionClient<TGoal, TResult, TFeedback>(
    string actionName, string actionType = null)
```

| Parameter | Type | Description |
|---|---|---|
| `actionName` | `string` | The ROS 2 action name (e.g. `"/fibonacci"`) |
| `actionType` | `string` | Optional. The action type (e.g. `"action_tutorials_interfaces/Fibonacci"`). If omitted, derived from `TGoal.RosMessageName` by stripping `_Goal`. |

### `CreateActionServer<TGoal, TResult, TFeedback>(actionName, actionType?)`

```csharp
public ROSActionServer<TGoal, TResult, TFeedback> CreateActionServer<TGoal, TResult, TFeedback>(
    string actionName, string actionType = null)
```

Same parameters as `CreateActionClient`.

---

## ROSActionClient<TGoal, TResult, TFeedback>

### Methods

| Method | Returns | Description |
|---|---|---|
| `SendGoal(TGoal goal)` | `Task<ActionGoalHandle<TResult, TFeedback>>` | Send a goal. Returns `null` if unreachable. |
| `RegisterFeedbackSubscription<TFeedbackMessage>(getGoalId, getFeedback)` | `void` | Subscribe to the feedback topic with goal_id extraction. |

---

## ActionGoalHandle<TResult, TFeedback>

### Properties

| Property | Type | Description |
|---|---|---|
| `GoalId` | `byte[]` | 16-byte UUID assigned by the endpoint |
| `Accepted` | `bool` | Whether the server accepted this goal |

### Methods

| Method | Returns | Description |
|---|---|---|
| `GetResult()` | `Task<TResult>` | Await the final result |
| `Cancel()` | `Task<bool>` | Request cancellation. Returns `true` if accepted. |

### Events

| Event | Signature | Description |
|---|---|---|
| `FeedbackReceived` | `Action<TFeedback>` | Fired per feedback message for this goal |

---

## ROSActionServer<TGoal, TResult, TFeedback>

### Events

| Event | Signature | Description |
|---|---|---|
| `GoalReceived` | `Action<TGoal, ActionServerGoalHandle<TResult, TFeedback>>` | Fired when a goal arrives |

---

## ActionServerGoalHandle<TResult, TFeedback>

### Properties

| Property | Type | Description |
|---|---|---|
| `GoalId` | `byte[]` | 16-byte UUID |

### Methods

| Method | Returns | Description |
|---|---|---|
| `PublishFeedback(TFeedback)` | `void` | Publish feedback for this goal |
| `SetResult(TResult)` | `void` | Set the result and complete the goal |

---

## SysCommand constants

| Constant | Value | Direction |
|---|---|---|
| `k_SysCommand_ActionClient` | `"__action_client"` | Unity → Endpoint |
| `k_SysCommand_ActionSendGoal` | `"__action_send_goal"` | Unity → Endpoint |
| `k_SysCommand_ActionGetResult` | `"__action_get_result"` | Unity → Endpoint |
| `k_SysCommand_ActionCancelGoal` | `"__action_cancel_goal"` | Unity → Endpoint |
| `k_SysCommand_ActionServer` | `"__action_server"` | Unity → Endpoint |
| `k_SysCommand_ActionPublishFeedback` | `"__action_publish_feedback"` | Unity → Endpoint |
