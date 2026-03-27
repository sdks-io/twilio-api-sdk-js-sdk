
# Meta

*This model accepts additional fields of type unknown.*

## Structure

`Meta`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `firstPageUrl` | `string \| undefined` | Optional | - |
| `key` | `string \| undefined` | Optional | - |
| `nextPageUrl` | `string \| null \| undefined` | Optional | - |
| `page` | `number \| undefined` | Optional | - |
| `pageSize` | `number \| undefined` | Optional | - |
| `previousPageUrl` | `string \| null \| undefined` | Optional | - |
| `url` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "first_page_url": "first_page_url6",
  "key": "key8",
  "next_page_url": "next_page_url0",
  "page": 178,
  "page_size": 118,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

