# Conversations V1 Conversation

```ts
const conversationsV1ConversationApi = new ConversationsV1ConversationApi(client);
```

## Class Name

`ConversationsV1ConversationApi`

## Methods

* [Create Conversation](../../doc/controllers/conversations-v1-conversation.md#create-conversation)
* [List Conversation](../../doc/controllers/conversations-v1-conversation.md#list-conversation)
* [Update Conversation](../../doc/controllers/conversations-v1-conversation.md#update-conversation)
* [Delete Conversation](../../doc/controllers/conversations-v1-conversation.md#delete-conversation)
* [Fetch Conversation](../../doc/controllers/conversations-v1-conversation.md#fetch-conversation)
* [Create Service Conversation](../../doc/controllers/conversations-v1-conversation.md#create-service-conversation)
* [List Service Conversation](../../doc/controllers/conversations-v1-conversation.md#list-service-conversation)
* [Update Service Conversation](../../doc/controllers/conversations-v1-conversation.md#update-service-conversation)
* [Delete Service Conversation](../../doc/controllers/conversations-v1-conversation.md#delete-service-conversation)
* [Fetch Service Conversation](../../doc/controllers/conversations-v1-conversation.md#fetch-service-conversation)


# Create Conversation

Create a new conversation in your account's default service

```ts
async createConversation(
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  uniqueName?: string,
  dateCreated?: string,
  dateUpdated?: string,
  messagingServiceSid?: string,
  attributes?: string,
  state?: ConversationState,
  timersInactive?: string,
  timersClosed?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Conversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `string \| undefined` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `state` | [`ConversationState \| undefined`](../../doc/models/conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```ts
const friendlyName = 'friendly_name';

const uniqueName = 'unique_name';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const attributes = '{ "topic": "feedback" }';

const state = ConversationState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

try {
  const response = await conversationsV1ConversationApi.createConversation(
    undefined,
    friendlyName,
    uniqueName,
    dateCreated,
    dateUpdated,
    messagingServiceSid,
    attributes,
    state,
    timersInactive,
    timersClosed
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


# List Conversation

Retrieve a list of conversations in your account's default service

```ts
async listConversation(
  startDate?: string,
  endDate?: string,
  state?: ConversationState,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListConversationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `string \| undefined` | Query, Optional | Specifies the beginning of the date range for filtering Conversations based on their creation date. Conversations that were created on or after this date will be included in the results. The date must be in ISO8601 format, specifically starting at the beginning of the specified date (YYYY-MM-DDT00:00:00Z), for precise filtering. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `endDate` | `string \| undefined` | Query, Optional | Defines the end of the date range for filtering conversations by their creation date. Only conversations that were created on or before this date will appear in the results.  The date must be in ISO8601 format, specifically capturing up to the end of the specified date (YYYY-MM-DDT23:59:59Z), to ensure that conversations from the entire end day are included. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `state` | [`ConversationState \| undefined`](../../doc/models/conversation-state.md) | Query, Optional | State for sorting and filtering list of Conversations. Can be `active`, `inactive` or `closed` |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListConversationResponse`](../../doc/models/list-conversation-response.md).

## Example Usage

```ts
try {
  const response = await conversationsV1ConversationApi.listConversation();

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


# Update Conversation

Update an existing conversation in your account's default service

```ts
async updateConversation(
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  messagingServiceSid?: string,
  state?: ConversationState,
  timersInactive?: string,
  timersClosed?: string,
  uniqueName?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Conversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `state` | [`ConversationState \| undefined`](../../doc/models/conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `uniqueName` | `string \| undefined` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```ts
const sid = 'Sid8';

const friendlyName = 'friendly_name';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "topic": "feedback" }';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaab';

const state = ConversationState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

const uniqueName = 'unique_name';

try {
  const response = await conversationsV1ConversationApi.updateConversation(
    sid,
    undefined,
    friendlyName,
    dateCreated,
    dateUpdated,
    attributes,
    messagingServiceSid,
    state,
    timersInactive,
    timersClosed,
    uniqueName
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


# Delete Conversation

Remove a conversation from your account's default service

```ts
async deleteConversation(
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await conversationsV1ConversationApi.deleteConversation(sid);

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


# Fetch Conversation

Fetch a conversation from your account's default service

```ts
async fetchConversation(
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Conversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await conversationsV1ConversationApi.fetchConversation(sid);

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


# Create Service Conversation

Create a new conversation in your service

```ts
async createServiceConversation(
  chatServiceSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  uniqueName?: string,
  attributes?: string,
  messagingServiceSid?: string,
  dateCreated?: string,
  dateUpdated?: string,
  state?: ServiceConversationState,
  timersInactive?: string,
  timersClosed?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `string \| undefined` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `state` | [`ServiceConversationState \| undefined`](../../doc/models/service-conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const friendlyName = 'friendly_name';

const uniqueName = 'unique_name';

const attributes = '{ "topic": "feedback" }';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const state = ServiceConversationState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

try {
  const response = await conversationsV1ConversationApi.createServiceConversation(
    chatServiceSid,
    undefined,
    friendlyName,
    uniqueName,
    attributes,
    messagingServiceSid,
    dateCreated,
    dateUpdated,
    state,
    timersInactive,
    timersClosed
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


# List Service Conversation

Retrieve a list of conversations in your service

```ts
async listServiceConversation(
  chatServiceSid: string,
  startDate?: string,
  endDate?: string,
  state?: ServiceConversationState,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceConversationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `startDate` | `string \| undefined` | Query, Optional | Specifies the beginning of the date range for filtering Conversations based on their creation date. Conversations that were created on or after this date will be included in the results. The date must be in ISO8601 format, specifically starting at the beginning of the specified date (YYYY-MM-DDT00:00:00Z), for precise filtering. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `endDate` | `string \| undefined` | Query, Optional | Defines the end of the date range for filtering conversations by their creation date. Only conversations that were created on or before this date will appear in the results.  The date must be in ISO8601 format, specifically capturing up to the end of the specified date (YYYY-MM-DDT23:59:59Z), to ensure that conversations from the entire end day are included. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `state` | [`ServiceConversationState \| undefined`](../../doc/models/service-conversation-state.md) | Query, Optional | State for sorting and filtering list of Conversations. Can be `active`, `inactive` or `closed` |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceConversationResponse`](../../doc/models/list-service-conversation-response.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

try {
  const response = await conversationsV1ConversationApi.listServiceConversation(chatServiceSid);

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


# Update Service Conversation

Update an existing conversation in your service

```ts
async updateServiceConversation(
  chatServiceSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  messagingServiceSid?: string,
  state?: ServiceConversationState,
  timersInactive?: string,
  timersClosed?: string,
  uniqueName?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `state` | [`ServiceConversationState \| undefined`](../../doc/models/service-conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `uniqueName` | `string \| undefined` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const sid = 'Sid8';

const friendlyName = 'friendly_name';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "topic": "feedback" }';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaab';

const state = ServiceConversationState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

const uniqueName = 'unique_name';

try {
  const response = await conversationsV1ConversationApi.updateServiceConversation(
    chatServiceSid,
    sid,
    undefined,
    friendlyName,
    dateCreated,
    dateUpdated,
    attributes,
    messagingServiceSid,
    state,
    timersInactive,
    timersClosed,
    uniqueName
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


# Delete Service Conversation

Remove a conversation from your service

```ts
async deleteServiceConversation(
  chatServiceSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const sid = 'Sid8';

try {
  const response = await conversationsV1ConversationApi.deleteServiceConversation(
    chatServiceSid,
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


# Fetch Service Conversation

Fetch a conversation from your service

```ts
async fetchServiceConversation(
  chatServiceSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const sid = 'Sid8';

try {
  const response = await conversationsV1ConversationApi.fetchServiceConversation(
    chatServiceSid,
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

