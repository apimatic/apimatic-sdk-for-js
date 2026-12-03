
# Sdk Generation Status Response

## Structure

`SdkGenerationStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`Status`](../../doc/models/status.md) | Required | - |
| `errors` | `Record<string, unknown> \| undefined` | Optional | - |

## Example

```ts
import { SdkGenerationStatusResponse, Status } from 'apimatic-apilib';

const sdkGenerationStatusResponse: SdkGenerationStatusResponse = {
  status: Status.InProgress,
};
```

