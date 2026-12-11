# Output and snapshots

Use this reference when the server entry cannot be detected, the output
directory or snapshot type differs from the defaults. It describes behavior of the installed `vite-plugin-vinext-zephyr` release.

## Options

All options are optional for ordinary Vinext deployments.

| Option         | Default                       | Meaning                                                  |
| -------------- | ----------------------------- | -------------------------------------------------------- |
| `outputDir`    | `dist` under the Vite root    | Output root to upload. Relative paths resolve from root. |
| `snapshotType` | `ssr`                         | Snapshot transport type.                                 |
| `entrypoint`   | auto-detected for SSR         | Emitted server entry relative to `outputDir`.            |
| `target`       | Zephyr's default web artifact | One of `web`, `ios`, or `android`.                       |
| `mfConfigs`    | none                          | Federation containers in the snapshot.                   |
| `federation`   | none                          | Build-stat metadata paired with `mfConfigs`.             |
| `hooks`        | none                          | `ZephyrBuildHooks`, such as `onDeployComplete`.          |

A missing output root fails publication with
`Vinext output directory does not exist`.

The Cloudflare Vite plugin 2.x writes the Worker to
`.cloudflare/output/v0/workers/<name>/` instead of `dist/`. When the Worker
environment (`rsc` for App Router, `ssr` for Pages Router) builds outside the
output root, its `bundle` directory is uploaded
as `server/` and the client `assets` directory as `client/`, on top of anything
Vinext left in `dist/`. The snapshot keeps the same layout as a 1.x build, so
entrypoint detection and `entrypoint` overrides are unchanged.

## SSR entrypoint detection

When `snapshotType` is `ssr` and no `entrypoint` is given, the plugin checks
the finalized output tree in this order and uses the first match:

1. `server/index.js`, `server/index.mjs`, `server/index.cjs` (App Router).
2. `ssr/index.*`, then `rsc/index.*`, with the same three extensions.
3. `index.js`, `index.mjs`, or `index.cjs` beside an emitted `wrangler.json` or
   `wrangler.jsonc` (Pages Router Worker directory).

If nothing matches, publication fails with `Could not infer Vinext entrypoint`.
Inspect the output tree and set the emitted path explicitly:

```typescript
import { withZephyr } from 'vite-plugin-vinext-zephyr';

withZephyr({ entrypoint: 'server/index.js' });
```

An explicit entrypoint has leading `./`, `/`, and `dist/` stripped. A path that
escapes the output root, or one that was not emitted, fails publication. Do not
set `snapshotType: 'csr'` to silence a missing entry for an app that needs
server rendering.

## Uploaded copy versus emitted files

For ordinary deployments, unused `import 'node:fs'` and `import 'node:path'`
side-effect imports are removed from JavaScript under `server/` in the uploaded
copy only; the files on disk are unchanged. The serialized RSC assets manifest
is added as `__vite_rsc_assets_manifest.js` in the `rsc` and `ssr` output
directories when Vite's RSC plugin exposes it.

## Module Federation metadata

A single complete container is also copied to the legacy `mfConfig` snapshot
field. With multiple containers, use the full `mfConfigs` array.
