# Notify V1 Service

```ts
const notifyV1ServiceApi = new NotifyV1ServiceApi(client);
```

## Class Name

`NotifyV1ServiceApi`

## Methods

* [Create Service](../../doc/controllers/notify-v1-service.md#create-service)
* [List Service](../../doc/controllers/notify-v1-service.md#list-service)
* [Delete Service](../../doc/controllers/notify-v1-service.md#delete-service)
* [Fetch Service](../../doc/controllers/notify-v1-service.md#fetch-service)
* [Update Service](../../doc/controllers/notify-v1-service.md#update-service)


# Create Service

```ts
async createService(
  friendlyName?: string,
  apnCredentialSid?: string,
  gcmCredentialSid?: string,
  messagingServiceSid?: string,
  facebookMessengerPageId?: string,
  defaultApnNotificationProtocolVersion?: string,
  defaultGcmNotificationProtocolVersion?: string,
  fcmCredentialSid?: string,
  defaultFcmNotificationProtocolVersion?: string,
  logEnabled?: boolean,
  alexaSkillId?: string,
  defaultAlexaNotificationProtocolVersion?: string,
  deliveryCallbackUrl?: string,
  deliveryCallbackEnabled?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Service1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `friendlyName` | `string \| undefined` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |
| `apnCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for APN Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `gcmCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for GCM Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The SID of the [Messaging Service](https://www.twilio.com/docs/sms/quickstart#messaging-services) to use for SMS Bindings. This parameter must be set in order to send SMS notifications.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `facebookMessengerPageId` | `string \| undefined` | Form, Optional | Deprecated. |
| `defaultApnNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending APNS notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `defaultGcmNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending GCM notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `fcmCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for FCM Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `defaultFcmNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending FCM notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `logEnabled` | `boolean \| undefined` | Form, Optional | Whether to log notifications. Can be: `true` or `false` and the default is `true`. |
| `alexaSkillId` | `string \| undefined` | Form, Optional | Deprecated. |
| `defaultAlexaNotificationProtocolVersion` | `string \| undefined` | Form, Optional | Deprecated. |
| `deliveryCallbackUrl` | `string \| undefined` | Form, Optional | URL to send delivery status callback. |
| `deliveryCallbackEnabled` | `boolean \| undefined` | Form, Optional | Callback configuration that enables delivery callbacks, default false |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Service1`](../../doc/models/service-1.md).

## Example Usage

```ts
const friendlyName = 'friendly_name';

const apnCredentialSid = 'CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const facebookMessengerPageId = '4';

const defaultApnNotificationProtocolVersion = '3';

const defaultGcmNotificationProtocolVersion = '3';

const defaultFcmNotificationProtocolVersion = '3';

const logEnabled = true;

const deliveryCallbackUrl = 'Hello';

const deliveryCallbackEnabled = true;

try {
  const response = await notifyV1ServiceApi.createService(
    friendlyName,
    apnCredentialSid,
    undefined,
    messagingServiceSid,
    facebookMessengerPageId,
    defaultApnNotificationProtocolVersion,
    defaultGcmNotificationProtocolVersion,
    undefined,
    defaultFcmNotificationProtocolVersion,
    logEnabled,
    undefined,
    undefined,
    deliveryCallbackUrl,
    deliveryCallbackEnabled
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
  "sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "733c7f0f-6541-42ec-84ce-e2ae1cac588c",
  "date_created": "2016-03-09T20:22:31Z",
  "date_updated": "2016-03-09T20:22:31Z",
  "apn_credential_sid": null,
  "gcm_credential_sid": null,
  "fcm_credential_sid": null,
  "messaging_service_sid": "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "facebook_messenger_page_id": "4",
  "alexa_skill_id": null,
  "default_apn_notification_protocol_version": "3",
  "default_gcm_notification_protocol_version": "3",
  "default_fcm_notification_protocol_version": "3",
  "default_alexa_notification_protocol_version": "3",
  "log_enabled": true,
  "delivery_callback_url": "Hello",
  "delivery_callback_enabled": true,
  "url": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "links": {
    "bindings": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Bindings",
    "notifications": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Notifications",
    "segments": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Segments",
    "users": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users"
  }
}
```


# List Service

```ts
async listService(
  friendlyName?: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListServiceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `friendlyName` | `string \| undefined` | Query, Optional | The string that identifies the Service resources to read. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListServiceResponse`](../../doc/models/list-service-response.md).

## Example Usage

```ts
try {
  const response = await notifyV1ServiceApi.listService();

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
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://notify.twilio.com/v1/Services?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://notify.twilio.com/v1/Services?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "services"
  },
  "services": [
    {
      "sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "friendly_name": "733c7f0f-6541-42ec-84ce-e2ae1cac588c",
      "date_created": "2016-03-09T20:22:31Z",
      "date_updated": "2016-03-09T20:22:31Z",
      "apn_credential_sid": null,
      "gcm_credential_sid": null,
      "fcm_credential_sid": null,
      "messaging_service_sid": "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "facebook_messenger_page_id": "4",
      "alexa_skill_id": null,
      "default_apn_notification_protocol_version": "3",
      "default_gcm_notification_protocol_version": "3",
      "default_fcm_notification_protocol_version": "3",
      "default_alexa_notification_protocol_version": "3",
      "log_enabled": true,
      "delivery_callback_url": "Hello",
      "delivery_callback_enabled": true,
      "url": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "links": {
        "bindings": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Bindings",
        "notifications": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Notifications",
        "segments": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Segments",
        "users": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users"
      }
    }
  ]
}
```


# Delete Service

```ts
async deleteService(
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The Twilio-provided string that uniquely identifies the Service resource to delete.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await notifyV1ServiceApi.deleteService(sid);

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


# Fetch Service

```ts
async fetchService(
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Service1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The Twilio-provided string that uniquely identifies the Service resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Service1`](../../doc/models/service-1.md).

## Example Usage

```ts
const sid = 'Sid8';

try {
  const response = await notifyV1ServiceApi.fetchService(sid);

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
  "sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "733c7f0f-6541-42ec-84ce-e2ae1cac588c",
  "date_created": "2016-03-09T20:22:31Z",
  "date_updated": "2016-03-09T20:22:31Z",
  "apn_credential_sid": null,
  "gcm_credential_sid": null,
  "fcm_credential_sid": null,
  "messaging_service_sid": "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "facebook_messenger_page_id": "4",
  "alexa_skill_id": null,
  "default_apn_notification_protocol_version": "3",
  "default_gcm_notification_protocol_version": "3",
  "default_fcm_notification_protocol_version": "3",
  "default_alexa_notification_protocol_version": "3",
  "log_enabled": true,
  "delivery_callback_url": "Hello",
  "delivery_callback_enabled": true,
  "url": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "links": {
    "bindings": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Bindings",
    "notifications": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Notifications",
    "segments": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Segments",
    "users": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users"
  }
}
```


# Update Service

```ts
async updateService(
  sid: string,
  friendlyName?: string,
  apnCredentialSid?: string,
  gcmCredentialSid?: string,
  messagingServiceSid?: string,
  facebookMessengerPageId?: string,
  defaultApnNotificationProtocolVersion?: string,
  defaultGcmNotificationProtocolVersion?: string,
  fcmCredentialSid?: string,
  defaultFcmNotificationProtocolVersion?: string,
  logEnabled?: boolean,
  alexaSkillId?: string,
  defaultAlexaNotificationProtocolVersion?: string,
  deliveryCallbackUrl?: string,
  deliveryCallbackEnabled?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Service1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string` | Template, Required | The Twilio-provided string that uniquely identifies the Service resource to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `friendlyName` | `string \| undefined` | Form, Optional | A descriptive string that you create to describe the resource. It can be up to 64 characters long. |
| `apnCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for APN Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `gcmCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for GCM Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `messagingServiceSid` | `string \| undefined` | Form, Optional | The SID of the [Messaging Service](https://www.twilio.com/docs/sms/quickstart#messaging-services) to use for SMS Bindings. This parameter must be set in order to send SMS notifications.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `facebookMessengerPageId` | `string \| undefined` | Form, Optional | Deprecated. |
| `defaultApnNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending APNS notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `defaultGcmNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending GCM notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `fcmCredentialSid` | `string \| undefined` | Form, Optional | The SID of the [Credential](https://www.twilio.com/docs/notify/api/credential-resource) to use for FCM Bindings.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `defaultFcmNotificationProtocolVersion` | `string \| undefined` | Form, Optional | The protocol version to use for sending FCM notifications. Can be overridden on a Binding by Binding basis when creating a [Binding](https://www.twilio.com/docs/notify/api/binding-resource) resource. |
| `logEnabled` | `boolean \| undefined` | Form, Optional | Whether to log notifications. Can be: `true` or `false` and the default is `true`. |
| `alexaSkillId` | `string \| undefined` | Form, Optional | Deprecated. |
| `defaultAlexaNotificationProtocolVersion` | `string \| undefined` | Form, Optional | Deprecated. |
| `deliveryCallbackUrl` | `string \| undefined` | Form, Optional | URL to send delivery status callback. |
| `deliveryCallbackEnabled` | `boolean \| undefined` | Form, Optional | Callback configuration that enables delivery callbacks, default false |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Service1`](../../doc/models/service-1.md).

## Example Usage

```ts
const sid = 'Sid8';

const friendlyName = 'friendly_name';

const apnCredentialSid = 'CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const messagingServiceSid = 'MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const facebookMessengerPageId = '4';

const defaultApnNotificationProtocolVersion = '3';

const defaultGcmNotificationProtocolVersion = '3';

const defaultFcmNotificationProtocolVersion = '3';

const logEnabled = true;

const deliveryCallbackUrl = 'Hello';

const deliveryCallbackEnabled = true;

try {
  const response = await notifyV1ServiceApi.updateService(
    sid,
    friendlyName,
    apnCredentialSid,
    undefined,
    messagingServiceSid,
    facebookMessengerPageId,
    defaultApnNotificationProtocolVersion,
    defaultGcmNotificationProtocolVersion,
    undefined,
    defaultFcmNotificationProtocolVersion,
    logEnabled,
    undefined,
    undefined,
    deliveryCallbackUrl,
    deliveryCallbackEnabled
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
  "sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "733c7f0f-6541-42ec-84ce-e2ae1cac588c",
  "date_created": "2016-03-09T20:22:31Z",
  "date_updated": "2016-03-09T20:22:31Z",
  "apn_credential_sid": null,
  "gcm_credential_sid": null,
  "fcm_credential_sid": null,
  "default_apn_notification_protocol_version": "3",
  "default_gcm_notification_protocol_version": "3",
  "default_fcm_notification_protocol_version": "3",
  "default_alexa_notification_protocol_version": "3",
  "messaging_service_sid": "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "alexa_skill_id": null,
  "facebook_messenger_page_id": "4",
  "log_enabled": true,
  "delivery_callback_url": "Hello",
  "delivery_callback_enabled": true,
  "url": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "links": {
    "bindings": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Bindings",
    "notifications": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Notifications",
    "segments": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Segments",
    "users": "https://notify.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users"
  }
}
```

