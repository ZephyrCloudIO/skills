# Output and snapshots

Use this reference when the emitted server entry, output directory, or snapshot
type differs from the defaults. It describes
behavior of the installed `vite-plugin-tanstack-start-zephyr` release.

## Options

All options are optional for ordinary TanStack Start deployments.

| Option         | Default                       | Meaning                                                  |
| -------------- | ----------------------------- | -------------------------------------------------------- |
| `outputDir`    | `dist` under the Vite root    | Output root to upload. Relative paths resolve from root. |
| `snapshotType` | `ssr`                         | Snapshot transport type.                                 |
| `entrypoint`   | `server/index.js` for SSR     | Emitted server entry relative to `outputDir`.            |
| `target`       | Zephyr's default web artifact | One of `web`, `ios`, or `android`.                       |
| `mfConfigs`    | none                          | Federation containers in the snapshot.                   |
| `federation`   | none                          | Build-stat metadata paired with `mfConfigs`.             |

The plugin always uploads the output root, not `build.outDir`, because Vite's
server environment points `build.outDir` at a subdirectory.

## SSR entrypoints

The entrypoint names an emitted file inside the output root. Leading `./`,
`/`, and `dist/` prefixes are stripped and backslashes are normalized. A path
that escapes the output root fails when the config resolves. After the build,
an entrypoint that was not emitted fails publication with
`TanStack Start server entrypoint "..." was not emitted`.

Inspect the actual output tree before choosing a value. If the Worker build
emits its entry under a different name, set it explicitly:

```typescript
import { withZephyr } from 'vite-plugin-tanstack-start-zephyr';

withZephyr({ entrypoint: 'server/index.mjs' });
```

Do not set `snapshotType: 'csr'` to silence a missing server entry for an
application that needs server rendering, server functions, or API routes.

## Module Federation metadata

A single complete container is also copied to the legacy `mfConfig` snapshot
field. With multiple containers, use the full `mfConfigs` array.
