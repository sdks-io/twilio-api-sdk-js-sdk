# Conversations V1 Conversation with Participants

```ts
const conversationsV1ConversationWithParticipantsApi = new ConversationsV1ConversationWithParticipantsApi(client);
```

## Class Name

`ConversationsV1ConversationWithParticipantsApi`

## Methods

* [Create Conversation with Participants](../../doc/controllers/conversations-v1-conversation-with-participants.md#create-conversation-with-participants)
* [Create Service Conversation with Participants](../../doc/controllers/conversations-v1-conversation-with-participants.md#create-service-conversation-with-participants)


# Create Conversation with Participants

Create a new conversation with the list of participants in your account's default service

```ts
async createConversationWithParticipants(
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  uniqueName?: string,
  dateCreated?: string,
  dateUpdated?: string,
  messagingServiceSid?: string,
  attributes?: string,
  state?: ConversationWithParticipantsState,
  timersInactive?: string,
  timersClosed?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  participant?: string[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConversationWithParticipants>>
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
| `state` | [`ConversationWithParticipantsState \| undefined`](../../doc/models/conversation-with-participants-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `participant` | `string[] \| undefined` | Form, Optional | The participant to be added to the conversation in JSON format. The JSON object attributes are as parameters in [Participant Resource](https://www.twilio.com/docs/conversations/api/conversation-participant-resource). The maximum number of participants that can be added in a single request is 10. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConversationWithParticipants`](../../doc/models/conversation-with-participants.md).

## Example Usage

```ts
const friendlyName = 'friendly_name';

const uniqueName = 'unique_name';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const attributes = '{ "topic": "feedback" }';

const state = ConversationWithParticipantsState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

try {
  const response = await conversationsV1ConversationWithParticipantsApi.createConversationWithParticipants(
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


# Create Service Conversation with Participants

Create a new conversation with the list of participants in your account's default service

```ts
async createServiceConversationWithParticipants(
  chatServiceSid: string,
  xTwilioWebhookEnabled?: ChannelWebhookEnabledType,
  friendlyName?: string,
  uniqueName?: string,
  dateCreated?: string,
  dateUpdated?: string,
  messagingServiceSid?: string,
  attributes?: string,
  state?: ServiceConversationWithParticipantsState,
  timersInactive?: string,
  timersClosed?: string,
  bindingsEmailAddress?: string,
  bindingsEmailName?: string,
  participant?: string[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<ServiceConversationWithParticipants>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `string` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType \| undefined`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `string \| undefined` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `dateCreated` | `string \| undefined` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `string \| undefined` | Form, Optional | The date that this resource was last updated. |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `attributes` | `string \| undefined` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `state` | [`ServiceConversationWithParticipantsState \| undefined`](../../doc/models/service-conversation-with-participants-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `string \| undefined` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `string \| undefined` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `string \| undefined` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `participant` | `string[] \| undefined` | Form, Optional | The participant to be added to the conversation in JSON format. The JSON object attributes are as parameters in [Participant Resource](https://www.twilio.com/docs/conversations/api/conversation-participant-resource). The maximum number of participants that can be added in a single request is 10. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ServiceConversationWithParticipants`](../../doc/models/service-conversation-with-participants.md).

## Example Usage

```ts
const chatServiceSid = 'ChatServiceSid4';

const friendlyName = 'friendly_name';

const uniqueName = 'unique_name';

const dateCreated = '12/16/2015 22:18:37';

const dateUpdated = '12/16/2015 22:18:38';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const attributes = '{ "topic": "feedback" }';

const state = ServiceConversationWithParticipantsState.Inactive;

const timersInactive = 'PT1M';

const timersClosed = 'PT10M';

const participant: string[] = [
  '{ "identity": "user1" }',
  '{ "identity": "user2" }'
];

try {
  const response = await conversationsV1ConversationWithParticipantsApi.createServiceConversationWithParticipants(
    chatServiceSid,
    undefined,
    friendlyName,
    uniqueName,
    dateCreated,
    dateUpdated,
    messagingServiceSid,
    attributes,
    state,
    timersInactive,
    timersClosed,
    undefined,
    undefined,
    participant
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

