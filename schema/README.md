# WorkProof JSON Schema

Machine-readable JSON Schema definitions for the WorkProof specification.

## Files

- `v0.1.json` — Current draft schema, JSON Schema Draft 2020-12

## Usage

### TypeScript / JavaScript

```typescript
import Ajv from 'ajv'
import addFormats from 'ajv-formats'
import schema from './schema/v0.1.json'

const ajv = new Ajv({ strict: false })
addFormats(ajv)
const validate = ajv.compile(schema)

const workproofDocument = { /* your WorkProof here */ }
const valid = validate(workproofDocument)
if (!valid) console.error(validate.errors)
```

### CLI validation

```bash
npx ajv-cli validate -s schema/v0.1.json -d examples/senior-engineer.json
```

### Python

```python
from jsonschema import validate
import json

with open('schema/v0.1.json') as f:
    schema = json.load(f)

with open('examples/senior-engineer.json') as f:
    document = json.load(f)

validate(instance=document, schema=schema)
```

## Versioning

The schema follows semantic versioning. Breaking changes increment the
major version (v1.0 → v2.0). Backward-compatible additions increment
minor (v0.1 → v0.2). The `specVersion` field in every WorkProof document
declares which version it targets.
