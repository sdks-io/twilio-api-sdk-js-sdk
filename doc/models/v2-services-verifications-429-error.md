
# V2 Services Verifications 429 Error

*This model accepts additional fields of type unknown.*

## Structure

`V2ServicesVerifications429Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `number \| undefined` | Optional | Twilio-specific error code |
| `message` | `string \| undefined` | Optional | Error message |
| `moreInfo` | `string \| undefined` | Optional | Link to Error Code References |
| `status` | `number \| undefined` | Optional | HTTP response status code |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": 0,
  "message": "message0",
  "more_info": "more_info2",
  "status": 178,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

