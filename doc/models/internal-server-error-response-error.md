
# Internal Server Error Response Error

*This model accepts additional fields of type unknown.*

## Structure

`InternalServerErrorResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof InternalServerErrorResponseError) {
    console.log(error.result);
  }
}
```

