
# Webhook

*This model accepts additional fields of type unknown.*

## Structure

`Webhook`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `string \| null \| undefined` | Optional | The unique string that we created to identify the Webhook resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^YW[0-9a-fA-F]{32}$` |
| `serviceSid` | `string \| null \| undefined` | Optional | The unique SID identifier of the Service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^VA[0-9a-fA-F]{32}$` |
| `accountSid` | `string \| null \| undefined` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Service resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` |
| `friendlyName` | `string \| null \| undefined` | Optional | The string that you assigned to describe the webhook. **This value should not contain PII.** |
| `eventTypes` | `string[] \| null \| undefined` | Optional | The array of events that this Webhook is subscribed to. Possible event types: `*, factor.deleted, factor.created, factor.verified, challenge.approved, challenge.denied` |
| `status` | [`WebhookEnumStatus \| undefined`](../../doc/models/webhook-enum-status.md) | Optional | The webhook status. Default value is `enabled`. One of: `enabled` or `disabled` |
| `version` | [`WebhookEnumVersion \| undefined`](../../doc/models/webhook-enum-version.md) | Optional | The webhook version. Default value is `v2` which includes all the latest fields. Version `v1` is legacy and may be removed in the future. |
| `webhookUrl` | `string \| null \| undefined` | Optional | The URL associated with this Webhook. |
| `webhookMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Optional | The method to be used when calling the webhook's URL. |
| `dateCreated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was created specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `dateUpdated` | `string \| null \| undefined` | Optional | The date and time in GMT when the resource was last updated specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `url` | `string \| null \| undefined` | Optional | The absolute URL of the Webhook resource. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "sid": "sid2",
  "service_sid": "service_sid6",
  "account_sid": "account_sid2",
  "friendly_name": "friendly_name8",
  "event_types": [
    "event_types4",
    "event_types5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

