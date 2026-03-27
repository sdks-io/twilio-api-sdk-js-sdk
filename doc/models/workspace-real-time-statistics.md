
# Workspace Real Time Statistics

*This model accepts additional fields of type unknown.*

## Structure

`WorkspaceRealTimeStatistics`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Workspace resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `activityStatistics` | `unknown[] \| null \| undefined` | Optional | The number of current Workers by Activity. |
| `longestTaskWaitingAge` | `number \| undefined` | Optional | The age of the longest waiting Task.<br><br>**Default**: `0` |
| `longestTaskWaitingSid` | `string \| null \| undefined` | Optional | The SID of the longest waiting Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `tasksByPriority` | `unknown \| null \| undefined` | Optional | The number of Tasks by priority. For example: `{"0": "10", "99": "5"}` shows 10 Tasks at priority 0 and 5 at priority 99. |
| `tasksByStatus` | `unknown \| null \| undefined` | Optional | The number of Tasks by their current status. For example: `{"pending": "1", "reserved": "3", "assigned": "2", "completed": "5"}`. |
| `totalTasks` | `number \| undefined` | Optional | The total number of Tasks.<br><br>**Default**: `0` |
| `totalWorkers` | `number \| undefined` | Optional | The total number of Workers in the Workspace.<br><br>**Default**: `0` |
| `workspaceSid` | `string \| null \| undefined` | Optional | The SID of the Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the Workspace statistics resource. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "longest_task_waiting_age": 0,
  "total_tasks": 0,
  "total_workers": 0,
  "account_sid": "account_sid0",
  "activity_statistics": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "longest_task_waiting_sid": "longest_task_waiting_sid8",
  "tasks_by_priority": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

