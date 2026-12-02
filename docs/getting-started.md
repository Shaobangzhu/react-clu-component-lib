# Install CLU and explore Storybook

[Documentation index](README.md) · [Package contract](package-contract.md)

## Use the published package

CLU's public package is a prerelease. Pin the exact version for reproducible consumption:

```bash
npm install --save-exact @shaobangzhu/clu-ui@0.1.0-rc.2
```

```tsx
import { Badge, Button, Card } from '@shaobangzhu/clu-ui';
import '@shaobangzhu/clu-ui/styles.css';

export function Example() {
  return (
    <section data-clu-theme="light">
      <Card>
        <Badge>Ready</Badge>
        <Button>Continue</Button>
      </Card>
    </section>
  );
}
```

React `^19.0.0` is a peer dependency; browser apps provide ReactDOM. Import CLU's CSS once and place components under `data-clu-theme="light"` or `"dark"`. The package supplies ESM JavaScript, TypeScript declarations and compiled CSS. Consumers do not need Tailwind installed. See [design tokens](design-tokens.md) for theming and the [package contract](package-contract.md) for export boundaries and outside-consumer verification.

## Explore Storybook

Use the repository's pinned development toolchain: Node **22.23.4** and npm **10.9.0**. From the repository root:

```bash
npm ci
npm run storybook
```

Open [http://localhost:6006](http://localhost:6006), then explore Foundations, Display, Forms, Data, Overlays and Quality. The gallery includes synthetic examples of light/dark themes, responsive layouts, keyboard focus, errors and empty states. No publicly hosted Storybook URL is configured.

For the static Storybook output:

```bash
npm run build-storybook
```

The build is written to `storybook-static/`. [CI quality](ci-quality.md) covers unit coverage, browser interactions, automated accessibility checks and deterministic visual comparisons. Browser wrappers require a running Docker engine.

## Inspect distribution and adoption

- [npm rc.2](https://www.npmjs.com/package/@shaobangzhu/clu-ui/v/0.1.0-rc.2) is the compiled package.
- [GitHub prerelease](https://github.com/Shaobangzhu/react-clu-component-lib/releases/tag/v0.1.0-rc.2) records source history.
- [DGI adoption evidence](consumer-integration.md) shows the exact npm dependency, CSS boundary and application integration.

npm publication remains a separately authorized manual operation. Newer README or metadata changes do not replace the immutable published rc.2 bytes; see the [publication audit](npm-github-sync.md).
