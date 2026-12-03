
# Sdk Generation Async Response

## Structure

`SdkGenerationAsyncResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `links` | [`Links`](../../doc/models/links.md) | Required | - |

## Example

```ts
import { SdkGenerationAsyncResponse } from 'apimatic-apilib';

const sdkGenerationAsyncResponse: SdkGenerationAsyncResponse = {
  id: '0194d0da-8d75-7c04-b517-6a9342b114e8',
  links: {
    status: 'https://api.apimatic.io/sdk/0194d0da-8d75-7c04-b517-6a9342b114e8/status',
    download: 'https://api.apimatic.io/sdk/0194d0da-8d75-7c04-b517-6a9342b114e8/download',
  },
};
```

