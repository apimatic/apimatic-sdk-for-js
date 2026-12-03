
# Bad Request Response Sdk Error

Standard JSON error response for bad requests

*This model accepts additional fields of type unknown.*

## Structure

`BadRequestResponseSdkError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string \| undefined` | Optional | Error message describing the bad request |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof BadRequestResponseSdkError) {
    console.log(error.result);
  }
}
```

