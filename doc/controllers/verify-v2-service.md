# Verify V2 Service

```ts
const verifyV2ServiceApi = new VerifyV2ServiceApi(client);
```

## Class Name

`VerifyV2ServiceApi`


# Create Service

Create a new Verification Service.

```ts
async createService(
  friendlyName: string,
  codeLength?: number,
  lookupEnabled?: boolean,
  skipSmsToLandlines?: boolean,
  dtmfInputRequired?: boolean,
  ttsName?: string,
  psd2Enabled?: boolean,
  doNotShareWarningEnabled?: boolean,
  customCodeEnabled?: boolean,
  pushIncludeDate?: boolean,
  pushApnCredentialSid?: string,
  pushFcmCredentialSid?: string,
  totpIssuer?: string,
  totpTimeStep?: number,
  totpCodeLength?: number,
  totpSkew?: number,
  defaultTemplateSid?: string,
  whatsappMsgServiceSid?: string,
  whatsappFrom?: string,
  passkeysRelyingPartyId?: string,
  passkeysRelyingPartyName?: string,
  passkeysRelyingPartyOrigins?: string,
  passkeysAuthenticatorAttachment?: string,
  passkeysDiscoverableCredentials?: string,
  passkeysUserVerification?: string,
  verifyEventSubscriptionEnabled?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Service2>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `friendlyName` | `string` | Form, Required | A descriptive string that you create to describe the verification service. It can be up to 32 characters long. **This value should not contain PII.** |
| `codeLength` | `number \| undefined` | Form, Optional | The length of the verification code to generate. Must be an integer value between 4 and 10, inclusive. |
| `lookupEnabled` | `boolean \| undefined` | Form, Optional | Whether to perform a lookup with each verification started and return info about the phone number. |
| `skipSmsToLandlines` | `boolean \| undefined` | Form, Optional | Whether to skip sending SMS verifications to landlines. Requires `lookup_enabled`. |
| `dtmfInputRequired` | `boolean \| undefined` | Form, Optional | Whether to ask the user to press a number before delivering the verify code in a phone call. |
| `ttsName` | `string \| undefined` | Form, Optional | The name of an alternative text-to-speech service to use in phone calls. Applies only to TTS languages. |
| `psd2Enabled` | `boolean \| undefined` | Form, Optional | Whether to pass PSD2 transaction parameters when starting a verification. |
| `doNotShareWarningEnabled` | `boolean \| undefined` | Form, Optional | Whether to add a security warning at the end of an SMS verification body. Disabled by default and applies only to SMS. Example SMS body: `Your AppName verification code is: 1234. Don’t share this code with anyone; our employees will never ask for the code` |
| `customCodeEnabled` | `boolean \| undefined` | Form, Optional | Whether to allow sending verifications with a custom code instead of a randomly generated one. |
| `pushIncludeDate` | `boolean \| undefined` | Form, Optional | Optional configuration for the Push factors. If true, include the date in the Challenge's response. Otherwise, the date is omitted from the response. See [Challenge](https://www.twilio.com/docs/verify/api/challenge) resource’s details parameter for more info. Default: false. **Deprecated** do not use this parameter. This timestamp value is the same one as the one found in `date_created`, please use that one instead. |
| `pushApnCredentialSid` | `string \| undefined` | Form, Optional | Optional configuration for the Push factors. Set the APN Credential for this service. This will allow to send push notifications to iOS devices. See [Credential Resource](https://www.twilio.com/docs/notify/api/credential-resource)<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `pushFcmCredentialSid` | `string \| undefined` | Form, Optional | Optional configuration for the Push factors. Set the FCM Credential for this service. This will allow to send push notifications to Android devices. See [Credential Resource](https://www.twilio.com/docs/notify/api/credential-resource)<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CR[0-9a-fA-F]{32}$` |
| `totpIssuer` | `string \| undefined` | Form, Optional | Optional configuration for the TOTP factors. Set TOTP Issuer for this service. This will allow to configure the issuer of the TOTP URI. Defaults to the service friendly name if not provided. |
| `totpTimeStep` | `number \| undefined` | Form, Optional | Optional configuration for the TOTP factors. Defines how often, in seconds, are TOTP codes generated. i.e, a new TOTP code is generated every time_step seconds. Must be between 20 and 60 seconds, inclusive. Defaults to 30 seconds |
| `totpCodeLength` | `number \| undefined` | Form, Optional | Optional configuration for the TOTP factors. Number of digits for generated TOTP codes. Must be between 3 and 8, inclusive. Defaults to 6 |
| `totpSkew` | `number \| undefined` | Form, Optional | Optional configuration for the TOTP factors. The number of time-steps, past and future, that are valid for validation of TOTP codes. Must be between 0 and 2, inclusive. Defaults to 1 |
| `defaultTemplateSid` | `string \| undefined` | Form, Optional | The default message [template](https://www.twilio.com/docs/verify/api/templates). Will be used for all SMS verifications unless explicitly overriden. SMS channel only.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HJ[0-9a-fA-F]{32}$` |
| `whatsappMsgServiceSid` | `string \| undefined` | Form, Optional | The SID of the Messaging Service containing WhatsApp Sender(s) that Verify will use to send WhatsApp messages to your users.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `whatsappFrom` | `string \| undefined` | Form, Optional | The number to use as the WhatsApp Sender that Verify will use to send WhatsApp messages to your users.This WhatsApp Sender must be associated with a Messaging Service SID. |
| `passkeysRelyingPartyId` | `string \| undefined` | Form, Optional | The Relying Party ID for Passkeys. This is the domain of your application, e.g. `example.com`. It is used to identify your application when creating Passkeys. |
| `passkeysRelyingPartyName` | `string \| undefined` | Form, Optional | The Relying Party Name for Passkeys. This is the name of your application, e.g. `Example App`. It is used to identify your application when creating Passkeys. |
| `passkeysRelyingPartyOrigins` | `string \| undefined` | Form, Optional | The Relying Party Origins for Passkeys. This is the origin of your application, e.g. `login.example.com,www.example.com`. It is used to identify your application when creating Passkeys, it can have multiple origins split by `,`. |
| `passkeysAuthenticatorAttachment` | `string \| undefined` | Form, Optional | The Authenticator Attachment for Passkeys. This is the type of authenticator that will be used to create Passkeys. It can be empty or it can have the values `platform`, `cross-platform` or `any`. |
| `passkeysDiscoverableCredentials` | `string \| undefined` | Form, Optional | Indicates whether credentials must be discoverable by the authenticator. It can be empty or it can have the values `required`, `preferred` or `discouraged`. |
| `passkeysUserVerification` | `string \| undefined` | Form, Optional | The User Verification for Passkeys. This is the type of user verification that will be used to create Passkeys. It can be empty or it can have the values `required`, `preferred` or `discouraged`. |
| `verifyEventSubscriptionEnabled` | `boolean \| undefined` | Form, Optional | Whether to allow verifications from the service to reach the stream-events sinks if configured |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Service2`](../../doc/models/service-2.md).

## Example Usage

```ts
const friendlyName = 'name';

const codeLength = 4;

const lookupEnabled = false;

const skipSmsToLandlines = false;

const dtmfInputRequired = false;

const ttsName = 'name';

const psd2Enabled = false;

const doNotShareWarningEnabled = false;

const customCodeEnabled = true;

const pushApnCredentialSid = 'CRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const totpIssuer = 'test-issuer';

const totpTimeStep = 30;

const totpCodeLength = 3;

const totpSkew = 2;

const defaultTemplateSid = 'HJaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const verifyEventSubscriptionEnabled = false;

try {
  const response = await verifyV2ServiceApi.createService(
    friendlyName,
    codeLength,
    lookupEnabled,
    skipSmsToLandlines,
    dtmfInputRequired,
    ttsName,
    psd2Enabled,
    doNotShareWarningEnabled,
    customCodeEnabled,
    undefined,
    pushApnCredentialSid,
    undefined,
    totpIssuer,
    totpTimeStep,
    totpCodeLength,
    totpSkew,
    defaultTemplateSid,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    verifyEventSubscriptionEnabled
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

