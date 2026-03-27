
# Worker Instance Statistics

*This model accepts additional fields of type unknown.*

## Structure

`WorkerInstanceStatistics`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Worker resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `cumulative` | `unknown \| null \| undefined` | Optional | An object that contains the cumulative statistics for the Worker. |
| `workerSid` | `string \| null \| undefined` | Optional | The SID of the Worker that contains the WorkerChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `workspaceSid` | `string \| null \| undefined` | Optional | The SID of the Workspace that contains the WorkerChannel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the WorkerChannel statistics resource. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid8",
  "cumulative": {
    "key1": "val1",
    "key2": "val2"
  },
  "worker_sid": "worker_sid0",
  "workspace_sid": "workspace_sid0",
  "url": "url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

