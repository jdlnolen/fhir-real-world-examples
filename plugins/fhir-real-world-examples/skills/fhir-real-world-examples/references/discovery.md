# Coverage and source discovery

## Resolve the actual example corpus

For an IG, inspect its examples/artifacts pages, ImplementationGuide resource, package metadata and example designation, profile example tabs, linked scenarios, and repository input/examples or equivalent when accessible. Read dependencies at the versions declared by the target. For a base resource, inspect the release-specific examples and definitions plus the relevant module pages. Keep example corpus citations and inspection limitations.

Do not assume the AI ZIP, example index, or package alone contains everything. A diagram can describe a scenario without supplying runnable instances; a narrative scenario and its JSON are two representations of related evidence. Record what each provides.

Useful coverage dimensions, selected for relevance:

| Dimension | Questions |
| --- | --- |
| Clinical shape | Single result, panel, qualitative, quantitative, narrative, attachment, molecular result? |
| Structure | Components versus hasMember, references, specimen relationships, interpretation, ranges? |
| Constraints | Which profile slices, bindings, invariants, Must Support elements or actor obligations need illustration? Must Support does not automatically make every element mandatory in every instance. |
| Lifecycle | Preliminary, final, corrected, cancelled, rejected specimen, reflex, repeat, amended report? |
| Workflow | Authorization, fulfillment, outputs, ownership, actor updates, notifications? |
| Distinctness | What reader question does the proposed example answer that existing examples do not? |

Classify proposals as new coverage, useful extension/variant, duplicate, or provisional (corpus incomplete). Retain links to the nearest existing examples. Prioritize instructional value and usable source evidence over raw counts.

## Search by clinical artifact

Start with the proposed clinical scenario, then the artifact and publisher. Examples of query shapes:

- `glucose sample report site:labcorp.com`
- `corrected microbiology report sample PDF laboratory`
- `surgical pathology educational sample report`
- `radiology report sample structured findings`
- `immunization record sample public health`

These are search patterns, not guaranteed available sources. Verify current URLs and content on each run. Broaden to synonyms and publishers when a narrow query fails. Record unsuccessful searches when they materially limit a proposal.

Prefer publisher-hosted originals; trace mirrors back to originals where possible. Record the source's own labels, not an inferred "real-world" status. Public educational samples are useful practice-derived artifacts; do not represent them as actual patient observations.

## Source qualification record

A compact register can be Markdown or JSON. Each source needs:

- Stable source ID; original URL and resolved URL if different.
- Title/publisher; accessed-on date; publication/revision date if supplied.
- Sample/educational, permitted de-identified record, catalog, or modeling example.
- Precise page/table/section and relevant facts; source quality and ambiguity.
- Reuse terms, permission evidence, or "redistribution not established".
- Local relative path and SHA-256 if retained; otherwise why no copy is distributed.
- Proposal IDs and generated artifacts that use it.

Check multi-page PDFs for separate sample cases, repeated headers, previous-result columns, flags, units, range footnotes, and issue-versus-collection dates. Do not merge rows merely because their names match.
