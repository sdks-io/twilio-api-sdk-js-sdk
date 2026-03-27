# Conversations V1 Address Configuration

```ts
const conversationsV1AddressConfigurationApi = new ConversationsV1AddressConfigurationApi(client);
```

## Class Name

`ConversationsV1AddressConfigurationApi`

## Methods

* [List Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#list-configuration-address)
* [Create Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#create-configuration-address)
* [Fetch Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#fetch-configuration-address)
* [Update Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#update-configuration-address)
* [Delete Configuration Address](../../doc/controllers/conversations-v1-address-configuration.md#delete-configuration-address)


# List Configuration Address

Retrieve a list of address configurations for an account

```ts
async listConfigurationAddress(
  type?: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListConfigurationAddressResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Query, Optional | Filter the address configurations by its type. This value can be one of: `whatsapp`, `sms`. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListConfigurationAddressResponse`](../../doc/models/list-configuration-address-response.md).

## Example Usage

```ts
const type = 'sms';

try {
  const response = await conversationsV1AddressConfigurationApi.listConfigurationAddress(type);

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


# Create Configuration Address

Create a new address configuration

```ts
async createConfigurationAddress(
  type: ConfigurationAddressType,
  address: string,
  friendlyName?: string,
  autoCreationEnabled?: boolean,
  autoCreationType?: ConfigurationAddressAutoCreationType,
  autoCreationConversationServiceSid?: string,
  autoCreationWebhookUrl?: string,
  autoCreationWebhookMethod?: ConfigurationAddressMethod,
  autoCreationWebhookFilters?: string[],
  autoCreationStudioFlowSid?: string,
  autoCreationStudioRetryCount?: number,
  addressCountry?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConfigurationAddress>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`ConfigurationAddressType`](../../doc/models/configuration-address-type.md) | Form, Required | Type of Address, value can be `whatsapp` or `sms`. |
| `address` | `string` | Form, Required | The unique address to be configured. The address can be a whatsapp address or phone number |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this configuration, limited to 256 characters. Optional. |
| `autoCreationEnabled` | `boolean \| undefined` | Form, Optional | Enable/Disable auto-creating conversations for messages to this address |
| `autoCreationType` | [`ConfigurationAddressAutoCreationType \| undefined`](../../doc/models/configuration-address-auto-creation-type.md) | Form, Optional | - |
| `autoCreationConversationServiceSid` | `string \| undefined` | Form, Optional | Conversation Service for the auto-created conversation. If not set, the conversation is created in the default service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `autoCreationWebhookUrl` | `string \| undefined` | Form, Optional | For type `webhook`, the url for the webhook request. |
| `autoCreationWebhookMethod` | [`ConfigurationAddressMethod \| undefined`](../../doc/models/configuration-address-method.md) | Form, Optional | - |
| `autoCreationWebhookFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. Values can be any of the following: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onConversationUpdated`, `onConversationStateUpdated`, `onConversationRemoved`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onDeliveryUpdated` |
| `autoCreationStudioFlowSid` | `string \| undefined` | Form, Optional | For type `studio`, the studio flow SID where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `autoCreationStudioRetryCount` | `number \| undefined` | Form, Optional | For type `studio`, number of times to retry the webhook request |
| `addressCountry` | `string \| undefined` | Form, Optional | An ISO 3166-1 alpha-2n country code which the address belongs to. This is currently only applicable to short code addresses. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```ts
const type = ConfigurationAddressType.Sms;

const address = '+37256123457';

const friendlyName = 'My Test Configuration';

const autoCreationEnabled = true;

const autoCreationType = ConfigurationAddressAutoCreationType.Webhook;

const autoCreationConversationServiceSid = 'ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const autoCreationWebhookUrl = 'https://example.com';

const autoCreationWebhookMethod = ConfigurationAddressMethod.Post;

const autoCreationWebhookFilters: string[] = [
  'onParticipantAdded',
  'onMessageAdded'
];

const addressCountry = 'CA';

try {
  const response = await conversationsV1AddressConfigurationApi.createConfigurationAddress(
    type,
    address,
    friendlyName,
    autoCreationEnabled,
    autoCreationType,
    autoCreationConversationServiceSid,
    autoCreationWebhookUrl,
    autoCreationWebhookMethod,
    autoCreationWebhookFilters,
    undefined,
    undefined,
    addressCountry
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


# Fetch Configuration Address

Fetch an address configuration

```ts
async fetchConfigurationAddress(
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConfigurationAddress>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await conversationsV1AddressConfigurationApi.fetchConfigurationAddress(sid);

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


# Update Configuration Address

Update an existing address configuration

```ts
async updateConfigurationAddress(
  sid: string,
  friendlyName?: string,
  autoCreationEnabled?: boolean,
  autoCreationType?: ConfigurationAddressAutoCreationType,
  autoCreationConversationServiceSid?: string,
  autoCreationWebhookUrl?: string,
  autoCreationWebhookMethod?: ConfigurationAddressMethod,
  autoCreationWebhookFilters?: string[],
  autoCreationStudioFlowSid?: string,
  autoCreationStudioRetryCount?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ConfigurationAddress>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |
| `friendlyName` | `string \| undefined` | Form, Optional | The human-readable name of this configuration, limited to 256 characters. Optional. |
| `autoCreationEnabled` | `boolean \| undefined` | Form, Optional | Enable/Disable auto-creating conversations for messages to this address |
| `autoCreationType` | [`ConfigurationAddressAutoCreationType \| undefined`](../../doc/models/configuration-address-auto-creation-type.md) | Form, Optional | - |
| `autoCreationConversationServiceSid` | `string \| undefined` | Form, Optional | Conversation Service for the auto-created conversation. If not set, the conversation is created in the default service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `autoCreationWebhookUrl` | `string \| undefined` | Form, Optional | For type `webhook`, the url for the webhook request. |
| `autoCreationWebhookMethod` | [`ConfigurationAddressMethod \| undefined`](../../doc/models/configuration-address-method.md) | Form, Optional | - |
| `autoCreationWebhookFilters` | `string[] \| undefined` | Form, Optional | The list of events, firing webhook event for this Conversation. Values can be any of the following: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onConversationUpdated`, `onConversationStateUpdated`, `onConversationRemoved`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onDeliveryUpdated` |
| `autoCreationStudioFlowSid` | `string \| undefined` | Form, Optional | For type `studio`, the studio flow SID where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `autoCreationStudioRetryCount` | `number \| undefined` | Form, Optional | For type `studio`, number of times to retry the webhook request |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ConfigurationAddress`](../../doc/models/configuration-address.md).

## Example Usage

```ts
const sid = 'Sid8';

const friendlyName = 'My Test Configuration Updated';

const autoCreationEnabled = false;

const autoCreationType = ConfigurationAddressAutoCreationType.Studio;

const autoCreationStudioFlowSid = 'FWaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const autoCreationStudioRetryCount = 3;

try {
  const response = await conversationsV1AddressConfigurationApi.updateConfigurationAddress(
    sid,
    friendlyName,
    autoCreationEnabled,
    autoCreationType,
    undefined,
    undefined,
    undefined,
    undefined,
    autoCreationStudioFlowSid,
    autoCreationStudioRetryCount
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


# Delete Configuration Address

Remove an existing address configuration

```ts
async deleteConfigurationAddress(
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The SID of the Address Configuration resource. This value can be either the `sid` or the `address` of the configuration |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await conversationsV1AddressConfigurationApi.deleteConfigurationAddress(sid);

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

