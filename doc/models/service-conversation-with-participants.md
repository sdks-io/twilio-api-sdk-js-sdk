
# Service Conversation with Participants

*This model accepts additional fields of type unknown.*

## Structure

`ServiceConversationWithParticipants`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `chatServiceSid` | `string \| null \| undefined` | Optional | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `messagingServiceSid` | `string \| null \| undefined` | Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `sid` | `string \| null \| undefined` | Optional | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` |
| `friendlyName` | `string \| null \| undefined` | Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `string \| null \| undefined` | Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `attributes` | `string \| null \| undefined` | Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `state` | [`ServiceConversationWithParticipantsState \| undefined`](../../doc/models/service-conversation-with-participants-state.md) | Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `dateCreated` | `string \| null \| undefined` | Optional | The date that this resource was created. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date that this resource was last updated. |
| `timers` | `unknown \| null \| undefined` | Optional | Timer date values representing state update for this conversation. |
| `links` | `unknown \| null \| undefined` | Optional | Contains absolute URLs to access the [participants](https://www.twilio.com/docs/conversations/api/conversation-participant-resource), [messages](https://www.twilio.com/docs/conversations/api/conversation-message-resource) and [webhooks](https://www.twilio.com/docs/conversations/api/conversation-scoped-webhook-resource) of this conversation. |
| `bindings` | `unknown \| null \| undefined` | Optional | - |
| `url` | `string \| null \| undefined` | Optional | An absolute API resource URL for this conversation. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid0",
  "chat_service_sid": "chat_service_sid4",
  "messaging_service_sid": "messaging_service_sid6",
  "sid": "sid4",
  "friendly_name": "friendly_name0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

