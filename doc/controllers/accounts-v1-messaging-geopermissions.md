# Accounts V1 Messaging Geopermissions

```ts
const accountsV1MessagingGeopermissionsApi = new AccountsV1MessagingGeopermissionsApi(client);
```

## Class Name

`AccountsV1MessagingGeopermissionsApi`

## Methods

* [Update Messaging Geopermissions](../../doc/controllers/accounts-v1-messaging-geopermissions.md#update-messaging-geopermissions)
* [Fetch Messaging Geopermissions](../../doc/controllers/accounts-v1-messaging-geopermissions.md#fetch-messaging-geopermissions)


# Update Messaging Geopermissions

Manage Geo Permissions for each country.

```ts
async updateMessagingGeopermissions(
  permissions: unknown[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<MsgGeopermissions>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `permissions` | `unknown[]` | Form, Required | A list of objects where each object represents the Geo Permission to be updated. Each object contains the following fields: `country_code`, unique code for each country of Geo Permission; `type`, permission type of the Geo Permission i.e. country; `enabled`, configure true for enabling the Geo Permission, false for disabling the Geo Permission. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MsgGeopermissions`](../../doc/models/msg-geopermissions.md).

## Example Usage

```ts
const permissions: unknown[] = [
  '{ \\'country_code\\':  \\'IN\\', \\'type\\':  \\'country\\',  \\'enabled\\':  false }',
  '{ \\'country_code\\':  \\'PK\\', \\'type\\':  \\'country\\',  \\'enabled\\':  true }'
];

try {
  const response = await accountsV1MessagingGeopermissionsApi.updateMessagingGeopermissions(permissions);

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


# Fetch Messaging Geopermissions

Manage Geo Permissions for each country.

```ts
async fetchMessagingGeopermissions(
  countryCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MsgGeopermissions>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `string \| undefined` | Query, Optional | The country code to filter the geo permissions. If provided, only the geo permission for the specified country will be returned. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MsgGeopermissions`](../../doc/models/msg-geopermissions.md).

## Example Usage

```ts
const countryCode = 'IN,PK,US';

try {
  const response = await accountsV1MessagingGeopermissionsApi.fetchMessagingGeopermissions(countryCode);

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

