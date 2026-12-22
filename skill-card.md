# Skill Card — `tidyfactor-styler`

## Description
`tidyfactor-styler` applies surgical UI refactoring, RTL logical CSS properties, typography scaling, and anti-slop component polish directly inside existing production web codebases.

This skill is **ready for commercial and non-commercial use**.

## Owner
**TidyFactor Engineering** — Maintained under [TidyFactor](https://github.com/TidyFactor) (`hello@tidyfactor.com`).

## License/Terms of Use
[Apache-2.0](LICENSE)

## Use Case
- **Primary users**: Frontend engineers, UI designers, and AI coding agents.
- **Intended tasks**: Polishing components/sections/pages, migrating physical LTR properties to logical RTL CSS, harmonizing tokens across React/Next.js, PHP, WordPress, and Vanilla stacks.
- **Out of scope / anti-triggers**: Greenfield design-system prototyping (use `tidyfactor-design`) or backend API refactoring.

## Deployment Geography for Use
Global with native Arabic/RTL engineering support (8-language documentation).

### Requirements / Dependencies
- **Requires API Key or External Credential**: `No`
- **Credential Type(s)**: `None`
- **Runtime / External Tools**: `Python 3.12+`, `Node.js 18+`.
- **Network Access**: `None`

Do not include secrets in prompts, logs, or output; use least-privilege credentials and rotate keys as appropriate.

## Known Risks and Mitigations
- **Risk**: In-place CSS/component edits can introduce unintended visual regressions if applied without user review.
  **Mitigation**: Scoped minimal edits preserve existing project tokens and frameworks; users verify rendered results before merging.
- **Risk**: `tools/build-skill.js` syncs packaged files to agent directories.
  **Mitigation**: Guarded by `fs.lstatSync(...).isSymbolicLink()` (PR #19) so active NTFS Junctions pointing to SSOT are never overwritten.

## References
- **Repository**: `https://github.com/TidyFactor/Styler`
- **Release Tag**: `v1.4.1`
- **Security & Benchmark**: [BENCHMARK.md](BENCHMARK.md) (`SkillSpector v2.14.0 --no-llm`)
- **Baseline**: [`.skillspector-baseline.json`](.skillspector-baseline.json)
- **Detached Signature (OMS)**: `Pending` (trust anchor not yet provisioned; fail-open mode)

## Skill Output
- **Output type(s)**: Refactored CSS/HTML/JSX/PHP source edits and JSON audit reports.
- **Output format**: CSS, HTML, TSX/JSX, PHP, Markdown, JSON.
- **Output parameters**: Defined by `manifest.json` (`skill_root_anchor: self`) and existing project design tokens.
- **Side effects & limits**: Modifies styling files in the target project only; never introduces unrequested framework dependencies.

## Skill Version
`v1.4.1` (synchronized with `package.json`, `.tidyfactor`, `brand.json`, and `CHANGELOG.md`).

## Ethical Considerations
Preserve WCAG AA contrast ratios, accessible focus indicators, and semantic HTML5 when polishing existing user interfaces.
