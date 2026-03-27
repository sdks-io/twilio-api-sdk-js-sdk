
# Service Participant Conversation

*This model accepts additional fields of type unknown.*

## Structure

`ServiceParticipantConversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `chatServiceSid` | `string \| null \| undefined` | Optional | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `participantSid` | `string \| null \| undefined` | Optional | The unique ID of the [Participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource).<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MB[0-9a-fA-F]{32}$` |
| `participantUserSid` | `string \| null \| undefined` | Optional | The unique string that identifies the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource).<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^US[0-9a-fA-F]{32}$` |
| `participantIdentity` | `string \| null \| undefined` | Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the Conversations SDK to communicate. Limited to 256 characters. |
| `participantMessagingBinding` | `unknown \| null \| undefined` | Optional | Information about how this participant exchanges messages with the conversation. A JSON parameter consisting of type and address fields of the participant. |
| `conversationSid` | `string \| null \| undefined` | Optional | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) this Participant belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` |
| `conversationUniqueName` | `string \| null \| undefined` | Optional | An application-defined string that uniquely identifies the Conversation resource. |
| `conversationFriendlyName` | `string \| null \| undefined` | Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `conversationAttributes` | `string \| null \| undefined` | Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `conversationDateCreated` | `string \| null \| undefined` | Optional | The date that this conversation was created, given in ISO 8601 format. |
| `conversationDateUpdated` | `string \| null \| undefined` | Optional | The date that this conversation was last updated, given in ISO 8601 format. |
| `conversationCreatedBy` | `string \| null \| undefined` | Optional | Identity of the creator of this Conversation. |
| `conversationState` | [`ServiceParticipantConversationState \| undefined`](../../doc/models/service-participant-conversation-state.md) | Optional | The current state of this User Conversation. One of `inactive`, `active` or `closed`. |
| `conversationTimers` | `unknown \| null \| undefined` | Optional | Timer date values representing state update for this conversation. |
| `links` | `unknown \| null \| undefined` | Optional | Contains absolute URLs to access the [participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource) and [conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) of this conversation. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid4",
  "chat_service_sid": "chat_service_sid8",
  "participant_sid": "participant_sid6",
  "participant_user_sid": "participant_user_sid4",
  "participant_identity": "participant_identity0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

