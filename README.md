# FHIR Real-World Examples

A shared Codex and Claude Code plugin that proposes useful additions to an IG or FHIR resource's examples, finds public source documents, and generates examples with traceable source references.

It starts by reading what is already there. Each proposal identifies its nearest existing examples and the specific gap it would fill, so a renamed patient or another rendering of the same case does not count as new coverage.

## Workflow

1. **Inventory** the exact IG/version or base resource release, including existing instances, narrative scenarios, and relevant dependency examples.
2. **Propose** a ranked list of distinct scenarios, with existing overlap, missing coverage, source candidates, and feasibility.
3. **Find sources** such as publisher-hosted laboratory sample reports, educational clinical documents, public forms, or permitted de-identified datasets.
4. **Generate** the requested examples, separating source facts from terminology mappings, modeling decisions, and synthetic additions.
5. **Preserve references** in a source register and a companion provenance/mapping file for each example, including source URLs and page/section locations.
6. **Validate and review** syntax, references, profiles, terminology availability, source fidelity, and workflow assumptions. Keep warnings and checks that could not run visible.

A request for proposals stops with proposals and sources. An end-to-end request continues through the authorized generation without adding a selection gate. When no batch size is specified, it generates the smallest coherent example for the best supported high-priority gap and leaves the other proposals in the backlog.

## Worked IG example

The [COW sample workflow](plugins/fhir-real-world-examples/skills/fhir-real-world-examples/references/sample-workflow/workflow.md) includes an existing-example inventory, a proposal list with duplicate/variant decisions, the public source register, field mapping, a generated eight-resource Bundle, and saved validation results. It demonstrates a useful extension of an existing scenario rather than claiming a new clinical scenario.

## Install

### Codex

```sh
codex plugin marketplace add https://github.com/jdlnolen/fhir-real-world-examples
codex plugin add fhir-real-world-examples@fhir-real-world-examples
```

Then invoke `$fhir-real-world-examples` in a new chat.

### Claude Code

```text
/plugin marketplace add jdlnolen/fhir-real-world-examples
/plugin install fhir-real-world-examples@fhir-real-world-examples
```

Then invoke `/fhir-real-world-examples:fhir-real-world-examples`.

Both plugin manifests load the same [skill](plugins/fhir-real-world-examples/skills/fhir-real-world-examples/SKILL.md). Installation commands follow the repository-marketplace pattern used by the [FHIR Chimney Sweep plugin](https://github.com/jdlnolen/fhir-chimney-sweep). See [verification notes](docs/verification.md) for the checks actually performed on this release.

## Example requests

> Given this IG URL, inventory its existing examples and propose five useful additions. Find public sources for each proposal and explain any overlap with existing examples.

> For FHIR R4 Observation, propose examples that fill gaps in the existing examples. Find sample clinical reports and generate the two strongest supported proposals with their source references.

> For Clinical Order Workflows, find a lab-order scenario that adds coverage beyond the existing examples. Generate linked resources and workflow snapshots, marking every event that the source report does not establish.

> Use the local IG repository and this public report to make one new example. Check that it does not duplicate an existing case, preserve the original report link, and run the applicable validator and build.

## Outputs

The agent creates an output folder in the active project with the target/version record, existing-example inventory, ranked proposal table, source register, per-example mappings, generated resources, and validation evidence. Search-only work omits generated resources and validator artifacts.

Each generated example keeps a link to its proposal and its original source URL, with a precise page, table, or section. If a source cannot be redistributed, the reference remains while the source file is omitted. A public source URL does not by itself grant redistribution rights.

The plugin contains workflow instructions, not a crawler or a hosted generation service. The host agent supplies web search, document inspection, file tools, and validation tools. It uses available tooling and reports access or dependency limits; it does not install runtimes or change authentication on its own.

## Boundaries

Public vendor samples are practice-oriented examples, not evidence of an actual patient's clinical history. The workflow uses synthetic identities and labels missing workflow or clinical details rather than attributing invented facts to the source publisher. Accidentally exposed identifiable patient records are unsuitable sources.

An AI-friendly IG export is a reading aid. Conformance comes from the selected release, computable profiles, terminology, dependencies, and applicable narrative rules. A validator pass does not establish source fidelity or publication readiness. Generated examples remain review drafts until reviewed for their intended use.

Generating examples does not authorize submitting or publishing them to an IG. This plugin's MIT license covers its own instructions and metadata, not third-party documents or terminology.

## Development

The shared workflow is in `plugins/fhir-real-world-examples/skills/fhir-real-world-examples/`. Conditional guidance lives under `references/`. Keep Codex and Claude manifest versions aligned with the marketplace metadata. Use `claude plugin validate` on both the plugin directory and marketplace file, and use the Codex Skill Creator validator on the skill directory when available.

[Behavioral review cases](docs/behavioral-cases.md) define expected decisions for duplication, incomplete evidence, source provenance, and validation limits.
