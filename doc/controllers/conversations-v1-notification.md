# Conversations V1 Notification

```ts
const conversationsV1NotificationApi = new ConversationsV1NotificationApi(client);
```

## Class Name

`ConversationsV1NotificationApi`

## Methods

* [Update Service Notification](../../doc/controllers/conversations-v1-notification.md#update-service-notification)
* [Fetch Service Notification](../../doc/controllers/conversations-v1-notification.md#fetch-service-notification)


# Update Service Notification

Update push notification service settings

```ts
async updateServiceNotification(
  chatServiceSid: string,
  logEnabled?: boolean,
  newMessageEnabled?: boolean,
  newMessageTemplate?: string,
  newMessageSound?: string,
  newMessageBadgeCountEnabled?: boolean,
  addedToConversationEnabled?: boolean,
  addedToConversationTemplate?: string,
  addedToConversationSound?: string,
  removedFromConversationEnabled?: boolean,
  removedFromConversationTemplate?: string,
  removedFromConversationSound?: string,
  newMessageWithMediaEnabled?: boolean,
  newMessageWithMediaTemplate?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceNotification>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Configuration applies to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `logEnabled` | `boolean \| undefined` | Form, Optional | Weather the notification logging is enabled. |
| `newMessageEnabled` | `boolean \| undefined` | Form, Optional | Whether to send a notification when a new message is added to a conversation. The default is `false`. |
| `newMessageTemplate` | `string \| undefined` | Form, Optional | The template to use to create the notification text displayed when a new message is added to a conversation and `new_message.enabled` is `true`. |
| `newMessageSound` | `string \| undefined` | Form, Optional | The name of the sound to play when a new message is added to a conversation and `new_message.enabled` is `true`. |
| `newMessageBadgeCountEnabled` | `boolean \| undefined` | Form, Optional | Whether the new message badge is enabled. The default is `false`. |
| `addedToConversationEnabled` | `boolean \| undefined` | Form, Optional | Whether to send a notification when a participant is added to a conversation. The default is `false`. |
| `addedToConversationTemplate` | `string \| undefined` | Form, Optional | The template to use to create the notification text displayed when a participant is added to a conversation and `added_to_conversation.enabled` is `true`. |
| `addedToConversationSound` | `string \| undefined` | Form, Optional | The name of the sound to play when a participant is added to a conversation and `added_to_conversation.enabled` is `true`. |
| `removedFromConversationEnabled` | `boolean \| undefined` | Form, Optional | Whether to send a notification to a user when they are removed from a conversation. The default is `false`. |
| `removedFromConversationTemplate` | `string \| undefined` | Form, Optional | The template to use to create the notification text displayed to a user when they are removed from a conversation and `removed_from_conversation.enabled` is `true`. |
| `removedFromConversationSound` | `string \| undefined` | Form, Optional | The name of the sound to play to a user when they are removed from a conversation and `removed_from_conversation.enabled` is `true`. |
| `newMessageWithMediaEnabled` | `boolean \| undefined` | Form, Optional | Whether to send a notification when a new message with media/file attachments is added to a conversation. The default is `false`. |
| `newMessageWithMediaTemplate` | `string \| undefined` | Form, Optional | The template to use to create the notification text displayed when a new message with media/file attachments is added to a conversation and `new_message.attachments.enabled` is `true`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceNotification`](../../doc/models/service-notification.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const logEnabled = true;

const newMessageEnabled = false;

const newMessageTemplate = 'You have a new message in ${CONVERSATION} from ${PARTICIPANT}: ${MESSAGE}';

const newMessageSound = 'ring';

const newMessageBadgeCountEnabled = true;

const addedToConversationEnabled = false;

const addedToConversationTemplate = 'You have been added to a Conversation: ${CONVERSATION}';

const addedToConversationSound = 'ring';

const removedFromConversationEnabled = false;

const removedFromConversationTemplate = 'You have been removed from a Conversation: ${CONVERSATION}';

const removedFromConversationSound = 'ring';

const newMessageWithMediaEnabled = false;

const newMessageWithMediaTemplate = 'You have a new message in ${CONVERSATION} with ${MEDIA_COUNT} media files: ${MEDIA}';

try {
  const response = await conversationsV1NotificationApi.updateServiceNotification(
    chatServiceSid,
    logEnabled,
    newMessageEnabled,
    newMessageTemplate,
    newMessageSound,
    newMessageBadgeCountEnabled,
    addedToConversationEnabled,
    addedToConversationTemplate,
    addedToConversationSound,
    removedFromConversationEnabled,
    removedFromConversationTemplate,
    removedFromConversationSound,
    newMessageWithMediaEnabled,
    newMessageWithMediaTemplate
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Fetch Service Notification

Fetch push notification service settings

```ts
async fetchServiceNotification(
  chatServiceSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceNotification>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Configuration applies to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceNotification`](../../doc/models/service-notification.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

try {
  const response = await conversationsV1NotificationApi.fetchServiceNotification(chatServiceSid);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

