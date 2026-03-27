# Accounts V1 Bulk Contacts

```ts
const accountsV1BulkContactsApi = new AccountsV1BulkContactsApi(client);
```

## Class Name

`AccountsV1BulkContactsApi`


# Create Bulk Contacts

```ts
async createBulkContacts(
  items: unknown[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<BulkContacts>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `items` | `unknown[]` | Form, Required | A list of objects where each object represents a contact's details. Each object includes the following fields: `contact_id`, which must be a string representing phone number in [E.164 format](https://www.twilio.com/docs/glossary/what-e164); `correlation_id`, a unique 32-character UUID that maps the response to the original request; `country_iso_code`, a string representing the country using the ISO format (e.g., US for the United States); and `zip_code`, a string representing the postal code. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`BulkContacts`](../../doc/models/bulk-contacts.md).

## Example Usage

```ts
const items: unknown[] = [
  '{ \\'contact_id\\': \\'+19999999999\\', \\'correlation_id\\': \\'ad388b5a46b33b874b0d41f7226db2eh\\', \\'country_iso_code\\': \\'US\\', \\'zip_code\\': \\'12345\\' }',
  '{ \\'contact_id\\': \\'+19\\', \\'correlation_id\\': \\'02520cfa6c432f0e3ec3a38c122d428a\\', \\'country_iso_code\\': \\'US\\', \\'zip_code\\': \\'12345\\' }'
];

try {
  const response = await accountsV1BulkContactsApi.createBulkContacts(items);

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

