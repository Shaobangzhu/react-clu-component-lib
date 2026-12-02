# One-minute architecture walkthrough

“CLU and DGI are separate repositories. CLU packages 19 generic React 19 components, strict declarations and opt-in scoped CSS. I start the local Storybook gallery, show native form/error/focus and light/dark states, then explain the unit, axe and zero-diff Chromium layers. They are regression evidence, not accessibility certification.

“The package contract packs the built library and installs it outside the repository, checking ESM, NodeNext/Bundler declarations, CSS and one React. DGI pins the actual public npm rc.2 plus registry integrity. Its Dashboard/Settings and History/Merchants integrations merged separately and passed exact-head Quality gates. Pagination wording, dates/DST and merchant conflict handling stayed application-owned instead of being forced into generic APIs.

“The GitHub prerelease points to byte-reproducible source; today's docs are newer than the immutable tarball. The package remains rc.2, and Storybook is available locally. QEP now brings CLU and DGI evidence into a single Allure 3 report: the accepted December 1 snapshot shows 763 passed results, including CLU's 83 unit, 166 Storybook and six visual/keyboard tests. Local unit runs and imported CI evidence remain separately identified. The public screenshot makes the privately served report easy to review.”

See the dated [portfolio evidence](portfolio-evidence.md) for the report scope and source revisions.

For an offline failure-path demonstration, run `npm run quality:probe`: it creates a disposable intentionally failing synthetic test and confirms tee preserves exit 1/23 and the aggregate rejects failed/skipped/cancelled/missing stages. The probe itself passes when those protections work. Do not break committed tests, call providers or use real deliveries. Follow [consumer evidence](consumer-integration.md) for source/CI; any live DGI demonstration needs its own approved synthetic environment.
