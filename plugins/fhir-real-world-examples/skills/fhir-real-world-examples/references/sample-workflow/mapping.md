# COW-EX-001 source mapping

Original clinical source: [Labcorp glucose sample report](https://files.labcorp.com/testmenu-d8/sample_reports/001032.pdf), PDF page 1. Source IDs and hashes are in [sources.json](sources.json). This mapping accompanies [the generated Bundle](cow-glucose-bundle.json) and its [provenance record](cow-glucose-bundle.provenance.json).

| Element(s) | Value/decision | Classification and evidence |
| --- | --- | --- |
| Observation.valueQuantity | 84 mg/dL | Source fact: SRC-REPORT page 1 glucose row. |
| Observation.referenceRange | 70–99 mg/dL | Source fact: same row. UCUM system/code added as a terminology mapping; offline validation limits apply. |
| Observation.interpretation | Omitted | Source flag is blank; no normal code inferred. |
| Observation.status, DiagnosticReport.status | final | Source final-report label; result modeled as final within that report. |
| Specimen.collection.collectedDateTime, Specimen.receivedTime | 2022-09-26 | Source dates, retained at date precision. Header midnight times not asserted as exact instants. |
| Observation.effectiveDateTime, DiagnosticReport.effectiveDateTime | 2022-09-26 | Modeling inference: collection date used as the clinical effective date. |
| DiagnosticReport.issued | 2022-09-26T14:08:00-04:00 | Footer issue time; US Eastern daylight offset is an explicit interpretation of ET. |
| ServiceRequest.code, Observation.code | LOINC 2345-7 | Modeling/terminology selection from SRC-COW's existing glucose example for the assumed serum/plasma scenario; not printed on the clinical source. |
| Specimen.type | Serum | Synthetic scenario assumption. SRC-CATALOG permits serum or plasma; it does not identify this sample's specimen type. |
| Patient identity | Alex Example, no source demographics | Synthetic. No patient-identifying information is transcribed. |
| Organization resources and actor references | Example clinic/laboratory | Synthetic actors; does not describe Labcorp operations. |
| All resource IDs, fullUrls, identifiers | example.org namespace; ORDER-001, TASK-001, SPECIMEN-001 | Synthetic nonproduction identifiers. Source account/accession identifiers not reused. |
| ServiceRequest.status/intent/requester/performer, Task.status/intent/requester/owner | completed/order, synthetic actors | Synthetic order and workflow history; not established by the clinical report. |
| Task.meta.profile, Task.code | Coordination Task; fulfill | Target profile and code selected from SRC-COW. |
| Task.focus | ServiceRequest/cow-glucose-order | COW modeling: request being fulfilled. Task.basedOn is not substituted for focus. |
| Task.output.type, valueReference | Laboratory report; DiagnosticReport/cow-glucose-report | Synthetic linkage and local output-type text using the COW output pattern. |
| DiagnosticReport.code/category | Glucose report; LAB | Modeling choice for a laboratory report; no additional lab-result IG profile claimed. |
| Observation.category | laboratory | Standard laboratory categorization selected by the model. |
| Subject/for, specimen, basedOn, request, result relationships | Internally linked resources | Modeling relationships for this synthetic coherent case; not assertions of source-system FHIR identifiers. |
| Resource narratives | Readable summaries of structured content | AI-generated transformation, including explicit synthetic labels. |
| Fasting, precise collection time, ordering clinician, transport, patient-specific method | Not asserted | Unknown from the selected report; catalog instructions are insufficient. |

No data from the separate sample case on PDF page 2 is used. The Bundle is a collection for review, not a transaction or a FHIR document. Public-source factual mapping does not establish permission to redistribute the original PDF.
