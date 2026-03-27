
# List Service Conversation Message Response

*This model accepts additional fields of type unknown.*

## Structure

`ListServiceConversationMessageResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messages` | [`ServiceConversationMessage[] \| undefined`](../../doc/models/service-conversation-message.md) | Optional | - |
| `meta` | [`Meta \| undefined`](../../doc/models/meta.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "messages": [
    {
      "account_sid": "account_sid4",
      "chat_service_sid": "chat_service_sid8",
      "conversation_sid": "conversation_sid4",
      "sid": "sid0",
      "index": 144,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid4",
      "chat_service_sid": "chat_service_sid8",
      "conversation_sid": "conversation_sid4",
      "sid": "sid0",
      "index": 144,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid4",
      "chat_service_sid": "chat_service_sid8",
      "conversation_sid": "conversation_sid4",
      "sid": "sid0",
      "index": 144,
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

