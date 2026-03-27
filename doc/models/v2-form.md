
# V2 Form

*This model accepts additional fields of type unknown.*

## Structure

`V2Form`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `formType` | [`FormEnumFormTypes \| undefined`](../../doc/models/form-enum-form-types.md) | Optional | The Type of this Form. Currently only `form-push` is supported. |
| `forms` | `unknown \| null \| undefined` | Optional | Object that contains the available forms for this type. This available forms are given in the standard [JSON Schema](https://json-schema.org/) format |
| `formMeta` | `unknown \| null \| undefined` | Optional | Additional information for the available forms for this type. E.g. The separator string used for `binding` in a Factor push. |
| `url` | `string \| null \| undefined` | Optional | The URL to access the forms for this type. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "form_type": "form-push",
  "forms": {
    "key1": "val1",
    "key2": "val2"
  },
  "form_meta": {
    "key1": "val1",
    "key2": "val2"
  },
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

