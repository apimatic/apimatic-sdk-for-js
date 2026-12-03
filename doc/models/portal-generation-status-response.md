
# Portal Generation Status Response

## Structure

`PortalGenerationStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`Status`](../../doc/models/status.md) | Required | - |
| `errors` | `Record<string, unknown> \| undefined` | Optional | - |

## Example

```ts
import { PortalGenerationStatusResponse, Status } from 'apimatic-apilib';

const portalGenerationStatusResponse: PortalGenerationStatusResponse = {
  status: Status.InProgress,
};
```

