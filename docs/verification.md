# Release verification: 0.1.0

Checked December 7, 2026.

## Completed checks

- Codex Skill Creator `quick_validate.py`: passed using an existing local Python environment with PyYAML; no dependency installation was needed.
- Claude Code 2.1.326 `plugin validate` on the plugin directory: passed.
- Claude `plugin validate --profile directory` on the plugin directory: passed, with a nonblocking missing-listing-icon warning. No directory submission was performed.
- Claude `plugin validate` on the marketplace manifest and shared skills directory: passed.
- Plugin names and version 0.1.0 agree across Codex, Claude, and marketplace manifests. The marketplace source resolves to the plugin, and the declared skill directory exists.
- Local Markdown links resolve. Public release files contain reusable instructions and an illustrative source-mapped example, without the originating email, local workspace paths, or the third-party PDF.

Codex installation uses the legacy-compatible `.claude-plugin/marketplace.json` plus `.codex-plugin/plugin.json` overlay, matching the existing FHIR plugin layout. The official [packaging documentation](https://developers.openai.com/plugins/build/plugins) documents this marketplace compatibility. Install command syntax was also checked against the local CLI help. Claude's local validator discovered the namespaced skill.

## Limits

No fresh-client installation, model-based workflow evaluation, broad source search, or IG publication build was run as part of this plugin release. [Behavioral cases](behavioral-cases.md) are review criteria, not completed automated evaluations. A COW worked example adapted from the earlier case is bundled, with source downloads rechecked on December 7 and a fresh validator run. This is a manually prepared demonstration, not an independent model evaluation of the skill.

Claude Code was available with a subscription login, but model quota/included usage was not established; no Claude model call or paid API fallback was used. Every Skill search was attempted but failed during OAuth token refresh, so no claim of library-wide uniqueness is made.

This is a public GitHub plugin distribution, not a submission to either vendor's universal plugin directory.
