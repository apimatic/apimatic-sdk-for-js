
# Export Formats

The structure contains API specification formats that Transformer can convert to.

## Enumeration

`ExportFormats`

## Fields

| Name | Description |
|  --- | --- |
| `Apimatic` |  |
| `Wadl2009` |  |
| `Wsdl` |  |
| `Swagger10` |  |
| `Swagger20` |  |
| `Swaggeryaml` |  |
| `Oas3` | OpenAPI v3.0 (JSON) |
| `Openapi3Yaml` |  |
| `Apiblueprint` |  |
| `Raml` |  |
| `Raml10` |  |
| `Postman10` |  |
| `Postman20` |  |
| `Graphqlschema` |  |

## Example

```ts
import { ExportFormats } from 'apimatic-apilib';

const exportFormats = ExportFormats.Swagger20;
```

