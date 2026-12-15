# Conformance vectors

**Format:** `nsp/1` · **Reference suite:**
`tests/test_probe_format.py` in the neuralOSd repository

A specification is only a standard if nonconformance is detectable. These
vectors are the minimum a validation suite should exercise. Levels follow the
reference validator: an **error** fails validation; a **warning** is reported
and fails only under strict mode.

## Valid document

A minimal instance with one probe, a caged enum and no writes:

```json
{
  "probe_format": "nsp/1",
  "probes": [{
    "name": "sales_by_region",
    "description": "Total sales for one region",
    "triggers": ["sales by region"],
    "parameters": {
      "type": "object",
      "properties": {"region": {"type": "string", "enum": ["north", "south"]}},
      "required": ["region"]
    },
    "write": false,
    "confirm": false
  }]
}
```

Expected: **valid**.

## Invalid and warning vectors

| Vector | Mutation | Expected |
|---|---|---|
| Duplicate names | Two probes named `sales_by_region` | `error probe_name_duplicate` |
| Bad pattern | `"pattern": "("` | `error pattern_compile` |
| Inverted range | `"minimum": 9, "maximum": 1` | `error range_inverted` |
| Default outside enum | `"enum": ["a"], "default": "b"` | `error default_outside_enum` |
| Default out of range | `"minimum": 2, "default": 1` | `error default_out_of_range` |
| Required unknown | `"required": ["missing"]` | `error required_unknown` |
| Write without undo | `"write": true`, no `undo` | `warning write_without_undo` |
| Governance on read | `"risk_class": "x"`, `"write": false` | `warning governance_on_read` |
| Unknown field | `"colour": "blue"` | `warning unknown_probe_key` |
| Mixed enum types | `"enum": ["a", 1]` | `warning enum_mixed` |
| Edited after export | Change a trigger, keep the old `digest` | `error digest_mismatch` |
| Unsupported version | `"probe_format": "nsp/2"` | `error probe_format_unsupported` |
| Parameters not an object | `"parameters": "none"` | `error parameters_not_object` |

## Running the reference suite

```bash
neuralosd spec validate ./instance --strict --json
```

The semantic validator checks what JSON Schema cannot: regex compilation,
defaults inside their own cage, duplicate names, write references, and digest
equality. A third-party implementation is conformant when it produces the
same **error/warning class** for these vectors (message wording is free).

## What is not a vector

Values inside a probe's result are data, not format: a result that changes
shape is caught by the runtime's `shapes`/`eval` checks, not by `nsp/1`.
Routing quality (whether a trigger is *good*) is likewise out of scope; the
trigger-collision linter handles it.
