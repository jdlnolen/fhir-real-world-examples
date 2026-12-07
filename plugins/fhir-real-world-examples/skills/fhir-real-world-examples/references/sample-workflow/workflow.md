# Sample workflow: Clinical Order Workflows

This example shows how the skill turns an IG into a coverage proposal and a source-grounded FHIR artifact. It extends an existing glucose scenario with linked instances; it does not claim a new clinical scenario or a completed independent evaluation of the skill.

## 1. Start with the IG

Example invocation:

> Use $fhir-real-world-examples for Clinical Order Workflows 1.0.0-ballot. Inventory existing examples, propose useful additions that avoid duplication, find public report sources, and generate one supported example with its source references.

Target: `hl7.fhir.uv.cow#1.0.0-ballot`, FHIR R4 4.0.1, continuous build dated November 21, 2026. The package downloaded December 7 has the same SHA-256 as the package used for the earlier worked case. See [sources.json](sources.json) for exact URLs and hashes. The moving URL is not an immutable version pin; future runs must compare hashes or re-inventory changed content.

## 2. Inventory before proposing

The [IG scenario index](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/examples.html) already covers simple glucose ordering, collection-center collection, lab-initiated reflex, medication ordering/dispensing, insufficient specimen, reference-laboratory involvement, post-discharge placement, and diet hold/reactivation. These are existing scenarios, not proposed discoveries.

The downloaded ImplementationGuide definition designates nine examples: three Tasks (coordination, cancellation, authorization cancellation), one ServiceRequest, one MessageHeader, one Parameters notification, one history Bundle notification, and two actors. The package represents the actors as Basic resources. The clinical instances provide minimal points in time. The notification Bundle contains a Parameters resource; it is not a full laboratory fulfillment episode. There are no Patient, Specimen, Observation, or DiagnosticReport resource instances in this inspected package.

Nearest existing artifacts:

| Existing example | What it demonstrates |
| --- | --- |
| [Simple lab flow](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/ex1-simple-lab-order-flow.html) | Glucose ordering scenario; already establishes the clinical setting. |
| [ServiceRequest](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/ServiceRequest-cow-service-request-example.html) | Minimal glucose order with LOINC 2345-7. |
| [Coordination Task](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/Task-cow-coordination-task-example.html) | An in-progress fulfillment Task focused on the order. |
| [Specimen rejection flow](https://build.fhir.org/ig/HL7/fhir-cow-ig/en/ex5-lab-order-flow-specimen-rejected.html) | Rejection/insufficient specimen is already a narrative scenario. |

Scope limit: this sample inspects the target package and its scenario index, plus the supplied workflow narrative. It does not claim an exhaustive repository-history or dependency-example audit. Proposed novelty is limited to the inspected target corpus; a full run should inspect relevant dependency/base examples before claiming broader novelty.

## 3. Retain the proposal list

| ID | Proposed example | Existing overlap and decision | Source and feasibility | Priority/status |
| --- | --- | --- | --- | --- |
| COW-GAP-001 | Linked completed glucose order, coordination Task, specimen, report, and result | **Useful extension** of the simple flow and minimal order/Task, rather than a new clinical scenario. Adds a coherent review Bundle and Task.output → DiagnosticReport → Observation linkage absent from the inspected instances. | [Labcorp glucose PDF, page 1](https://files.labcorp.com/testmenu-d8/sample_reports/001032.pdf). Result facts available; actor identities and lifecycle must be synthetic. | Selected and generated. |
| COW-GAP-002 | Abnormal glucose result linked to fulfillment | **Teaching variant**, low additional COW workflow coverage: an abnormal lab flag does not itself imply Task failure. Reuses the same ordering pattern. | Same public PDF, page 2, a separate specimen/case. Do not merge with page 1. | Backlog; not generated. |
| COW-DUP-001 | Another minimal glucose order with a different patient | **Duplicate** of the existing ServiceRequest unless another constraint or relationship is exercised. | A public sample would not by itself justify duplication. | Rejected. |
| COW-BACKLOG-001 | Runnable instances for the existing rejected-specimen scenario | **Potential extension** of an existing scenario, not new narrative coverage. Needs a separate source showing rejection and a carefully defined recovery path. | The selected glucose PDF does not support this case. No suitable rejection report is established in this sample. | Source search still needed; not generated. |

This is a bounded worked case with one qualified clinical source, not a claim that all possible source searches were completed.

## 4. Select source facts and document assumptions

[Source register](sources.json) → [field mapping](mapping.md) → [Bundle provenance](cow-glucose-bundle.provenance.json) → [FHIR Bundle](cow-glucose-bundle.json).

The selected Labcorp document is a public sample, not an actual patient record. Only PDF page 1 supplies this example's result. It reports glucose 84 mg/dL, interval 70–99 mg/dL, with no abnormal flag. Its collection and receipt dates are September 26, 2022; the final-report footer gives 14:08 ET. The exact midnight header times are not treated as clinical event times. The PDF remains at the publisher URL and is not redistributed here.

## 5. Generate the linked example

The Bundle contains a synthetic Patient, ordering clinic and performing laboratory, ServiceRequest, Coordination Task, Specimen, DiagnosticReport, and Observation. The Task is the only resource claiming a COW profile; the others use base R4. COW does not supply a laboratory-result profile for them.

```mermaid
flowchart LR
  T[Coordination Task] -->|focus| S[ServiceRequest]
  T -->|output| D[DiagnosticReport]
  D -->|result| O[Observation]
  D -->|basedOn| S
  O -->|basedOn| S
  D -->|specimen| P[Specimen]
  O -->|specimen| P
  P -->|request| S
```

The synthetic lifecycle is:

| Action | ServiceRequest | Task | Responsible actor |
| --- | --- | --- | --- |
| Order and request fulfillment | active | requested | Placer |
| Accept fulfillment | active | accepted | Filler |
| Perform the test | active | in-progress | Filler updates the Task |
| Publish report and complete fulfillment | active | completed, output report linked | Filler |
| Review completion and close authorization | completed | completed | Placer |

Only the final state is serialized in this sample. The PDF establishes none of these order/Task events. A completed Task does not authorize the filler to modify the placer-owned order.

## 6. Validate and retain review items

See [validation](validation.md) and the saved OperationOutcome. Source fidelity and synthetic assumptions need human review even when resource validation succeeds. Review the specimen assumption, LOINC selection, ET offset interpretation, actor obligations, and suitability for a target lab-specific IG. No source publisher endorsement or IG publication is implied.
