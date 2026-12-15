# JSON Schema

**Format:** `nsp/1` · **Draft:** JSON Schema 2020-12

The machine-readable contract is published alongside this page:

- [`probe.schema.json`](probe.schema.json) — the full instance schema
- Canonical URL: `https://drolu.github.io/neuralOS/probe-format/probe.schema.json`

The schema validates an **instance document**. A bare probe is validated with
the `$defs/probe` subschema; a menu is an array of that subschema.

## What it enforces

The schema enforces structure and value ranges:

- `probe_format` MUST equal `"nsp/1"`;
- names, non-empty descriptions and non-empty trigger arrays;
- `parameters` as an object with typed properties and unique `required` names;
- argument types (`string`, `integer`, `number`, `boolean`) and their
  constraints (`enum`, `pattern`, `minimum`, `maximum`, `minLength`,
  `maxLength`);
- governance bounds (`conf_gate`/`min_coverage` in `0..1`, positive rate and
  burst, decimal-string amounts);
- digest syntax.

It does **not** enforce the semantic rules that need interpretation: pattern
compilation, a default inside its own cage, an undo name resolving to a
callable, duplicate probe names, or digest equality. Those are checked by the
reference validator:

```bash
neuralosd spec validate ./instance --strict --json
```

## Validating with Python

```python
import json, jsonschema

schema = json.load(open("probe.schema.json"))
doc = json.load(open("probe_spec.json"))
jsonschema.validate(doc, schema)       # structure
```

Then run the semantic validator (or implement the equivalent):

```bash
neuralosd spec validate ./instance --strict
```

## Generating the schema

The schema is not hand-maintained. The reference runtime generates it from the
same module that canonicalises and validates probes, so the document and the
validator cannot drift:

```bash
neuralosd spec schema --out probe.schema.json
```

## Extensions

Implementations MAY carry extension fields whose names begin with `x-` at the
instance, probe or argument level. The schema permits them; consumers that do
not understand an extension MUST ignore it. Extensions MUST NOT change the
meaning of a core field.
