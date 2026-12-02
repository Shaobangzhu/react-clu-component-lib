# CLU documentation

[Portfolio overview](../README.md) · [DGI application](https://github.com/Shaobangzhu/delivery-geo-intelligence) · [QEP quality platform](https://github.com/Shaobangzhu/quality-engineering-platform)

The repository README presents the component library, its application consumer and shared quality evidence. This directory holds setup instructions, implementation decisions, operational procedures and historical verification records.

## Start here

| Task | Guide |
| --- | --- |
| Install the public package or run local Storybook | [Getting started](getting-started.md) |
| Understand source, package and consumer boundaries | [Architecture](architecture.md) |
| Inspect the README screenshots and QEP snapshot | [Portfolio evidence](portfolio-evidence.md) |
| Walk through the system in an interview | [One-minute demo](interview-demo.md) |

## Component contracts

| Area | Guide |
| --- | --- |
| Buttons, cards, badges, status and feedback | [Display primitives](display-primitives.md) |
| Inputs, fields, selection and validation states | [Form controls](form-controls.md) |
| Tables and pagination | [Data presentation](data-presentation.md) |
| Dialogs and confirmations | [Overlays](overlays.md) |
| Scoped light/dark tokens and consumer overrides | [Design tokens](design-tokens.md) |

## Test, package and release

- [CI quality](ci-quality.md): commands, unit/Storybook/browser checks, accessibility scope, visual baselines, security policy and report collection.
- [Package contract](package-contract.md): ESM, declarations, opt-in CSS and external packed-consumer verification.
- [DGI consumer integration](consumer-integration.md): published-package adoption and application-owned behavior.
- [npm/GitHub synchronization](npm-github-sync.md): immutable rc.2 bytes, source correspondence and publication history.
- [Release readiness](release-readiness.md): historical P11 checks, limitations and later policy updates.
- [Changelog](../CHANGELOG.md): published library changes.

## Source map

![CLU source, Storybook, tests, package scripts and external-consumer example directories](assets/readme-repo-map.svg)

## Historical implementation evidence

The `p01`–`p11`, prerelease and rc.2 records preserve the observations made at their stated checkpoints. Historical test totals, audit findings, pending reviews and deployment failures do not describe the status of a newer commit. Use the dated [portfolio evidence](portfolio-evidence.md) and current [GitHub Actions runs](https://github.com/Shaobangzhu/react-clu-component-lib/actions/workflows/ci.yml) for the appropriate scope.
