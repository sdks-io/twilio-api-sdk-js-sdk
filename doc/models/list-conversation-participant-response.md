
# List Conversation Participant Response

*This model accepts additional fields of type unknown.*

## Structure

`ListConversationParticipantResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `participants` | [`ConversationParticipant[] \| undefined`](../../doc/models/conversation-participant.md) | Optional | - |
| `meta` | [`Meta \| undefined`](../../doc/models/meta.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "participants": [
    {
      "account_sid": "account_sid0",
      "conversation_sid": "conversation_sid0",
      "sid": "sid6",
      "identity": "identity8",
      "attributes": "attributes8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid0",
      "conversation_sid": "conversation_sid0",
      "sid": "sid6",
      "identity": "identity8",
      "attributes": "attributes8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "meta": {
    "first_page_url": "first_page_url0",
    "key": "key2",
    "next_page_url": "next_page_url4",
    "page": 240,
    "page_size": 56,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

