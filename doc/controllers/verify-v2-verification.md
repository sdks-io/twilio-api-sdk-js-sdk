# Verify V2 Verification

```ts
const verifyV2VerificationApi = new VerifyV2VerificationApi(client);
```

## Class Name

`VerifyV2VerificationApi`


# Create Verification

Create a new Verification using a Service

```ts
async createVerification(
  serviceSid: string,
  to: string,
  channel: string,
  customFriendlyName?: string,
  customMessage?: string,
  sendDigits?: string,
  locale?: string,
  customCode?: string,
  amount?: string,
  payee?: string,
  rateLimits?: unknown,
  channelConfiguration?: unknown,
  appHash?: string,
  templateSid?: string,
  templateCustomSubstitutions?: string,
  deviceIp?: string,
  enableSnaClientToken?: boolean,
  riskCheck?: VerificationEnumRiskCheck,
  tags?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Verification>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceSid` | `string` | Template, Required | The SID of the verification [Service](https://www.twilio.com/docs/verify/api/service) to create the resource under.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `to` | `string` | Form, Required | The phone number or [email](https://www.twilio.com/docs/verify/email) to verify. Phone numbers must be in [E.164 format](https://www.twilio.com/docs/glossary/what-e164). |
| `channel` | `string` | Form, Required | The verification method to use. One of: [`email`](https://www.twilio.com/docs/verify/email), `sms`, `whatsapp`, `call`, `sna` or `auto`. |
| `customFriendlyName` | `string \| undefined` | Form, Optional | A custom user defined friendly name that overwrites the existing one in the verification message |
| `customMessage` | `string \| undefined` | Form, Optional | The text of a custom message to use for the verification. |
| `sendDigits` | `string \| undefined` | Form, Optional | The digits to send after a phone call is answered, for example, to dial an extension. For more information, see the Programmable Voice documentation of [sendDigits](https://www.twilio.com/docs/voice/twiml/number#attributes-sendDigits). |
| `locale` | `string \| undefined` | Form, Optional | Locale will automatically resolve based on phone number country code for SMS, WhatsApp, and call channel verifications. It will fallback to English or the template’s default translation if the selected translation is not available. This parameter will override the automatic locale resolution. [See supported languages and more information here](https://www.twilio.com/docs/verify/supported-languages). |
| `customCode` | `string \| undefined` | Form, Optional | A pre-generated code to use for verification. The code can be between 4 and 10 characters, inclusive. |
| `amount` | `string \| undefined` | Form, Optional | The amount of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `payee` | `string \| undefined` | Form, Optional | The payee of the associated PSD2 compliant transaction. Requires the PSD2 Service flag enabled. |
| `rateLimits` | `unknown \| undefined` | Form, Optional | The custom key-value pairs of Programmable Rate Limits. Keys correspond to `unique_name` fields defined when [creating your Rate Limit](https://www.twilio.com/docs/verify/api/service-rate-limits). Associated value pairs represent values in the request that you are rate limiting on. You may include multiple Rate Limit values in each request. |
| `channelConfiguration` | `unknown \| undefined` | Form, Optional | [`email`](https://www.twilio.com/docs/verify/email) channel configuration in json format. The fields 'from' and 'from_name' are optional but if included the 'from' field must have a valid email address. |
| `appHash` | `string \| undefined` | Form, Optional | Your [App Hash](https://developers.google.com/identity/sms-retriever/verify#computing_your_apps_hash_string) to be appended at the end of your verification SMS body. Applies only to SMS. Example SMS body: `<#> Your AppName verification code is: 1234 He42w354ol9`. |
| `templateSid` | `string \| undefined` | Form, Optional | The message [template](https://www.twilio.com/docs/verify/api/templates). If provided, will override the default template for the Service. SMS and Voice channels only.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HJ[0-9a-fA-F]{32}$` |
| `templateCustomSubstitutions` | `string \| undefined` | Form, Optional | A stringified JSON object in which the keys are the template's special variables and the values are the variables substitutions. |
| `deviceIp` | `string \| undefined` | Form, Optional | Strongly encouraged if using the auto channel. The IP address of the client's device. If provided, it has to be a valid IPv4 or IPv6 address. |
| `enableSnaClientToken` | `boolean \| undefined` | Form, Optional | An optional Boolean value to indicate the requirement of sna client token in the SNA URL invocation response for added security. This token must match in the Verification Check request to confirm phone number verification. |
| `riskCheck` | [`VerificationEnumRiskCheck \| undefined`](../../doc/models/verification-enum-risk-check.md) | Form, Optional | Risk_check overrides Fraud Prevention measures like Fraud Guard, Geo Permissions etc per verification attempt basis, allowing Verify to block traffic considered fraudulent if enabled or bypass active protections if disabled. Can be: `enable`(default) or `disable`. For SMS channel only. |
| `tags` | `string \| undefined` | Form, Optional | A string containing a JSON map of key value pairs of tags to be recorded as metadata for the message. The object may contain up to 10 tags. Keys and values can each be up to 128 characters in length. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Verification`](../../doc/models/verification.md).

## Example Usage

```ts
const serviceSid = 'ServiceSid8';

const to = '+15017122661';

const channel = 'sms';

const customFriendlyName = 'custom_friendly_name';

const customMessage = 'custom_message';

const sendDigits = 'ww1';

const locale = 'en';

const customCode = 'custom_code';

const amount = '€39.99';

const payee = 'Acme Inc.';

const rateLimits = { 'my_rate_limit_key': 'abc' };

const channelConfiguration = { 'from': 'foo@bar.com', 'from_name': 'Bar Inc.', 'substitutions': { 'username': 'ms. baz' }, 'template_id': 'Dxxxxxxxxxx' };

const appHash = 'AAAAAAAAAAA';

const templateSid = 'HJaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const templateCustomSubstitutions = '{"AppName": "MyApp", "Contact":"12345689"}';

const deviceIp = '0.000.00.000';

const riskCheck = VerificationEnumRiskCheck.Enable;

const tags = '{"tenant_id": "12345"}';

try {
  const response = await verifyV2VerificationApi.createVerification(
    serviceSid,
    to,
    channel,
    customFriendlyName,
    customMessage,
    sendDigits,
    locale,
    customCode,
    amount,
    payee,
    rateLimits,
    channelConfiguration,
    appHash,
    templateSid,
    templateCustomSubstitutions,
    deviceIp,
    undefined,
    riskCheck,
    tags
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
    if (error instanceof V2ServicesVerifications429Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 429 | Too Many Requests | [`V2ServicesVerifications429Error`](../../doc/models/v2-services-verifications-429-error.md) |

