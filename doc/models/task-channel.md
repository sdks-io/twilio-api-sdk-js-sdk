
# Task Channel

*This model accepts additional fields of type unknown.*

## Structure

`TaskChannel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Task Channel resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `dateCreated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `friendlyName` | `string \| null \| undefined` | Optional | The string that you assigned to describe the resource. |
| `sid` | `string \| null \| undefined` | Optional | The unique string that we created to identify the Task Channel resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^TC[0-9a-fA-F]{32}$` |
| `uniqueName` | `string \| null \| undefined` | Optional | An application-defined string that uniquely identifies the Task Channel, such as `voice` or `sms`. |
| `workspaceSid` | `string \| null \| undefined` | Optional | The SID of the Workspace that contains the Task Channel.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `channelOptimizedRouting` | `boolean \| null \| undefined` | Optional | Whether the Task Channel will prioritize Workers that have been idle. When `true`, Workers that have been idle the longest are prioritized. |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the Task Channel resource. |
| `links` | `unknown \| null \| undefined` | Optional | The URLs of related resources. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid4",
  "date_created": "2016-03-13T12:52:32.123Z",
  "date_updated": "2016-03-13T12:52:32.123Z",
  "friendly_name": "friendly_name4",
  "sid": "sid0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

