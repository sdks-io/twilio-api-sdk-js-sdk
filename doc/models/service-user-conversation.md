
# Service User Conversation

*This model accepts additional fields of type unknown.*

## Structure

`ServiceUserConversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSid` | `string \| null \| undefined` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `chatServiceSid` | `string \| null \| undefined` | Optional | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string \| null \| undefined` | Optional | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this User Conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` |
| `unreadMessagesCount` | `number \| null \| undefined` | Optional | The number of unread Messages in the Conversation for the Participant. |
| `lastReadMessageIndex` | `number \| null \| undefined` | Optional | The index of the last Message in the Conversation that the Participant has read. |
| `participantSid` | `string \| null \| undefined` | Optional | The unique ID of the [participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource) the user conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MB[0-9a-fA-F]{32}$` |
| `userSid` | `string \| null \| undefined` | Optional | The unique string that identifies the [User resource](https://www.twilio.com/docs/conversations/api/user-resource).<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^US[0-9a-fA-F]{32}$` |
| `friendlyName` | `string \| null \| undefined` | Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `conversationState` | [`ServiceUserConversationState \| undefined`](../../doc/models/service-user-conversation-state.md) | Optional | The current state of this User Conversation. One of `inactive`, `active` or `closed`. |
| `timers` | `unknown \| null \| undefined` | Optional | Timer date values representing state update for this conversation. |
| `attributes` | `string \| null \| undefined` | Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `dateCreated` | `string \| null \| undefined` | Optional | The date that this conversation was created, given in ISO 8601 format. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date that this conversation was last updated, given in ISO 8601 format. |
| `createdBy` | `string \| null \| undefined` | Optional | Identity of the creator of this Conversation. |
| `notificationLevel` | [`ServiceUserConversationNotificationLevel \| undefined`](../../doc/models/service-user-conversation-notification-level.md) | Optional | The Notification Level of this User Conversation. One of `default` or `muted`. |
| `uniqueName` | `string \| null \| undefined` | Optional | An application-defined string that uniquely identifies the Conversation resource. It can be used to address the resource in place of the resource's `conversation_sid` in the URL. |
| `url` | `string \| null \| undefined` | Optional | - |
| `links` | `unknown \| null \| undefined` | Optional | Contains absolute URLs to access the [participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource) and [conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) of this conversation. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_sid": "account_sid6",
  "chat_service_sid": "chat_service_sid0",
  "conversation_sid": "conversation_sid4",
  "unread_messages_count": 154,
  "last_read_message_index": 200,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

