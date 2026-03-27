# Verify V2 Verification Check

```ts
const verifyV2VerificationCheckApi = new VerifyV2VerificationCheckApi(client);
```

## Class Name

`VerifyV2VerificationCheckApi`


# Create Verification Check

challenge a specific Verification Check.

```ts
async createVerificationCheck(
  serviceSid: string,
  code?: string,
  to?: string,
  verificationSid?: string,
  amount?: string,
  payee?: string,
  snaClientToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<VerificationCheck>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceSid` | `string` | Template, Required | The SID of the verification [Service](https://www.twilio.com/docs/verify/api/service) to create the resource under.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `code` | `string \| undefined` | Form, Optional | The 4-10 character string being verified. |
| `to` | `string \| undefined` | Form, Optional | The phone number or [email](https://www.twilio.com/docs/verify/email) to verify. Either this parameter or the `verification_sid` must be specified. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `verificationSid` | `string \| undefined` | Form, Optional | A SID that uniquely identifies the Verification Check. Either this parameter or the `to` phone number/[email](https://www.twilio.com/docs/verify/email) must be specified.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VE[0-9a-fA-F]{32}$` |
| `amount` | `string \| undefined` | Form, Optional | The amount of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `payee` | `string \| undefined` | Form, Optional | The payee of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `snaClientToken` | `string \| undefined` | Form, Optional | A sna client token received in sna url invocation response needs to be passed in Verification Check request and should match to get successful response. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`VerificationCheck`](../../doc/models/verification-check.md).

## Example Usage

```ts
const serviceSid = 'ServiceSid8';

const code = '1234';

const to = '+15017122661';

const verificationSid = 'VEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const amount = '€39.99';

const payee = 'Acme Inc.';

try {
  const response = await verifyV2VerificationCheckApi.createVerificationCheck(
    serviceSid,
    code,
    to,
    verificationSid,
    amount,
    payee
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
  "sid": "VEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "service_sid": "VAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "to": "+15017122661",
  "channel": "sms",
  "status": "approved",
  "valid": true,
  "amount": null,
  "payee": null,
  "sna_attempts_error_codes": [],
  "date_created": "2015-07-30T20:00:00Z",
  "date_updated": "2015-07-30T20:00:00Z"
}
```

