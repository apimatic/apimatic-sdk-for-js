
# Portal Generation Async Response

## Structure

`PortalGenerationAsyncResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `links` | [`Links`](../../doc/models/links.md) | Required | - |

## Example

```ts
import { PortalGenerationAsyncResponse } from 'apimatic-apilib';

const portalGenerationAsyncResponse: PortalGenerationAsyncResponse = {
  id: '0194d0da-8d75-7c04-b517-6a9342b114e8',
  links: {
    status: 'https://api.apimatic.io/portal/v2/0194d0da-8d75-7c04-b517-6a9342b114e8/status',
    download: 'https://api.apimatic.io/portal/v2/0194d0da-8d75-7c04-b517-6a9342b114e8/download',
  },
};
```

