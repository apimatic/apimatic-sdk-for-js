
# Sdk Scope

What the generation produces. When it is not sent, only the SDK is generated.

## Enumeration

`SdkScope`

## Fields

| Name | Description |
|  --- | --- |
| `Sdk` | The SDK only |
| `SdkAndTests` | The SDK with its tests project |
| `Tests` | The tests project only, to lay over an SDK generated earlier |

## Example

```ts
import { SdkScope } from 'apimatic-apilib';

const sdkScope = SdkScope.SdkAndTests;
```

