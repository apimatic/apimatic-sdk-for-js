
# Unauthorized Response Error

*This model accepts additional fields of type unknown.*

## Structure

`UnauthorizedResponseError`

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
  if (error instanceof UnauthorizedResponseError) {
    console.log(error.result);
  }
}
```

