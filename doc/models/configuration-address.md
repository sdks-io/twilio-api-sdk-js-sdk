
# Configuration Address

*This model accepts additional fields of type unknown.*

## Structure

`ConfigurationAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string \| null \| undefined` | Optional | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IG[0-9a-fA-F]{32}$` |
| `accountSid` | `string \| null \| undefined` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) the address belongs to<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `type` | `string \| null \| undefined` | Optional | Type of Address, value can be `whatsapp` or `sms`. |
| `address` | `string \| null \| undefined` | Optional | The unique address to be configured. The address can be a whatsapp address or phone number |
| `friendlyName` | `string \| null \| undefined` | Optional | The human-readable name of this configuration, limited to 256 characters. Optional. |
| `autoCreation` | `unknown \| null \| undefined` | Optional | Auto Creation configuration for the address. |
| `dateCreated` | `string \| null \| undefined` | Optional | The date that this resource was created. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date that this resource was last updated. |
| `url` | `string \| null \| undefined` | Optional | An absolute API resource URL for this address configuration. |
| `addressCountry` | `string \| null \| undefined` | Optional | An ISO 3166-1 alpha-2n country code which the address belongs to. This is currently only applicable to short code addresses. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "sid": "sid4",
  "account_sid": "account_sid8",
  "type": "type8",
  "address": "address8",
  "friendly_name": "friendly_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

