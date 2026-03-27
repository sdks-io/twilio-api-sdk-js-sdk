# Conversations V1 Participant

```ts
const conversationsV1ParticipantApi = new ConversationsV1ParticipantApi(client);
```

## Class Name

`ConversationsV1ParticipantApi`

## Methods

* [Create Conversation Participant](../../doc/controllers/conversations-v1-participant.md#create-conversation-participant)
* [List Conversation Participant](../../doc/controllers/conversations-v1-participant.md#list-conversation-participant)
* [Update Conversation Participant](../../doc/controllers/conversations-v1-participant.md#update-conversation-participant)
* [Delete Conversation Participant](../../doc/controllers/conversations-v1-participant.md#delete-conversation-participant)
* [Fetch Conversation Participant](../../doc/controllers/conversations-v1-participant.md#fetch-conversation-participant)
* [Create Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#create-service-conversation-participant)
* [List Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#list-service-conversation-participant)
* [Update Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#update-service-conversation-participant)
* [Delete Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#delete-service-conversation-participant)
* [Fetch Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#fetch-service-conversation-participant)


# Create Conversation Participant

Add a new participant to the conversation

```ts
async createConversationParticipant(
  conversationSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  identity?: string,
  messagingBindingAddress?: string,
  messagingBindingProxyAddress?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  messagingBindingProjectedAddress?: string,
  roleSid?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `identity` | `string \| undefined` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the Conversations SDK to communicate. Limited to 256 characters. |
| `messagingBindingAddress` | `string \| undefined` | Form, Optional | The address of the participant's device, e.g. a phone or WhatsApp number. Together with the Proxy address, this determines a participant uniquely. This field (with proxy_address) is only null when the participant is interacting from an SDK endpoint (see the 'identity' field). |
| `messagingBindingProxyAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number (or WhatsApp number) that the participant is in contact with. This field, together with participant address, is only null when the participant is interacting from an SDK endpoint (see the 'identity' field). |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingBindingProjectedAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. Communication mask for the Conversation participant with Identity. |
| `roleSid` | `string \| undefined` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const identity = 'IDENTITY';

const messagingBindingAddress = '+15558675310';

const messagingBindingProxyAddress = '+15017122661';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "role": "driver" }';

const messagingBindingProjectedAddress = '+15017122661';

const roleSid = 'RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

try {
  const response = await conversationsV1ParticipantApi.createConversationParticipant(
    conversationSid,
    undefined,
    identity,
    messagingBindingAddress,
    messagingBindingProxyAddress,
    dateCreated,
    dateUpdated,
    attributes,
    messagingBindingProjectedAddress,
    roleSid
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


# List Conversation Participant

Retrieve a list of all participants of the conversation

```ts
async listConversationParticipant(
  conversationSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListConversationParticipantResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for participants. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListConversationParticipantResponse`](../../doc/models/list-conversation-participant-response.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1ParticipantApi.listConversationParticipant(conversationSid);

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


# Update Conversation Participant

Update an existing participant in the conversation

```ts
async updateConversationParticipant(
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  roleSid?: string,
  messagingBindingProxyAddress?: string,
  messagingBindingProjectedAddress?: string,
  identity?: string,
  lastReadMessageIndex?: number | null,
  lastReadTimestamp?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `roleSid` | `string \| undefined` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `messagingBindingProxyAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that the participant is in contact with. 'null' value will remove it. |
| `messagingBindingProjectedAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. 'null' value will remove it. |
| `identity` | `string \| undefined` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the Conversations SDK to communicate. Limited to 256 characters. |
| `lastReadMessageIndex` | `number \| null \| undefined` | Form, Optional | Index of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `lastReadTimestamp` | `string \| undefined` | Form, Optional | Timestamp of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "role": "driver" }';

const roleSid = 'RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const messagingBindingProjectedAddress = '+15017122661';

try {
  const response = await conversationsV1ParticipantApi.updateConversationParticipant(
    conversationSid,
    sid,
    undefined,
    dateCreated,
    dateUpdated,
    attributes,
    roleSid,
    undefined,
    messagingBindingProjectedAddress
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


# Delete Conversation Participant

Remove a participant from the conversation

```ts
async deleteConversationParticipant(
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1ParticipantApi.deleteConversationParticipant(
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


# Fetch Conversation Participant

Fetch a participant of the conversation

```ts
async fetchConversationParticipant(
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Alternatively, you can pass a Participant's `identity` rather than the SID. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```ts
const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1ParticipantApi.fetchConversationParticipant(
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


# Create Service Conversation Participant

Add a new participant to the conversation in a specific service

```ts
async createServiceConversationParticipant(
  chatServiceSid: string,
  conversationSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  identity?: string,
  messagingBindingAddress?: string,
  messagingBindingProxyAddress?: string,
  dateCreated?: string,
  dateUpdated?: string,
  attributes?: string,
  messagingBindingProjectedAddress?: string,
  roleSid?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `identity` | `string \| undefined` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the [Conversation SDK](https://www.twilio.com/docs/conversations/sdk-overview) to communicate. Limited to 256 characters. |
| `messagingBindingAddress` | `string \| undefined` | Form, Optional | The address of the participant's device, e.g. a phone or WhatsApp number. Together with the Proxy address, this determines a participant uniquely. This field (with `proxy_address`) is only null when the participant is interacting from an SDK endpoint (see the `identity` field). |
| `messagingBindingProxyAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number (or WhatsApp number) that the participant is in contact with. This field, together with participant address, is only null when the participant is interacting from an SDK endpoint (see the `identity` field). |
| `dateCreated` | `string \| undefined` | Form, Optional | The date on which this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date on which this resource was last updated. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set `{}` will be returned. |
| `messagingBindingProjectedAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. |
| `roleSid` | `string \| undefined` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const identity = 'IDENTITY';

const messagingBindingAddress = '+15558675310';

const messagingBindingProxyAddress = '+15017122661';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "role": "driver" }';

const messagingBindingProjectedAddress = '+15017122661';

const roleSid = 'RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

try {
  const response = await conversationsV1ParticipantApi.createServiceConversationParticipant(
    chatServiceSid,
    conversationSid,
    undefined,
    identity,
    messagingBindingAddress,
    messagingBindingProxyAddress,
    dateCreated,
    dateUpdated,
    attributes,
    messagingBindingProjectedAddress,
    roleSid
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


# List Service Conversation Participant

Retrieve a list of all participants of the conversation

```ts
async listServiceConversationParticipant(
  chatServiceSid: string,
  conversationSid: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceConversationParticipantResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for participants. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceConversationParticipantResponse`](../../doc/models/list-service-conversation-participant-response.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

try {
  const response = await conversationsV1ParticipantApi.listServiceConversationParticipant(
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


# Update Service Conversation Participant

Update an existing participant in the conversation

```ts
async updateServiceConversationParticipant(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  dateCreated?: string,
  dateUpdated?: string,
  identity?: string,
  attributes?: string,
  roleSid?: string,
  messagingBindingProxyAddress?: string,
  messagingBindingProjectedAddress?: string,
  lastReadMessageIndex?: number | null,
  lastReadTimestamp?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `dateCreated` | `string \| undefined` | Form, Optional | The date on which this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date on which this resource was last updated. |
| `identity` | `string \| undefined` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the [Conversation SDK](https://www.twilio.com/docs/conversations/sdk-overview) to communicate. Limited to 256 characters. |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set `{}` will be returned. |
| `roleSid` | `string \| undefined` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `messagingBindingProxyAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that the participant is in contact with. 'null' value will remove it. |
| `messagingBindingProjectedAddress` | `string \| undefined` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. 'null' value will remove it. |
| `lastReadMessageIndex` | `number \| null \| undefined` | Form, Optional | Index of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `lastReadTimestamp` | `string \| undefined` | Form, Optional | Timestamp of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const attributes = '{ "role": "driver" }';

const roleSid = 'RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const messagingBindingProjectedAddress = '+15017122661';

try {
  const response = await conversationsV1ParticipantApi.updateServiceConversationParticipant(
    chatServiceSid,
    conversationSid,
    sid,
    undefined,
    dateCreated,
    dateUpdated,
    undefined,
    attributes,
    roleSid,
    undefined,
    messagingBindingProjectedAddress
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


# Delete Service Conversation Participant

Remove a participant from the conversation

```ts
async deleteServiceConversationParticipant(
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
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. |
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
  const response = await conversationsV1ParticipantApi.deleteServiceConversationParticipant(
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


# Fetch Service Conversation Participant

Fetch a participant of the conversation

```ts
async fetchServiceConversationParticipant(
  chatServiceSid: string,
  conversationSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationParticipant>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `string` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `string` | Template, Required | A 34 character string that uniquely identifies this resource. Alternatively, you can pass a Participant's `identity` rather than the SID. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const conversationSid = 'ConversationSid0';

const sid = 'Sid8';

try {
  const response = await conversationsV1ParticipantApi.fetchServiceConversationParticipant(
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

