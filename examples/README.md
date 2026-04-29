# WorkProof Examples

Three example WorkProof documents demonstrating the schema across
different professional contexts.

| File | Persona | Demonstrates |
|---|---|---|
| `senior-engineer.json` | Senior frontend engineer with employer attestation | High confidence scores (0.85+), employer attestation, production-scale execution depth |
| `recent-graduate.json` | CS graduate from UC Berkeley | Lower confidence scores (0.45–0.65) with high growth velocity, university attestation, academic evidence type |
| `continuous-learner.json` | Cloud engineer transitioning into MLOps | Verified certifications (Microsoft Azure), course evidence type, no employer attestation |

## Validating examples

All examples conform to `schema/v0.1.json`. Validate with any JSON Schema
validator:

```bash
npx ajv-cli validate -s schema/v0.1.json -d examples/senior-engineer.json
```

## Adding new examples

PRs welcome for examples covering additional personas — bootcamp
graduates, career changers, niche specialists, etc. Each example should
be realistic and demonstrate at least one feature not covered by existing
examples.
