# Conversations V1 User Conversation

```ts
const conversationsV1UserConversationApi = new ConversationsV1UserConversationApi(client);
```

## Class Name

`ConversationsV1UserConversationApi`

## Methods

* [Update Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#update-service-user-conversation)
* [Delete Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#delete-service-user-conversation)
* [Fetch Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#fetch-service-user-conversation)
* [List Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#list-service-user-conversation)
* [Update User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#update-user-conversation)
* [Delete User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#delete-user-conversation)
* [Fetch User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#fetch-user-conversation)
* [List User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#list-user-conversation)


# Update Service User Conversation

Update a specific User Conversation.

```ts
async updateServiceUserConversation(
  chatServiceSid: string,
  userSid: string,
  conversationSid: string,
  notificationLevel?: ServiceUserConversationNotificationLevel,
  lastReadTimestamp?: string,
  lastReadMessageIndex?: number | null,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceUserConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `notificationLevel` | [`ServiceUserConversationNotificationLevel \| undefined`](../../doc/models/service-user-conversation-notification-level.md) | Form, Optional | The Notification Level of this User Conversation. One of `default` or `muted`. |
| `lastReadTimestamp` | `string \| undefined` | Form, Optional | The date of the last message read in conversation by the user, given in ISO 8601 format. |
| `lastReadMessageIndex` | `number \| null \| undefined` | Form, Optional | The index of the last Message in the Conversation that the Participant has read. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceUserConversation`](../../doc/models/service-user-conversation.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

const notificationLevel = ServiceUserConversationNotificationLevel.Default;

const lastReadTimestamp = '07/30/2015 20:00:00';

const lastReadMessageIndex = 100;

try {
  const response = await conversationsV1UserConversationApi.updateServiceUserConversation(
    chatServiceSid,
    userSid,
    conversationSid,
    notificationLevel,
    lastReadTimestamp,
    lastReadMessageIndex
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


# Delete Service User Conversation

Delete a specific User Conversation.

```ts
async deleteServiceUserConversation(
  chatServiceSid: string,
  userSid: string,
  conversationSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1UserConversationApi.deleteServiceUserConversation(
    chatServiceSid,
    userSid,
    conversationSid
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


# Fetch Service User Conversation

Fetch a specific User Conversation.

```ts
async fetchServiceUserConversation(
  chatServiceSid: string,
  userSid: string,
  conversationSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceUserConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceUserConversation`](../../doc/models/service-user-conversation.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1UserConversationApi.fetchServiceUserConversation(
    chatServiceSid,
    userSid,
    conversationSid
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


# List Service User Conversation

Retrieve a list of all User Conversations for the User.

```ts
async listServiceUserConversation(
  chatServiceSid: string,
  userSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceUserConversationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceUserConversationResponse`](../../doc/models/list-service-user-conversation-response.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const userSid = 'UserSid6';

try {
  const response = await conversationsV1UserConversationApi.listServiceUserConversation(
    chatServiceSid,
    userSid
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

## Example Response *(as JSON)*

```json
{
  "conversations": [],
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "conversations"
  }
}
```


# Update User Conversation

Update a specific User Conversation.

```ts
async updateUserConversation(
  userSid: string,
  conversationSid: string,
  notificationLevel?: UserConversationNotificationLevel,
  lastReadTimestamp?: string,
  lastReadMessageIndex?: number | null,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UserConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `notificationLevel` | [`UserConversationNotificationLevel \| undefined`](../../doc/models/user-conversation-notification-level.md) | Form, Optional | The Notification Level of this User Conversation. One of `default` or `muted`. |
| `lastReadTimestamp` | `string \| undefined` | Form, Optional | The date of the last message read in conversation by the user, given in ISO 8601 format. |
| `lastReadMessageIndex` | `number \| null \| undefined` | Form, Optional | The index of the last Message in the Conversation that the Participant has read. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UserConversation`](../../doc/models/user-conversation.md).

## Example Usage

```ts
const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

const notificationLevel = UserConversationNotificationLevel.Default;

const lastReadTimestamp = '07/30/2015 20:00:00';

const lastReadMessageIndex = 100;

try {
  const response = await conversationsV1UserConversationApi.updateUserConversation(
    userSid,
    conversationSid,
    notificationLevel,
    lastReadTimestamp,
    lastReadMessageIndex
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


# Delete User Conversation

Delete a specific User Conversation.

```ts
async deleteUserConversation(
  userSid: string,
  conversationSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1UserConversationApi.deleteUserConversation(
    userSid,
    conversationSid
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


# Fetch User Conversation

Fetch a specific User Conversation.

```ts
async fetchUserConversation(
  userSid: string,
  conversationSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UserConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `string` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UserConversation`](../../doc/models/user-conversation.md).

## Example Usage

```ts
const userSid = 'UserSid6';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1UserConversationApi.fetchUserConversation(
    userSid,
    conversationSid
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


# List User Conversation

Retrieve a list of all User Conversations for the User.

```ts
async listUserConversation(
  userSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListUserConversationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `string` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListUserConversationResponse`](../../doc/models/list-user-conversation-response.md).

## Example Usage

```ts
const userSid = 'UserSid6';

try {
  const response = await conversationsV1UserConversationApi.listUserConversation(userSid);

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

## Example Response *(as JSON)*

```json
{
  "conversations": [],
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://conversations.twilio.com/v1/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://conversations.twilio.com/v1/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "conversations"
  }
}
```

