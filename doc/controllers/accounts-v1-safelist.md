# Accounts V1 Safelist

```ts
const accountsV1SafelistApi = new AccountsV1SafelistApi(client);
```

## Class Name

`AccountsV1SafelistApi`

## Methods

* [Create Safelist](../../doc/controllers/accounts-v1-safelist.md#create-safelist)
* [Fetch Safelist](../../doc/controllers/accounts-v1-safelist.md#fetch-safelist)
* [Delete Safelist](../../doc/controllers/accounts-v1-safelist.md#delete-safelist)


# Create Safelist

Add a new phone number or phone number 1k prefix to SafeList.

```ts
async createSafelist(
  phoneNumber: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Safelist>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumber` | `string` | Form, Required | The phone number or phone number 1k prefix to be added in SafeList. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Safelist`](../../doc/models/safelist.md).

## Example Usage

```ts
const phoneNumber = '+18001234567';

try {
  const response = await accountsV1SafelistApi.createSafelist(phoneNumber);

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
  "sid": "GNaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "phone_number": "+18001234567"
}
```


# Fetch Safelist

Check if a phone number or phone number 1k prefix exists in SafeList.

```ts
async fetchSafelist(
  phoneNumber?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Safelist>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumber` | `string \| undefined` | Query, Optional | The phone number or phone number 1k prefix to be fetched from SafeList. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Safelist`](../../doc/models/safelist.md).

## Example Usage

```ts
const phoneNumber = '+18001234567';

try {
  const response = await accountsV1SafelistApi.fetchSafelist(phoneNumber);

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
  "sid": "GNaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "phone_number": "+18001234567"
}
```


# Delete Safelist

Remove a phone number or phone number 1k prefix from SafeList.

```ts
async deleteSafelist(
  phoneNumber?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumber` | `string \| undefined` | Query, Optional | The phone number or phone number 1k prefix to be removed from SafeList. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const phoneNumber = '+18001234567';

try {
  const response = await accountsV1SafelistApi.deleteSafelist(phoneNumber);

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

