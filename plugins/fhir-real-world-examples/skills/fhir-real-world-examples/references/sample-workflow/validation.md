# Sample validation

Checked December 7, 2026 against `hl7.fhir.uv.cow#1.0.0-ballot`, FHIR R4 4.0.1, using the package SHA-256 recorded in [sources.json](sources.json).

| Check | Result |
| --- | --- |
| Source fidelity | Selected values/dates mapped from PDF page 1; original report visually reviewed in the preceding worked case, with identical PDF bytes verified December 7. |
| JSON syntax | Pass. |
| Internal references | Pass: all 20 references resolve to entries in the eight-resource collection Bundle. |
| Resource profile validation | 0 errors, 0 fatal issues, 3 warnings, 3 informational issues using official FHIR Validator 7.0.9 (Git 9fbe4d18dbb8). |
| Terminology | Partial/offline. Three warnings: UCUM mg/dL could not be checked without terminology services. |
| Resource narratives | Included; no missing-narrative warnings. |
| Workflow | Synthetic sequence reviewed against COW's focus/output and ownership patterns; not evidence of actual execution. |
| IG Publisher build | Not run; this is a standalone review example, not an IG source change. |
| Clinical/editorial approval | Pending. |

The [saved OperationOutcome](validation-outcome.json) retains every finding. Informational issues identify draft task-code terminology and unspecified Task.output.type bindings in base R4 and the COW profile. They do not establish successful live terminology validation.

Reproduction, run from this sample folder with a current official validator JAR and the **hash-verified** COW package downloaded separately:

```sh
java -jar /path/to/validator_cli.jar cow-glucose-bundle.json \
  -version 4.0.1 -ig /path/to/cow-package.tgz \
  -allow-example-urls true -tx n/a -output validation-outcome.json
```

The recorded run used a task-owned temporary package cache. `-allow-example-urls true` permits the deliberately synthetic example.org identifier namespace. `-tx n/a` disables the live terminology service. Public dependencies were resolved for the pinned target package; neither the validator JAR nor original report PDF is included in the plugin.

The bundle is adapted from an earlier generated case with readable narratives added. These are fresh instance-validation results, not an end-to-end model evaluation of the released skill. Future target/package changes require another inventory and validation run.
