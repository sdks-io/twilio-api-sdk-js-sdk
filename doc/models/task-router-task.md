
# Task Router Task

*This model accepts additional fields of type unknown.*

## Structure

`TaskRouterTask`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Task resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `age` | `number \| undefined` | Optional | The number of seconds since the Task was created.<br><br>**Default**: `0` |
| `assignmentStatus` | [`TaskStatus \| undefined`](../../doc/models/task-status.md) | Optional | The current status of the Task's assignment. Can be: `pending`, `reserved`, `assigned`, `canceled`, `wrapping`, or `completed`. |
| `attributes` | `string \| null \| undefined` | Optional | The JSON string with custom attributes of the work. **Note** If this property has been assigned a value, it will only be displayed in FETCH action that returns a single resource. Otherwise, it will be null. |
| `addons` | `string \| null \| undefined` | Optional | An object that contains the [Add-on](https://www.twilio.com/docs/add-ons) data for all installed Add-ons. |
| `dateCreated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskQueueEnteredDate` | `string \| null \| undefined` | Optional | The date and time in GMT when the Task entered the TaskQueue, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `priority` | `number \| undefined` | Optional | The current priority score of the Task as assigned to a Worker by the workflow. Tasks with higher priority values will be assigned before Tasks with lower values.<br><br>**Default**: `0` |
| `reason` | `string \| null \| undefined` | Optional | The reason the Task was canceled or completed, if applicable. |
| `sid` | `string \| null \| undefined` | Optional | The unique string that we created to identify the Task resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `taskQueueSid` | `string \| null \| undefined` | Optional | The SID of the TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskQueueFriendlyName` | `string \| null \| undefined` | Optional | The friendly name of the TaskQueue. |
| `taskChannelSid` | `string \| null \| undefined` | Optional | The SID of the TaskChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^TC[0-9a-fA-F]{32}$` |
| `taskChannelUniqueName` | `string \| null \| undefined` | Optional | The unique name of the TaskChannel. |
| `timeout` | `number \| undefined` | Optional | The amount of time in seconds that the Task can live before being assigned.<br><br>**Default**: `0` |
| `workflowSid` | `string \| null \| undefined` | Optional | The SID of the Workflow that is controlling the Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `workflowFriendlyName` | `string \| null \| undefined` | Optional | The friendly name of the Workflow that is controlling the Task. |
| `workspaceSid` | `string \| null \| undefined` | Optional | The SID of the Workspace that contains the Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the Task resource. |
| `links` | `unknown \| null \| undefined` | Optional | The URLs of related resources. |
| `virtualStartTime` | `string \| null \| undefined` | Optional | The date and time in GMT indicating the ordering for routing of the Task specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `ignoreCapacity` | `boolean \| null \| undefined` | Optional | A boolean that indicates if the Task should respect a Worker's capacity and availability during assignment. This field can only be used when the `RoutingTarget` field is set to a Worker SID. By setting `IgnoreCapacity` to a value of `true`, `1`, or `yes`, the Task will be routed to the Worker without respecting their capacity and availability. Any other value will enforce the Worker's capacity and availability. The default value of `IgnoreCapacity` is `true` when the `RoutingTarget` is set to a Worker SID. |
| `routingTarget` | `string \| null \| undefined` | Optional | A SID of a Worker, Queue, or Workflow to route a Task to |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "age": 0,
  "priority": 0,
  "timeout": 0,
  "account_sid": "account_sid6",
  "assignment_status": "assigned",
  "attributes": "attributes4",
  "addons": "addons8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

