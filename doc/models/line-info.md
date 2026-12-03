
# Line Info

*This model accepts additional fields of type unknown.*

## Structure

`LineInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startLineNumber` | `number` | Required | - |
| `startLinePosition` | `number` | Required | - |
| `endLineNumber` | `number` | Required | - |
| `endLinePosition` | `number` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LineInfo } from 'apimatic-apilib';

const lineInfo: LineInfo = {
  startLineNumber: 162,
  startLinePosition: 6,
  endLineNumber: 142,
  endLinePosition: 74,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

