
# Bucket

*This model accepts additional fields of type unknown.*

## Structure

`Bucket`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string \| null \| undefined` | Optional | A 34 character string that uniquely identifies this Bucket.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^BL[0-9a-fA-F]{32}$` |
| `rateLimitSid` | `string \| null \| undefined` | Optional | The Twilio-provided string that uniquely identifies the Rate Limit resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RK[0-9a-fA-F]{32}$` |
| `serviceSid` | `string \| null \| undefined` | Optional | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) the resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Rate Limit resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `max` | `number \| undefined` | Optional | Maximum number of requests permitted in during the interval.<br><br>**Default**: `0` |
| `interval` | `number \| undefined` | Optional | Number of seconds that the rate limit will be enforced over.<br><br>**Default**: `0` |
| `dateCreated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was created specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was last updated specified in [RFC 2822](https://www.ietf.org/rfc/rfc2822.txt) format. |
| `url` | `string \| null \| undefined` | Optional | The URL of this resource. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "max": 0,
  "interval": 0,
  "sid": "sid6",
  "rate_limit_sid": "rate_limit_sid0",
  "service_sid": "service_sid0",
  "account_sid": "account_sid8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

