# nsp/1 — normative specification

**Version:** `nsp/1` · **Status:** stable · **Schema:**
[probe.schema.json](probe.schema.json)

This document is normative. The key words **MUST**, **MUST NOT**, **SHOULD**
and **MAY** are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174).

---

## 1. Scope

`nsp/1` defines the declaration of a **probe** — a capability in a closed
agent menu — and the **instance document** that groups probes. It does not
define how a host stores data or executes probe code; it defines what the host
MUST expose and enforce so that the declaration can be reviewed, validated and
trusted independently of the implementation.

There are three document shapes:

| Shape | Definition |
|---|---|
| **Instance document** | Object with `probe_format` and a `probes` array |
| **Menu** | An array of probe objects |
| **Bare probe** | One probe object, validated against `$defs/probe` |

A producer MUST emit an instance document when exporting a whole instance. A
consumer MUST accept instance documents and menus; it MAY accept a bare probe
as a convenience, validating it against the probe subschema.

## 2. Instance document

```json
{
  "$schema": "https://drolu.github.io/neuralOS/probe-format/probe.schema.json",
  "probe_format": "nsp/1",
  "name": "global-sales",
  "description": "Sales analytics instance",
  "generator": "neuralosd/3.11.22",
  "probe_count": 2,
  "instance_digest": "sha256:…",
  "probes": [ … ]
}
```

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| `probe_format` | string | MUST be `"nsp/1"` | Format version |
| `probes` | array | MUST be present | Probe objects (§3) |
| `$schema` | string | MAY | Schema URL |
| `name` | string | SHOULD | Instance name |
| `description` | string | MAY | Human description |
| `generator` | string | MAY | Producer name/version |
| `probe_count` | integer | SHOULD equal `len(probes)` | Count |
| `instance_digest` | digest | SHOULD | Digest over sorted probe digests (§6) |

A validator MUST report unknown fields; the reference validator emits them as
warnings, and as errors under `--strict`. Fields whose name begins with `x-`
are extensions and are not unknown.

A consumer MUST reject an unsupported `probe_format`; it MUST NOT silently
interpret a later version as `nsp/1`.

## 3. Probe object

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| `name` | string | MUST | Identifier matching `^[A-Za-z_][A-Za-z0-9_]*$` |
| `description` | string | MUST be non-empty | Model-facing statement of what it answers |
| `triggers` | string[] | MUST be non-empty | Routing phrases |
| `parameters` | object | MUST | Argument cage (§4) |
| `pii` | string[] | MAY | Field names masked in results |
| `conf_gate` | number 0..1 | MAY | Per-probe confidence floor |
| `min_coverage` | number 0..1 | MAY | Required presence of the best trigger |
| `tier` | string | MAY | Execution tier |
| `confirm` | boolean | MAY (default `false`) | Human confirmation before execution |
| `write` | boolean | MAY (default `false`) | Mutating probe (§5) |
| `undo` | string | write probes SHOULD | Callable name reversing one target |
| `preflight` | string | MAY | Read-only callable previewing a write |
| `risk_class` | string | MAY | Declared risk class |
| `amount_arg` | string | MAY | Parameter holding the money amount |
| `max_amount` | decimal string | MAY | Per-plan money ceiling |
| `daily_amount` | decimal string | MAY | Per-day money ceiling |
| `require_ticket` | boolean | MAY | Require a change/incident reference |
| `target_rate` | number > 0 | MAY | Token-bucket refill rate |
| `target_burst` | integer ≥ 1 | MAY | Bucket capacity |
| `digest` | digest | MAY | `sha256:<64 hex>` over §6 |

A validator MUST report unknown fields; the reference validator emits them as
warnings (errors under `--strict`). Fields prefixed `x-` are extensions, not
unknowns.

`name`, `description` and `triggers` are the routing contract. Two probes in
one instance MUST NOT share a name. Trigger lists SHOULD stay below 40
entries; duplicates within a list SHOULD be removed.

## 4. Parameters

`parameters` is a JSON Schema object:

```json
{
  "type": "object",
  "properties": {
    "region": {"type": "string", "enum": ["north", "south"]},
    "year":   {"type": "integer", "minimum": 2024, "maximum": 2030},
    "period": {"type": "string", "pattern": "q[1-4]"},
    "note":   {"type": "string", "maxLength": 200, "default": ""}
  },
  "required": ["region"]
}
```

Rules:

1. `type` MUST be `"object"`; `properties` MUST be an object; `required` MUST
   be an array of declared names without duplicates.
2. An argument not listed in `required` is optional. An optional argument
   without a `default` MUST be omitted when the question does not supply it.
3. A host MUST NOT clamp a value into its cage. A value outside the cage MUST
   be a refusal, never a substitute.
4. `default`, if present, MUST itself satisfy the argument's enum, pattern,
   range and length constraints.
5. `pattern` MUST compile in the host's regular-expression engine. If the host
   extracts with capture groups, the first group is the value; otherwise the
   whole match is.
6. Percentages (`conf_gate`, `min_coverage`) MUST be `0..1` numbers.
7. Money ceilings MUST be decimal **strings**, never binary floats. An
   `amount_arg` MUST name a declared `integer` or `number` parameter.

Canonical wire types are `string`, `integer`, `number`, `boolean`, with the
`enum`, `pattern`, `minimum`, `maximum`, `minLength` and `maxLength`
constraints. `type: "enum"` and `values` are **not** valid wire types; they are
an internal authoring spelling and MUST be converted on export.

## 5. Write governance

A probe with `"write": true` changes a target system. A host MUST enforce:

1. **No execution on ask.** A question that routes to a write probe MUST return
   a pending plan, not an applied action. Applying MUST require an explicit
   confirmation step.
2. **Deterministic identity.** The plan identifier MUST be a deterministic
   function of the probe and its arguments, so a replay is recognisably the
   same plan. Applying the same plan twice MUST NOT perform the action twice.
3. **Journal.** Plan, apply and undo events MUST be recorded. The journal
   SHOULD mask sensitive argument values.
4. **Undo.** If `undo` is present it MUST be resolvable by name in the host.
   An irreversible write SHOULD be called out in review; producers SHOULD
   declare `undo` for every reversible action.
5. **Limits.** `max_amount` and `daily_amount`, when declared, MUST be
   enforced with exact decimal arithmetic; `target_rate`/`target_burst`, when
   declared, MUST throttle against the target; `require_ticket`, when true,
   MUST refuse a plan lacking a ticket reference.
6. **Freeze.** A host SHOULD provide an operator switch that refuses all writes
   without editing the declaration.

`undo` and `preflight` are **names**, not inline code. A lambda or anonymous
callable cannot be exported, because it cannot be resolved after export.

## 6. Digests

A digest is `sha256:` followed by 64 lower-case hexadecimal characters.

- **Probe digest** — SHA-256 over the probe object with the `digest` field
  removed, serialised as canonical JSON: UTF-8, keys sorted, no insignificant
  whitespace, non-ASCII preserved.
- **Instance digest** — SHA-256 over the array of `{ "name", "digest" }`
  objects sorted by name, same canonical serialisation.

A consumer MUST recompute and compare a declared digest; a mismatch MUST be
reported as an integrity error. Digests MUST be stable across formatting and
key order, and MUST change on any semantic edit.

## 7. The ask envelope

The format defines what a probe *is*; the envelope defines what invoking one
returns. Hosts MAY add fields; these are reserved:

**A successful answer** carries:

```json
{
  "ask_id": "…", "ts": 1790000000.0,
  "question": "sales by region", "normalized": "sales by region",
  "probe": "sales_by_region", "menu_version": "…",
  "mode": "deterministic", "confidence": 0.82,
  "latency_ms": 12, "results": { … }
}
```

`results` is the probe's digest. `mode` is `deterministic` when the probe ran
without the model fallback, `model` when the fallback selected it, and
`deterministic-error` when the probe raised. `truncated`, `discarded` and
`probe_cached` MAY appear as accounting fields.

**A refusal** carries:

```json
{
  "ask_id": "…", "ts": 1790000000.0,
  "question": "…", "normalized": "…",
  "probe": null, "menu_version": "…",
  "mode": "refused", "results": null,
  "refusal_reason": "no_probe_matches",
  "error": "refused (no_probe_matches): …",
  "scores": [{"probe": "…", "score": 2.0}]
}
```

`refusal_reason` MUST be a bare token, not prose. `nsp/1` reserves:

| Token | Meaning |
|---|---|
| `no_probe_matches` | No probe owns the question |
| `below_floor` | The best match is too weak to trust |
| `ambiguous` | Two probes are indistinguishable for this question |
| `low_coverage` | The question's domain nouns are unknown to the winner |
| `dropped_filter` | The winner would ignore a filter the question named |
| `action_intent` | The question asks for an action no probe declares |
| `args_not_extractable` | A required argument is absent |
| `invalid_arguments` | Arguments violate the declaration |
| `out_of_range` | An integer is outside its declared range |
| `no_results` | The probe ran and produced nothing |
| `model_abstained` | The fallback examined the menu and declined |

`gate_version` is an integer carried by gate/dry-run and HTTP surfaces; it
names the *semantics* of refusal, not wording.

## 8. Conformance

An `nsp/1` implementation conforms when it:

1. parses all three document shapes and rejects unknown major versions;
2. validates every rule in §§2–6 and reports errors separately from warnings;
3. verifies declared digests;
4. routes only to declared probes and returns a bare-token refusal when no
   probe owns the question;
5. never executes a write probe on ask, and enforces declared write limits;
6. refuses out-of-cage arguments instead of clamping.

Test suites SHOULD cover, at minimum: a valid instance; duplicate names; an
uncompilable pattern; an inverted range; a default outside its cage; a write
without undo; a wrong digest; and an unsupported `probe_format`.

## 9. Versioning

The format version is carried in-band. Any change to required fields,
argument semantics, digest canonicalisation or reserved refusal tokens
requires a new version string. Additive optional fields MAY be introduced in
`nsp/1`; consumers MUST ignore unknown `x-` fields and MUST preserve them when
re-exporting if they claim round-trip fidelity.
