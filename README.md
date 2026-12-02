# CLU UI

**UI foundation · Reusable components, built and published for a real application.**

Built by [Chaoran Lu](https://github.com/Shaobangzhu): **19 React + TypeScript components**, light/dark themes, keyboard interactions and a public npm package. [Delivery Geo Intelligence](https://github.com/Shaobangzhu/delivery-geo-intelligence) uses the published library in its dashboard, forms, tables and dialogs.

[![CLU CI](https://github.com/Shaobangzhu/react-clu-component-lib/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Shaobangzhu/react-clu-component-lib/actions/workflows/ci.yml)
[![npm rc.2](https://img.shields.io/badge/npm-0.1.0--rc.2-cb3837)](https://www.npmjs.com/package/@shaobangzhu/clu-ui/v/0.1.0-rc.2)
[![MIT](https://img.shields.io/badge/license-MIT-64748b)](LICENSE)

[**npm package**](https://www.npmjs.com/package/@shaobangzhu/clu-ui/v/0.1.0-rc.2) · [**DGI application**](https://github.com/Shaobangzhu/delivery-geo-intelligence) · [**QEP quality platform**](https://github.com/Shaobangzhu/quality-engineering-platform) · [**Documentation**](docs/README.md)

## See the components

| Display primitives · light | Data table · dark |
| :---: | :---: |
| ![CLU display components, including buttons, cards, status badges and empty states](docs/evidence/p03/light-desktop.jpg) | ![CLU table and pagination with synthetic delivery records in dark theme](docs/evidence/p05/table-dark-desktop.jpg) |
| **Forms · light** | **Dialog · dark** |
| ![CLU native form controls with labels, validation guidance and a segmented selection](docs/evidence/p04/light-desktop.jpg) | ![CLU dark modal dialog showing keyboard focus and a scrollable body](docs/evidence/p06/dialog-dark-desktop.jpg) |

Chromium captures from Storybook reviews, using synthetic demo data. Explore [mobile/theme evidence](docs/portfolio-evidence.md#component-gallery) or [run Storybook locally](docs/getting-started.md#explore-storybook).

## One connected engineering portfolio

```mermaid
flowchart TD
  CLU["CLU · UI foundation"] --> Package["npm · versioned package"]
  Package --> DGI["DGI · full-stack application"]
  CLU --> Stories["Storybook + browser CI"]
  CLU -->|Local unit runs| QEP["QEP · quality platform"]
  Stories -->|Imported CI evidence| QEP
  DGI -->|Unit runs + CI evidence| QEP
  QEP --> Report["Allure 3 · unified report"]
  classDef library fill:#e4f2ee,stroke:#367467,color:#153b33
  classDef product fill:#eaf0fb,stroke:#4b72a8,color:#193353
  classDef quality fill:#f0eafa,stroke:#8060b0,color:#43285e
  class CLU,Package,Stories library
  class DGI product
  class QEP,Report quality
```

**Design → distribution → adoption → evidence.** CLU owns reusable UI contracts; DGI owns application behavior; QEP combines local unit runs with imported CI evidence. [See the verified package adoption](docs/consumer-integration.md) and [architecture](docs/architecture.md).

## Quality you can inspect

[![QEP Allure accepted snapshot showing 763 passed results across DGI and CLU suites](https://raw.githubusercontent.com/Shaobangzhu/quality-engineering-platform/main/docs/assets/qep-allure-v1-2026-12-01.webp)](https://github.com/Shaobangzhu/quality-engineering-platform#version-1-demonstrated)

**Accepted snapshot · Dec 1, 2026 · local runs + CI evidence.** CLU contributes **255 passed results**: 83 unit, 166 Storybook and 6 visual/keyboard tests. The combined portfolio report contains **763/763 passed** across seven suites. [Evidence, provenance and scope](docs/portfolio-evidence.md#centralized-quality-evidence).

The interactive report is served privately. See [GitHub Actions](https://github.com/Shaobangzhu/react-clu-component-lib/actions/workflows/ci.yml) for current CLU checks.

## Explore the engineering

| Explore | Documentation |
| --- | --- |
| Install the package or launch Storybook | [Getting started](docs/getting-started.md) |
| Component APIs, themes and repository structure | [Documentation index](docs/README.md) · [Architecture](docs/architecture.md) |
| Testing, accessibility and CI | [Quality operations](docs/ci-quality.md) |
| Package boundaries, npm publication and DGI adoption | [Package contract](docs/package-contract.md) · [Release audit](docs/npm-github-sync.md) · [Consumer evidence](docs/consumer-integration.md) |

**React 19 · TypeScript · Storybook · Vitest · Playwright · npm**

MIT licensed. Current package: **`@shaobangzhu/clu-ui@0.1.0-rc.2`**, a public prerelease.
