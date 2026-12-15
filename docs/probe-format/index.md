# Probe Format — nsp/1

**Status:** stable · **Version:** `nsp/1` · **Schema:**
[probe.schema.json](probe.schema.json)

A neuralOS agent does not answer with free-form generated text. It selects one
**probe** — a named, trigger-routed, argument-caged capability over a data
source — and the probe's code produces the answer. The model picks; the
runtime verifies; the code answers.

The **neuralOS Probe Format** (`nsp/1`) is the portable JSON declaration of
that capability: everything a reviewer, a CI job, a signing workflow, an MCP
host or a non-Python runtime needs to know about a probe, without importing
its data layer.

```json
{
  "probe_format": "nsp/1",
  "probes": [
    {
      "name": "sales_by_region",
      "description": "Total sales for one region",
      "triggers": ["sales by region", "revenue by region"],
      "parameters": {
        "type": "object",
        "properties": {
          "region": {"type": "string", "enum": ["north", "south"]}
        },
        "required": ["region"]
      },
      "write": false,
      "confirm": false
    }
  ]
}
```

## Why a format, not just a convention

A closed probe menu is only as trustworthy as its declaration. If triggers,
argument cages and write limits live in code that a reviewer cannot see, the
"closed" claim is unverifiable. `nsp/1` makes the declaration:

- **portable** — a JSON document, independent of Python;
- **reviewable** — every trigger, bound and governance field is visible;
- **diffable** — an edit to a trigger or a ceiling changes a digest;
- **signable** — per-probe and instance digests pin exactly what was approved;
- **validatable** — a schema plus semantic checks, runnable in CI;
- **interoperable** — the same parameters feed OpenAPI and MCP clients.

The format is a strict superset of the classic `needle_menu.json` entry, so
existing menus are already `nsp/1` documents (with the governance fields they
did not previously have). This is the same move a PLC made when ladder logic
was standardised: the program stopped being vendor folklore and became a
portable, inspectable artifact.

## In this section

- **[Specification](specification.md)** — the normative field-by-field
  definition, parameter rules, write governance and the ask/refusal envelope.
- **[JSON Schema](schema.md)** — the machine-readable contract and how to
  validate against it.

## Validation and export

The reference implementation is the `neuralosd` runtime:

```bash
neuralosd spec validate ./instance --strict --json
neuralosd spec export   ./instance --out probe_spec.json
neuralosd spec schema   --out probe.schema.json
```

`validate` exits 1 on errors (and, with `--strict`, on warnings), making it a
CI gate. `export` emits the canonical document with digests. `schema` prints
the JSON Schema that this site also publishes.

A conforming implementation must reject a `probe_format` it does not know
rather than interpret it optimistically.
