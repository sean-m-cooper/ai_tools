# Code Scorecard has moved to CodeTestament

The canonical skill, helper scripts, compatibility records, tests and evaluations
now live with the analyzers in the CodeTestament repository. This repository keeps
a pinned marketplace reference, not another copy of the implementation.

- [Canonical skill](https://github.com/sean-m-cooper/CodeTestament/tree/351e32e21a8023b04d27731c6ad81f3c1478b3b5/skills/code-scorecard/SKILL.md)
- [Installation and maintenance](https://github.com/sean-m-cooper/CodeTestament/tree/351e32e21a8023b04d27731c6ad81f3c1478b3b5/docs/scorecard-skill.md)
- [Scoring and output guide](https://github.com/sean-m-cooper/CodeTestament/tree/351e32e21a8023b04d27731c6ad81f3c1478b3b5/docs/code-scorecard.md)
- [Compatibility manifest](https://github.com/sean-m-cooper/CodeTestament/tree/351e32e21a8023b04d27731c6ad81f3c1478b3b5/skills/code-scorecard/compatibility.json)

Pinned source commit: `351e32e21a8023b04d27731c6ad81f3c1478b3b5`. GitHub was renamed to
`sean-m-cooper/CodeTestament` on 2026-10-29. The pinned source commit has been pushed.

## Installation

Install the separate CodeTestament plugin:

```text
/plugin marketplace add sean-m-cooper/ai_tools
/plugin install codetestament@ai-tools
/reload-plugins
```

Use `/codetestament:code-scorecard` instead of `/ai-tools:code-scorecard`.
Install the separate plugin and update/reload ai-tools to remove the old bundled
copy. Updating ai-tools alone does not install CodeTestament. Other agent hosts
should load the canonical `skills/code-scorecard/SKILL.md`; copy its whole folder
when installing skills manually.

Plugin **0.6.1** selects the final public npm release `codetestament@0.9.11`
for JS/TS, Python (adapter `0.27.0`) and Rust (adapter `0.1.0`).
The .NET default is NuGet `CodeTestament.Scorecard@2.5.2`. Update the marketplace
and plugin, then reload the host. Existing exact repository pins still apply.
Use a fresh .NET baseline for the framework release-line dependency policy.

Python now supports all nine dimensions. Only dimensions with enough evidence
contribute to the mean. Use Python 3.12 and start a fresh baseline for
`python-scoped-nine-v12`. Earlier reports retain their original scores.

For SDK-style .NET projects, pass the exact installed SDK with `--dotnet-sdk` when running the skill helper. If the repository pins an unavailable SDK, the skill supports a temporary pin in a disposable checkout.

The .NET 2.4.2 release fixes authenticated candidate-package inspection for private NuGet feeds, including AWS CodeArtifact setups. Use the same NuGet identity as the project restore; the skill includes private-feed troubleshooting guidance.

JS/TS 0.5.2 and preview 0.6.0-preview.4 fix configuration fingerprints across worktrees. Regenerate affected baselines from their original revision with the corrected analyzer; do not edit stored hashes or bypass compatibility gates.

The .NET 2.4.3 release corrects EF Core SQL false positives: resolved parameterizing APIs no longer lower Security scores, while unsafe raw SQL construction remains flagged. Rerun affected scorecards; update older explicit pins to adopt the fix.

Stable npm 0.7.0 adds scoring policies for all nine JS/TS dimensions. Available evidence still controls which dimensions can be scored. Complexity & Decomposition retains both component scores; Error Handling discloses assessed and unknown populations. Request dependency metadata for a connected scorecard. Regenerate both sides of JS/TS baselines with the selected current version before comparison; historical evidence is unchanged. The skill uses exact versions; existing supported preview pins remain honored until explicitly updated.

npm 0.8.0 adds Rust crate/workspace scorecards with nine scoped policies. Cargo is required; target builds and procedural macros are not executed. Macro expansion and compiler type resolution are outside scope. Missing populations or dependency evidence stay unavailable. RustSec queries require cargo-audit and an existing lockfile. Rust Security concerns unsafe-boundary rationale, not an application-security verdict.

## Maintenance

Make all scorecard changes and run its integration checks in CodeTestament.
Bump the plugin version in CodeTestament when publishing changed skill or plugin
metadata; hosts can retain the cached version when only a SHA changes. Publish
and verify that source commit first, then update the `sha` on the
`codetestament` marketplace entry. Do not restore a bundled implementation here.
The moved skill and guide retain their original CC BY 4.0 license and attribution.
