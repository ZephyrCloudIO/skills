# Configure Rspack for Zephyr

## Setup

Read the application's existing Rspack config, its export shape (object, array,
or function), and installed versions before editing. Keep its entries, loaders,
HTML plugin, and output settings. If `zephyr-rspack-plugin` is missing, install
it as a development dependency only when dependency changes are authorized. The
package peers on `@rspack/core` `^1.0.0 || ^2.0.0-0`.

`withZephyr(options?)` returns an async function that takes the final config and
resolves to the same config with Zephyr's plugin appended. Export that promise:

```typescript
import type { Configuration } from '@rspack/core';
import { withZephyr } from 'zephyr-rspack-plugin';

const config: Configuration = {
  // existing entry, output, loaders, and plugins
};

export default withZephyr()(config);
```

A function config can return `withZephyr()({ ... })` the same way. The supported
options are `target` (`web`, `ios`, or `android`), `wait_for_index_html`,
`hooks.onDeployComplete`, and, for config arrays only, `snapshotType` and
`entrypoint`. Options prefixed with `__` are reserved for framework adapters.
Rsbuild and Modern.js apps should use their dedicated Zephyr plugins, which
call this package internally.

## Configure Module Federation

Keep the application's existing federation plugin. Add it to `plugins` before
the config reaches `withZephyr()`; Zephyr reads federation plugins from
`config.plugins` when the wrapper runs:

```typescript
import { ModuleFederationPlugin } from '@module-federation/enhanced/rspack';
import type { Configuration } from '@rspack/core';
import { withZephyr } from 'zephyr-rspack-plugin';

const config: Configuration = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'catalog',
      filename: 'remoteEntry.js',
      exposes: { './Product': './src/Product.tsx' },
    }),
  ],
};

export default withZephyr()(config);
```

In Nx `composePlugins(...)`, put `withZephyr()` after `withModuleFederation(...)`.
Zephyr resolves remotes declared in the plugin together with the package's
`zephyr:dependencies`, then rewrites matched remotes. An unresolved remote is
logged as a warning and keeps its declared URL. The `zephyr-module-federation`
skill covers dependency declarations and build order.

On a dev server (`rspack dev`), a remote keeps its declared URL when all its
URLs point to the local computer, such as `http://localhost:3001/remoteEntry.js`.
The host then loads the local dev server of the remote. To load a deployed
version in development, declare the remote in `zephyr:dependencies`. A build
always resolves these remotes.

## Choose the publication shape

A single config publishes its own snapshot. An exported array is wrapped once
and coordinated as one logical build: one engine, one snapshot after every
compiler succeeds. For arrays, SSR layouts, `ZE_PUBLIC_*` rewrites,
`wait_for_index_html`, base paths, and failure semantics, read
[compiler arrays and publication](rspack-compiler-arrays.md).

## Avoid misleading fixes

- Do not add federation plugins after wrapping, for example in a later
  `composePlugins` step. Zephyr will not see their remotes or exposes.
- Do not wrap each element of a config array separately, and do not also add
  `new ZeRspackPlugin(...)` by hand. Both produce duplicate or split publications.
- Do not rely on the README's "Rspack 0.3 or higher". The package's peer range is
  `@rspack/core` `^1.0.0 || ^2.0.0-0`.
- Do not treat a finished Rspack build as a deployment. Single-config
  publication errors are logged and the build continues unless
  `ZE_FAIL_BUILD=true` is set. By default, a CI build with `ZE_CI_TOKEN` set fails
  too. A denied deploy (`ZE10038`) fails any CI build when `ZE_FAIL_BUILD` is not
  set. See [Deploy denied](../troubleshooting.md#deploy-denied).
- Do not put credentials in `ZE_PUBLIC_*`; those values are client-visible.

## Verify completion

Run the authorized production build with the application's existing package
runner. Confirm the expected assets are emitted and Zephyr reports a successful
publication with a version URL. A compilation with errors is never uploaded. A
build without credentials can establish local asset correctness, but not live
deployment success. Report that distinction.

On failure, keep the actionable error and fix the matching configuration or
publication issue. Do not silently drop federation plugins, suppress errors, or
claim that a partial build was deployed.
