---
name: wordpress-version-upgrade
description: Audit and update WordPress themes and plugins for compatibility with new WordPress versions. Analyze official release notes, deprecated APIs, changed behavior, PHP compatibility, Gutenberg changes and backward compatibility. Use when upgrading a theme or plugin to a new WordPress version.
---

# WordPress Version Upgrade

## Objective

Make the existing theme or plugin compatible with a target WordPress version.

## Phase 1 — Research

- Identify the current supported WordPress version.
- Identify the target WordPress version.
- Consult official WordPress Field Guides.
- Consult official Developer Notes.
- Identify deprecated APIs, removals and behavior changes.
- Identify changes relevant to the actual project.

Do not apply every new WordPress feature automatically.

## Phase 2 — Impact analysis

Inspect only relevant areas:

- Theme templates.
- functions.php.
- theme.json.
- Block styles.
- Gutenberg integrations.
- WordPress hooks.
- REST API integrations.
- PHP compatibility.
- JavaScript and WordPress packages.

Distinguish:
- Breaking changes.
- Deprecations.
- New optional capabilities.
- Performance improvements.
- Changes that do not affect the project.

## Phase 3 — Prioritization

Classify findings:

- Critical: compatibility or security issue.
- High: likely regression.
- Medium: recommended adaptation.
- Low: optional improvement.

Only recommend changes that provide measurable compatibility or functional value.

## Phase 4 — Implementation

- Preserve the existing architecture.
- Make minimal targeted changes.
- Maintain backward compatibility where required.
- Do not introduce unnecessary dependencies.
- Do not refactor unrelated code.
- Do not replace working implementations without justification.

## Phase 5 — Validation

- Inspect modified files.
- Check relevant WordPress APIs.
- Check PHP compatibility.
- Check theme and block rendering.
- Check frontend and editor behavior.
- Identify tests that could not be executed.

Never claim compatibility has been fully verified without testing.

## Final report

Provide:
1. Relevant WordPress changes.
2. Impact on the project.
3. Files modified.
4. Breaking changes addressed.
5. Remaining risks.
6. Recommended manual checks.
