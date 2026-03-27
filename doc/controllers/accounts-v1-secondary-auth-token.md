# Accounts V1 Secondary Auth Token

```ts
const accountsV1SecondaryAuthTokenApi = new AccountsV1SecondaryAuthTokenApi(client);
```

## Class Name

`AccountsV1SecondaryAuthTokenApi`

## Methods

* [Create Secondary Auth Token](../../doc/controllers/accounts-v1-secondary-auth-token.md#create-secondary-auth-token)
* [Delete Secondary Auth Token](../../doc/controllers/accounts-v1-secondary-auth-token.md#delete-secondary-auth-token)


# Create Secondary Auth Token

Create a new secondary Auth Token

```ts
async createSecondaryAuthToken(
  requestOptions?: RequestOptions
): Promise<ApiResponse<SecondaryAuthToken>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SecondaryAuthToken`](../../doc/models/secondary-auth-token.md).

## Example Usage

```ts
try {
  const response = await accountsV1SecondaryAuthTokenApi.createSecondaryAuthToken();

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
  "date_created": "2015-07-31T04:00:00Z",
  "date_updated": "2015-07-31T04:00:00Z",
  "secondary_auth_token": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "url": "https://accounts.twilio.com/v1/AuthTokens/Secondary"
}
```


# Delete Secondary Auth Token

Delete the secondary Auth Token from your account

```ts
async deleteSecondaryAuthToken(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const response = await accountsV1SecondaryAuthTokenApi.deleteSecondaryAuthToken();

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

