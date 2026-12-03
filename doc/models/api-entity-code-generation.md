
# Api Entity Code Generation

The Code Generation structure encapsulates all the  the details of an SDK generation performed against an API Entity

*This model accepts additional fields of type unknown.*

## Structure

`ApiEntityCodeGeneration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Unique Code Generation Identifier |
| `template` | [`Platforms`](../../doc/models/platforms.md) | Required | The structure contains platforms that APIMatic CodeGen can generate SDKs and Docs in.<br><br>**Default**: `Platforms.CsNetStandardLib` |
| `generatedFile` | `string` | Required | The generated SDK |
| `generatedOn` | `string` | Required | Generation Date and Time |
| `hashCode` | `string` | Required | The md5 hash of the API Description |
| `codeGenerationSource` | `string` | Required | Generation Source |
| `codeGenVersion` | `string` | Required | Generation Version |
| `success` | `boolean` | Required | Generation Status |
| `apiEntityId` | `string` | Required | Unique API Entity Identifier |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ApiEntityCodeGeneration, Platforms } from 'apimatic-apilib';

const apiEntityCodeGeneration: ApiEntityCodeGeneration = {
  id: '5be08b2d83b41d0d8cdb3289',
  template: Platforms.CsNetStandardLib,
  generatedFile: 'https://api.apimatic.io/code-generations/5be08b2d83b41d0d8cdb3289/generated-sdk',
  generatedOn: '2018-11-05T18:25:46Z',
  hashCode: '77BDA4F625EF512B336D0A77CE2BB2B6',
  codeGenerationSource: 'Api',
  codeGenVersion: '1',
  success: true,
  apiEntityId: '5be012963270e339f88005d0',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

