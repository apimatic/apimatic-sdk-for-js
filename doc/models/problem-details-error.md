
# Problem Details Error

*This model accepts additional fields of type unknown.*

## Structure

`ProblemDetailsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Optional | - |
| `title` | `string \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `detail` | `string \| undefined` | Optional | - |
| `instance` | `string \| undefined` | Optional | - |
| `errors` | `Record<string, unknown> \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof ProblemDetailsError) {
    console.log(error.result);
  }
}
```

