# Conversations V1 Message

```ts
const conversationsV1MessageApi = new ConversationsV1MessageApi(client);
```

## Class Name

`ConversationsV1MessageApi`

## Methods

* [Create Conversation Message](../../doc/controllers/conversations-v1-message.md#create-conversation-message)
* [List Conversation Message](../../doc/controllers/conversations-v1-message.md#list-conversation-message)
* [Update Conversation Message](../../doc/controllers/conversations-v1-message.md#update-conversation-message)
* [Delete Conversation Message](../../doc/controllers/conversations-v1-message.md#delete-conversation-message)
* [Fetch Conversation Message](../../doc/controllers/conversations-v1-message.md#fetch-conversation-message)
* [Create Service Conversation Message](../../doc/controllers/conversations-v1-message.md#create-service-conversation-message)
* [List Service Conversation Message](../../doc/controllers/conversations-v1-message.md#list-service-conversation-message)
* [Update Service Conversation Message](../../doc/controllers/conversations-v1-message.md#update-service-conversation-message)
* [Delete Service Conversation Message](../../doc/controllers/conversations-v1-message.md#delete-service-conversation-message)
* [Fetch Service Conversation Message](../../doc/controllers/conversations-v1-message.md#fetch-service-conversation-message)


# Create Conversation Message

Add a new message to the conversation

```ts
async createConversationMessage(
  conversationSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  author?: string,
  body?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  mediaSid?: string,
  contentSid?: string,
  contentVariables?: string,
  subject?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `string \| undefined` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `string \| undefined` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `string \| undefined` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `mediaSid` | `string \| undefined` | Form, Optional | The Media SID to be attached to the new Message.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^ME[0-9a-fA-F]{32}$` |
| `contentSid` | `string \| undefined` | Form, Optional | The unique ID of the multi-channel [Rich Content](https://www.twilio.com/docs/content) template, required for template-generated messages.  **Note** that if this field is set, `Body` and `MediaSid` parameters are ignored.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HX[0-9a-fA-F]{32}$` |
| `contentVariables` | `string \| undefined` | Form, Optional | A structurally valid JSON string that contains values to resolve Rich Content template variables. |
| `subject` | `string \| undefined` | Form, Optional | The subject of the message, can be up to 256 characters long. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const author = 'message author';

const body = 'Hello';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "importance": "high" }';

const mediaSid = 'MEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const contentSid = 'HXaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const contentVariables = '{"name": "John"}';

const subject = 'message subject';

try {
  const response = await conversationsV1MessageApi.createConversationMessage(
    conversationSid,
    undefined,
    author,
    body,
    dateCreated,
    dateUpdated,
    attributes,
    mediaSid,
    contentSid,
    contentVariables,
    subject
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


# List Conversation Message

Retrieve a list of all messages in the conversation

```ts
async listConversationMessage(
  conversationSid: string,
  order?: ConversationMessageOrderType,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListConversationMessageResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for messages. |
| `order` | [`ConversationMessageOrderType \| undefined`](../../doc/models/conversation-message-order-type.md) | Query, Optional | The sort order of the returned messages. Can be: `asc` (ascending) or `desc` (descending), with `asc` as the default. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListConversationMessageResponse`](../../doc/models/list-conversation-message-response.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const order = ConversationMessageOrderType.Desc;

try {
  const response = await conversationsV1MessageApi.listConversationMessage(
    conversationSid,
    order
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


# Update Conversation Message

Update an existing message in the conversation

```ts
async updateConversationMessage(
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  author?: string,
  body?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  subject?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `string \| undefined` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `string \| undefined` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `string \| undefined` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `subject` | `string \| undefined` | Form, Optional | The subject of the message, can be up to 256 characters long. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const author = 'message author';

const body = 'Hello';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "importance": "high" }';

try {
  const response = await conversationsV1MessageApi.updateConversationMessage(
    conversationSid,
    sid,
    undefined,
    author,
    body,
    dateCreated,
    dateUpdated,
    attributes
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


# Delete Conversation Message

Remove a message from the conversation

```ts
async deleteConversationMessage(
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1MessageApi.deleteConversationMessage(
    conversationSid,
    sid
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


# Fetch Conversation Message

Fetch a message from the conversation

```ts
async fetchConversationMessage(
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1MessageApi.fetchConversationMessage(
    conversationSid,
    sid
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


# Create Service Conversation Message

Add a new message to the conversation in a specific service

```ts
async createServiceConversationMessage(
  chatServiceSid: string,
  conversationSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  author?: string,
  body?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  mediaSid?: string,
  contentSid?: string,
  contentVariables?: string,
  subject?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `string \| undefined` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `string \| undefined` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `string \| undefined` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `mediaSid` | `string \| undefined` | Form, Optional | The Media SID to be attached to the new Message.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^ME[0-9a-fA-F]{32}$` |
| `contentSid` | `string \| undefined` | Form, Optional | The unique ID of the multi-channel [Rich Content](https://www.twilio.com/docs/content) template, required for template-generated messages.  **Note** that if this field is set, `Body` and `MediaSid` parameters are ignored.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HX[0-9a-fA-F]{32}$` |
| `contentVariables` | `string \| undefined` | Form, Optional | A structurally valid JSON string that contains values to resolve Rich Content template variables. |
| `subject` | `string \| undefined` | Form, Optional | The subject of the message, can be up to 256 characters long. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const author = 'message author';

const body = 'Hello';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "importance": "high" }';

const mediaSid = 'MEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const contentSid = 'HXaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const contentVariables = '{"name": "John"}';

const subject = 'message subject';

try {
  const response = await conversationsV1MessageApi.createServiceConversationMessage(
    chatServiceSid,
    conversationSid,
    undefined,
    author,
    body,
    dateCreated,
    dateUpdated,
    attributes,
    mediaSid,
    contentSid,
    contentVariables,
    subject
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


# List Service Conversation Message

Retrieve a list of all messages in the conversation

```ts
async listServiceConversationMessage(
  chatServiceSid: string,
  conversationSid: string,
  order?: ServiceConversationMessageOrderType,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceConversationMessageResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for messages. |
| `order` | [`ServiceConversationMessageOrderType \| undefined`](../../doc/models/service-conversation-message-order-type.md) | Query, Optional | The sort order of the returned messages. Can be: `asc` (ascending) or `desc` (descending), with `asc` as the default. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceConversationMessageResponse`](../../doc/models/list-service-conversation-message-response.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const order = ServiceConversationMessageOrderType.Desc;

try {
  const response = await conversationsV1MessageApi.listServiceConversationMessage(
    chatServiceSid,
    conversationSid,
    order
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


# Update Service Conversation Message

Update an existing message in the conversation

```ts
async updateServiceConversationMessage(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  author?: string,
  body?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  subject?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `string \| undefined` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `string \| undefined` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `string \| undefined` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `subject` | `string \| undefined` | Form, Optional | The subject of the message, can be up to 256 characters long. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const author = 'message author';

const body = 'Hello';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "importance": "high" }';

try {
  const response = await conversationsV1MessageApi.updateServiceConversationMessage(
    chatServiceSid,
    conversationSid,
    sid,
    undefined,
    author,
    body,
    dateCreated,
    dateUpdated,
    attributes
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


# Delete Service Conversation Message

Remove a message from the conversation

```ts
async deleteServiceConversationMessage(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1MessageApi.deleteServiceConversationMessage(
    chatServiceSid,
    conversationSid,
    sid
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


# Fetch Service Conversation Message

Fetch a message from the conversation

```ts
async fetchServiceConversationMessage(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1MessageApi.fetchServiceConversationMessage(
    chatServiceSid,
    conversationSid,
    sid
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

