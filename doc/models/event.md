
# Event

*This model accepts additional fields of type unknown.*

## Structure

`Event`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Event resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `actorSid` | `string \| null \| undefined` | Optional | The SID of the resource that triggered the event.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^[a-zA-Z]{2}[0-9a-fA-F]{32}$` |
| `actorType` | `string \| null \| undefined` | Optional | The type of resource that triggered the event. |
| `actorUrl` | `string \| null \| undefined` | Optional | The absolute URL of the resource that triggered the event. |
| `description` | `string \| null \| undefined` | Optional | A description of the event. |
| `eventData` | `unknown \| null \| undefined` | Optional | Data about the event. For more information, see [Event types](https://www.twilio.com/docs/taskrouter/api/event#event-types). |
| `eventDate` | `string \| null \| undefined` | Optional | The time the event was sent, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `eventDateMs` | `bigint \| null \| undefined` | Optional | The time the event was sent in milliseconds. |
| `eventType` | `string \| null \| undefined` | Optional | The identifier for the event. |
| `resourceSid` | `string \| null \| undefined` | Optional | The SID of the object the event is most relevant to, such as a TaskSid, ReservationSid, or a  WorkerSid.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^[a-zA-Z]{2}[0-9a-fA-F]{32}$` |
| `resourceType` | `string \| null \| undefined` | Optional | The type of object the event is most relevant to, such as a Task, Reservation, or a Worker). |
| `resourceUrl` | `string \| null \| undefined` | Optional | The URL of the resource the event is most relevant to. |
| `sid` | `string \| null \| undefined` | Optional | The unique string that we created to identify the Event resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` |
| `source` | `string \| null \| undefined` | Optional | Where the Event originated. |
| `sourceIpAddress` | `string \| null \| undefined` | Optional | The IP from which the Event originated. |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the Event resource. |
| `workspaceSid` | `string \| null \| undefined` | Optional | The SID of the Workspace that contains the Event.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid8",
  "actor_sid": "actor_sid4",
  "actor_type": "actor_type8",
  "actor_url": "actor_url6",
  "description": "description8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

