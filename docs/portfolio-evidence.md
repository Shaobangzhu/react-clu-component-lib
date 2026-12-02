# Portfolio evidence

[Portfolio README](../README.md) · [Documentation index](README.md)

## Component gallery

The README reuses actual Chromium captures already checked into this repository. They show synthetic demonstration data and are component-review screenshots, not newly generated mockups or visual-regression golden files.

| README image | Original verification context |
| --- | --- |
| [Display primitives, light](evidence/p03/light-desktop.jpg) | [P03 review](p03-verification.md) |
| [Table and pagination, dark](evidence/p05/table-dark-desktop.jpg) | [P05 review](p05-verification.md) |
| [Native forms, light](evidence/p04/light-desktop.jpg) | [P04 review](p04-verification.md) |
| [Dialog, dark](evidence/p06/dialog-dark-desktop.jpg) | [P06 review](p06-verification.md) |

The same verification pages contain responsive and alternate-state evidence. The [token review](p02-verification.md) contains further light/dark samples. Automated accessibility checks and keyboard tests are regression evidence, not certification of full WCAG conformance or manual assistive-technology coverage.

## Centralized quality evidence

The README links the owner-supplied **QEP Allure Report snapshot generated December 1, 2026 at 11:55:54 AM Pacific**. Its canonical image is stored in the [QEP repository](https://github.com/Shaobangzhu/quality-engineering-platform/blob/main/docs/assets/qep-allure-v1-2026-12-01.webp). The [QEP portfolio evidence](https://github.com/Shaobangzhu/quality-engineering-platform/blob/main/docs/portfolio-evidence.md) and [extended evidence acceptance record](https://github.com/Shaobangzhu/quality-engineering-platform/blob/main/docs/acceptance-extended-ci.md) document the accepted aggregate.

| CLU suite | Passed results | Evidence route |
| --- | ---: | --- |
| `clu-unit` | 83 | QEP local source run |
| `clu-stories` | 166 | Offline import of captured source CI evidence |
| `clu-visual` | 6 | Offline import of captured source CI evidence |
| **CLU subtotal** | **255** | Three named suites |
| DGI subtotal | 508 | Four separately named DGI suites |
| **Combined portfolio report** | **763** | Seven suites, all passed in this snapshot |

Six visual/keyboard test results and twelve screenshot baselines are different measures; baselines are not additional test results. DGI's 508 results are not CLU tests.

QEP executes three local unit plans across the two source repositories and imports four extended suites from owner-captured CI evidence. This does not claim that QEP executes every browser or integration suite locally. Its report viewer is served privately on loopback; the checked-in image provides public review evidence without implying a public report deployment.

The accepted source revision recorded for CLU is [`8bda12f627e6234ed122fef29b48bd5ee2e2706d`](https://github.com/Shaobangzhu/react-clu-component-lib/commit/8bda12f627e6234ed122fef29b48bd5ee2e2706d). It predates this README refresh. Snapshot counts do not establish a fresh test run for later documentation commits. Current CLU status is available in [GitHub Actions](https://github.com/Shaobangzhu/react-clu-component-lib/actions/workflows/ci.yml).

## What the portfolio demonstrates

CLU provides the **UI foundation**, DGI the **full-stack application**, and QEP the **quality platform**. DGI consumes CLU's published npm rc.2 package rather than copying component sources. The historical [consumer audit](consumer-integration.md) records the dependency, lockfile and integration boundaries; the latest application source is in [DGI](https://github.com/Shaobangzhu/delivery-geo-intelligence).

The public npm package remains **0.1.0-rc.2**, a prerelease. Completion of QEP's first milestone does not rename CLU's package version or establish a stable CLU v1 release.
