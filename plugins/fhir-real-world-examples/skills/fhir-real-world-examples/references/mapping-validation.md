# Mapping, provenance, and validation

## Per-example provenance

Use stable relative paths so the package can be moved or shared. Include a record like this beside each example (adapt the format to the project):

```yaml
example_id: EX-001
proposal_id: GAP-001
target:
  canonical: <resolved IG or base resource canonical>
  version: <exact version>
  fhir_version: <exact release>
sources:
  - source_id: SRC-001
    url: <original public URL>
    location: <PDF page/table or HTML section>
    accessed_on: <YYYY-MM-DD>
    local_copy: <relative path or not redistributed>
artifacts:
  - <relative generated file path>
review_status: draft
```

For every clinically meaningful or required generated field, map its value to a source location or an explicit synthetic/modeling decision. Shared boilerplate decisions can be recorded once and referenced by each example.

| FHIR path | Value/meaning | Source ID and location | Classification | Decision or uncertainty |
| --- | --- | --- | --- | --- |

Classifications: source fact, terminology mapping, modeling inference, synthetic addition, unknown/not represented. A source-backed numerical value with a model-selected LOINC code needs both entries or an explanation that distinguishes them. Do not call an entire resource "source-derived" when most of its identity and lifecycle were synthesized.

If one resource file may be shared alone, its adjacent provenance file must identify that resource and retain the source URL. A top-level link that becomes detached from copied files is insufficient. Use project-approved narrative or FHIR Provenance when appropriate; do not force a new extension into an unrelated profile. Document AI generation separately from the original report authorship.

## FHIR decisions that need explicit review

- An IG can constrain workflow while leaving clinical result profiles to another guide.
- Verify release-specific field names and cardinalities; do not mix R4, R4B, R5, or later definitions.
- Bindings and code displays need verification; do not silently substitute a concept that changes analyte, method, specimen, or scale.
- Reference intervals and blank flags are facts as printed. A blank flag is not automatically an explicit normal interpretation.
- A PDF's `0000` or date-only stamp may be a placeholder. Do not invent exact instants or offsets. FHIR instant requires timezone-aware precision; if required source detail is absent, omit an optional instant or label any synthetic completion.
- Event completion and authorization completion can involve different actors and separate updates. A final snapshot is not evidence of both real events.
- Result groups, panels, specimen identifiers, and amended versions require source-specific interpretation.

## Validation record

At minimum, state each check as pass, fail, partial, or not run with evidence:

| Check | Evidence |
| --- | --- |
| Source fidelity | Page/table check against values, units, ranges, times, flags, cases. |
| Syntax | Parser result for each generated file. |
| References | Resolution within the chosen Bundle or explicit external targets; duplicates and unresolved references. |
| Profile | Validator version, exact FHIR/IG dependencies, command and OperationOutcome. |
| Terminology | Server/cache/offline status; bindings and units actually checked, unresolved codes. |
| Workflow | Actor ownership, sequence consistency, synthetic assumptions. |
| Publication build | Applicable IG Publisher result, or not run with reason. |

The validator's exit code alone is insufficient: inspect the OperationOutcome. `-tx n/a` means live terminology validation did not run. `-allow-example-urls true` is for fictional example domains, not a bypass for clinical constraints. Retain warnings and separate tool-loading failure from instance validation failure.

When generating multiple examples, validate each distinct instance/profile combination or the complete generated corpus. Do not report one passing Bundle as validation of unvalidated variants. Reference checks and profile checks do not establish source fidelity or clinical plausibility.
