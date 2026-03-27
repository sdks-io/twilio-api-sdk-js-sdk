# Conversations V1 Webhook

```ts
const conversationsV1WebhookApi = new ConversationsV1WebhookApi(client);
```

## Class Name

`ConversationsV1WebhookApi`

## Methods

* [Fetch Configuration Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-configuration-webhook)
* [Update Configuration Webhook](../../doc/controllers/conversations-v1-webhook.md#update-configuration-webhook)
* [List Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#list-conversation-scoped-webhook)
* [Create Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#create-conversation-scoped-webhook)
* [Fetch Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-conversation-scoped-webhook)
* [Update Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#update-conversation-scoped-webhook)
* [Delete Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#delete-conversation-scoped-webhook)
* [Create Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#create-service-conversation-scoped-webhook)
* [List Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#list-service-conversation-scoped-webhook)
* [Update Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#update-service-conversation-scoped-webhook)
* [Delete Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#delete-service-conversation-scoped-webhook)
* [Fetch Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-service-conversation-scoped-webhook)
* [Update Service Webhook Configuration](../../doc/controllers/conversations-v1-webhook.md#update-service-webhook-configuration)
* [Fetch Service Webhook Configuration](../../doc/controllers/conversations-v1-webhook.md#fetch-service-webhook-configuration)


# Fetch Configuration Webhook

A Webhook resource manages a service-level set of callback URLs and their configuration for receiving all conversation events.

```ts
async fetchConfigurationWebhook(
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConfigurationWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConfigurationWebhook`](../../doc/models/configuration-webhook.md).

## Example Usage

```ts
try {
  const response = await conversationsV1WebhookApi.fetchConfigurationWebhook();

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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://example.com/pre",
  "post_webhook_url": "https://example.com/post",
  "method": "GET",
  "filters": [
    "onMessageSend",
    "onConversationUpdated"
  ],
  "target": "webhook",
  "url": "https://conversations.twilio.com/v1/Configuration/Webhooks"
}
```


# Update Configuration Webhook

A Webhook resource manages a service-level set of callback URLs and their configuration for receiving all conversation events.

```ts
async updateConfigurationWebhook(
  method?: string,
  filters?: string[],
  preWebhookUrl?: string,
  postWebhookUrl?: string,
  target?: ConfigurationWebhookTarget,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConfigurationWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | `string \| undefined` | Form, Optional | The HTTP method to be used when sending a webhook request. |
| `filters` | `string[] \| undefined` | Form, Optional | The list of webhook event triggers that are enabled for this Service: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onMessageAdd`, `onMessageUpdate`, `onMessageRemove`, `onConversationUpdated`, `onConversationRemoved`, `onConversationAdd`, `onConversationAdded`, `onConversationRemove`, `onConversationUpdate`, `onConversationStateUpdated`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onParticipantAdd`, `onParticipantRemove`, `onParticipantUpdate`, `onDeliveryUpdated`, `onUserAdded`, `onUserUpdate`, `onUserUpdated` |
| `preWebhookUrl` | `string \| undefined` | Form, Optional | The absolute url the pre-event webhook request should be sent to. |
| `postWebhookUrl` | `string \| undefined` | Form, Optional | The absolute url the post-event webhook request should be sent to. |
| `target` | [`ConfigurationWebhookTarget \| undefined`](../../doc/models/configuration-webhook-target.md) | Form, Optional | The routing target of the webhook. Can be ordinary or route internally to Flex |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConfigurationWebhook`](../../doc/models/configuration-webhook.md).

## Example Usage

```ts
const method = 'GET';

const filters: string[] = [
  'onConversationUpdated'
];

const preWebhookUrl = 'https://example.com/pre';

const postWebhookUrl = 'https://example.com/post';

const target = ConfigurationWebhookTarget.Webhook;

try {
  const response = await conversationsV1WebhookApi.updateConfigurationWebhook(
    method,
    filters,
    preWebhookUrl,
    postWebhookUrl,
    target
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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://example.com/pre",
  "post_webhook_url": "http://example.com/post",
  "method": "GET",
  "filters": [
    "onConversationUpdated"
  ],
  "target": "webhook",
  "url": "https://conversations.twilio.com/v1/Configuration/Webhooks"
}
```


# List Conversation Scoped Webhook

Retrieve a list of all webhooks scoped to the conversation

```ts
async listConversationScopedWebhook(
  conversationSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListConversationScopedWebhookResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 5, and the maximum is 5.<br><br>**Constraints**: `>= 1`, `<= 5` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListConversationScopedWebhookResponse`](../../doc/models/list-conversation-scoped-webhook-response.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1WebhookApi.listConversationScopedWebhook(conversationSid);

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


# Create Conversation Scoped Webhook

Create a new webhook scoped to the conversation

```ts
async createConversationScopedWebhook(
  conversationSid: string,
  target: ConversationScopedWebhookTarget,
  configurationUrl?: string,
  configurationMethod?: ConversationScopedWebhookMethod,
  configurationFilters?: string[],
  configurationTriggers?: string[],
  configurationFlowSid?: string,
  configurationReplayAfter?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `target` | [`ConversationScopedWebhookTarget`](../../doc/models/conversation-scoped-webhook-target.md) | Form, Required | The target of this webhook: `webhook`, `studio`, `trigger` |
| `configurationUrl` | `string \| undefined` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ConversationScopedWebhookMethod \| undefined`](../../doc/models/conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `string[] \| undefined` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `string \| undefined` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `configurationReplayAfter` | `number \| undefined` | Form, Optional | The message index for which and it's successors the webhook will be replayed. Not set by default |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const target = ConversationScopedWebhookTarget.Webhook;

const configurationUrl = 'https://example.com';

const configurationMethod = ConversationScopedWebhookMethod.Get;

const configurationFilters: string[] = [
  'onMessageSent',
  'onConversationDestroyed'
];

const configurationReplayAfter = 7;

try {
  const response = await conversationsV1WebhookApi.createConversationScopedWebhook(
    conversationSid,
    target,
    configurationUrl,
    configurationMethod,
    configurationFilters,
    undefined,
    undefined,
    configurationReplayAfter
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


# Fetch Conversation Scoped Webhook

Fetch the configuration of a conversation-scoped webhook

```ts
async fetchConversationScopedWebhook(
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1WebhookApi.fetchConversationScopedWebhook(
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


# Update Conversation Scoped Webhook

Update an existing conversation-scoped webhook

```ts
async updateConversationScopedWebhook(
  conversationSid: string,
  sid: string,
  configurationUrl?: string,
  configurationMethod?: ConversationScopedWebhookMethod,
  configurationFilters?: string[],
  configurationTriggers?: string[],
  configurationFlowSid?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `configurationUrl` | `string \| undefined` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ConversationScopedWebhookMethod \| undefined`](../../doc/models/conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `string[] \| undefined` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `string \| undefined` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const configurationUrl = 'https://example.com';

const configurationMethod = ConversationScopedWebhookMethod.Post;

const configurationTriggers: string[] = [
  'keyword1',
  'keyword2'
];

try {
  const response = await conversationsV1WebhookApi.updateConversationScopedWebhook(
    conversationSid,
    sid,
    configurationUrl,
    configurationMethod,
    undefined,
    configurationTriggers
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


# Delete Conversation Scoped Webhook

Remove an existing webhook scoped to the conversation

```ts
async deleteConversationScopedWebhook(
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1WebhookApi.deleteConversationScopedWebhook(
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


# Create Service Conversation Scoped Webhook

Create a new webhook scoped to the conversation in a specific service

```ts
async createServiceConversationScopedWebhook(
  chatServiceSid: string,
  conversationSid: string,
  target: ServiceConversationScopedWebhookTarget,
  configurationUrl?: string,
  configurationMethod?: ServiceConversationScopedWebhookMethod,
  configurationFilters?: string[],
  configurationTriggers?: string[],
  configurationFlowSid?: string,
  configurationReplayAfter?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `target` | [`ServiceConversationScopedWebhookTarget`](../../doc/models/service-conversation-scoped-webhook-target.md) | Form, Required | The target of this webhook: `webhook`, `studio`, `trigger` |
| `configurationUrl` | `string \| undefined` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ServiceConversationScopedWebhookMethod \| undefined`](../../doc/models/service-conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `string[] \| undefined` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `string \| undefined` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `configurationReplayAfter` | `number \| undefined` | Form, Optional | The message index for which and it's successors the webhook will be replayed. Not set by default |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const target = ServiceConversationScopedWebhookTarget.Webhook;

const configurationUrl = 'https://example.com';

const configurationMethod = ServiceConversationScopedWebhookMethod.Get;

const configurationFilters: string[] = [
  'onMessageSent',
  'onConversationDestroyed'
];

const configurationReplayAfter = 7;

try {
  const response = await conversationsV1WebhookApi.createServiceConversationScopedWebhook(
    chatServiceSid,
    conversationSid,
    target,
    configurationUrl,
    configurationMethod,
    configurationFilters,
    undefined,
    undefined,
    configurationReplayAfter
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


# List Service Conversation Scoped Webhook

Retrieve a list of all webhooks scoped to the conversation

```ts
async listServiceConversationScopedWebhook(
  chatServiceSid: string,
  conversationSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceConversationScopedWebhookResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 5, and the maximum is 5.<br><br>**Constraints**: `>= 1`, `<= 5` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceConversationScopedWebhookResponse`](../../doc/models/list-service-conversation-scoped-webhook-response.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1WebhookApi.listServiceConversationScopedWebhook(
    chatServiceSid,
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


# Update Service Conversation Scoped Webhook

Update an existing conversation-scoped webhook

```ts
async updateServiceConversationScopedWebhook(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  configurationUrl?: string,
  configurationMethod?: ServiceConversationScopedWebhookMethod,
  configurationFilters?: string[],
  configurationTriggers?: string[],
  configurationFlowSid?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `configurationUrl` | `string \| undefined` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ServiceConversationScopedWebhookMethod \| undefined`](../../doc/models/service-conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `string[] \| undefined` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `string \| undefined` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const configurationUrl = 'https://example.com';

const configurationMethod = ServiceConversationScopedWebhookMethod.Post;

const configurationTriggers: string[] = [
  'keyword1',
  'keyword2'
];

try {
  const response = await conversationsV1WebhookApi.updateServiceConversationScopedWebhook(
    chatServiceSid,
    conversationSid,
    sid,
    configurationUrl,
    configurationMethod,
    undefined,
    configurationTriggers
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


# Delete Service Conversation Scoped Webhook

Remove an existing webhook scoped to the conversation

```ts
async deleteServiceConversationScopedWebhook(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1WebhookApi.deleteServiceConversationScopedWebhook(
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


# Fetch Service Conversation Scoped Webhook

Fetch the configuration of a conversation-scoped webhook

```ts
async fetchServiceConversationScopedWebhook(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationScopedWebhook>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1WebhookApi.fetchServiceConversationScopedWebhook(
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


# Update Service Webhook Configuration

Update a specific Webhook.

```ts
async updateServiceWebhookConfiguration(
  chatServiceSid: string,
  preWebhookUrl?: string,
  postWebhookUrl?: string,
  filters?: string[],
  method?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceWebhookConfiguration>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `preWebhookUrl` | `string \| undefined` | Form, Optional | The absolute url the pre-event webhook request should be sent to. |
| `postWebhookUrl` | `string \| undefined` | Form, Optional | The absolute url the post-event webhook request should be sent to. |
| `filters` | `string[] \| undefined` | Form, Optional | The list of events that your configured webhook targets will receive. Events not configured here will not fire. Possible values are `onParticipantAdd`, `onParticipantAdded`, `onDeliveryUpdated`, `onConversationUpdated`, `onConversationRemove`, `onParticipantRemove`, `onConversationUpdate`, `onMessageAdd`, `onMessageRemoved`, `onParticipantUpdated`, `onConversationAdded`, `onMessageAdded`, `onConversationAdd`, `onConversationRemoved`, `onParticipantUpdate`, `onMessageRemove`, `onMessageUpdated`, `onParticipantRemoved`, `onMessageUpdate` or `onConversationStateUpdated`. |
| `method` | `string \| undefined` | Form, Optional | The HTTP method to be used when sending a webhook request. One of `GET` or `POST`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceWebhookConfiguration`](../../doc/models/service-webhook-configuration.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const preWebhookUrl = 'https://www.example.com/pre';

const postWebhookUrl = 'https://www.example.com/post';

const filters: string[] = [
  'onMessageRemoved',
  'onParticipantAdded'
];

const method = 'GET';

try {
  const response = await conversationsV1WebhookApi.updateServiceWebhookConfiguration(
    chatServiceSid,
    preWebhookUrl,
    postWebhookUrl,
    filters,
    method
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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "chat_service_sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://www.example.com/pre",
  "post_webhook_url": "https://www.example.com/post",
  "filters": [
    "onMessageRemoved",
    "onParticipantAdded"
  ],
  "method": "GET",
  "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Configuration/Webhooks"
}
```


# Fetch Service Webhook Configuration

Fetch a specific service webhook configuration.

```ts
async fetchServiceWebhookConfiguration(
  chatServiceSid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceWebhookConfiguration>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceWebhookConfiguration`](../../doc/models/service-webhook-configuration.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

try {
  const response = await conversationsV1WebhookApi.fetchServiceWebhookConfiguration(chatServiceSid);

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
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "chat_service_sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://www.example.com/pre",
  "post_webhook_url": "https://www.example.com/post",
  "filters": [
    "onMessageRemove",
    "onParticipantAdd"
  ],
  "method": "POST",
  "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Configuration/Webhooks"
}
```

