
# Validation Entry

*This model accepts additional fields of type unknown.*

## Structure

`ValidationEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string` | Required | - |
| `lineInfo` | [`LineInfo \| undefined`](../../doc/models/line-info.md) | Optional | - |
| `jsonReferencePath` | `string \| undefined` | Optional | - |
| `fileReference` | `string \| undefined` | Optional | - |
| `metadata` | `Record<string, string> \| undefined` | Optional | - |
| `ruleDocumentationReference` | `string \| undefined` | Optional | - |
| `additionalReferences` | `string[] \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ValidationEntry } from 'apimatic-apilib';

const validationEntry: ValidationEntry = {
  message: 'message2',
  lineInfo: {
    startLineNumber: 162,
    startLinePosition: 6,
    endLineNumber: 142,
    endLinePosition: 74,
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  jsonReferencePath: 'jsonReferencePath8',
  fileReference: 'fileReference0',
  metadata: {
    'key0': 'metadata9'
  },
  ruleDocumentationReference: 'ruleDocumentationReference2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

