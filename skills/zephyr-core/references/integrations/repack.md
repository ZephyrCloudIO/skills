# Configure Re.Pack for Zephyr

## Setup

Read the app's existing `rspack.config.*` and installed Re.Pack, Rspack, and
React Native versions before editing. Keep its Re.Pack plugins, loaders, and
federation config. If `zephyr-repack-plugin` is missing, install it as a
development dependency only when dependency changes are authorized. The package
declares no peer dependencies, so check the app's Re.Pack setup rather than
assuming a version range.

`withZephyr(options)(configFn)` wraps a config function, not a config object.
It returns the async `(env) => configuration` function that Re.Pack calls for
each platform. Wrap the function the file already exports:

```javascript
// rspack.config.mjs
import * as Repack from '@callstack/repack';
import { withZephyr } from 'zephyr-repack-plugin';

const dirname = Repack.getDirname(import.meta.url);

export default withZephyr()(({ mode, platform }) => ({
  mode,
  context: dirname,
  // keep the existing entry, resolve, and module rules
  plugins: [
    new Repack.RepackPlugin(),
    new Repack.plugins.ModuleFederationPluginV2({
      name: 'MobileCart',
      filename: 'MobileCart.container.js.bundle',
      exposes: { './Cart': './src/Cart.tsx' },
    }),
  ],
}));
```

The wrapper calls your function with only `platform` and `mode`. Other Re.Pack
env fields such as `context`, `reactNativePath`, or `devServer` are not
forwarded, so derive `context` from the config file location as above. The
returned configuration must contain a `plugins` array; Zephyr appends its
deployment plugin to it.

## Configure Module Federation and platforms

Keep the existing `ModuleFederationPluginV2` (or another plugin whose name
contains `ModuleFederationPlugin`). Zephyr reads `zephyr:dependencies` and the
plugin's `remotes`, resolves them for the platform being built, and rewrites
each resolved remote to a plain `name@url` string. Re.Pack remotes do not get
the browser runtime-loader code used by web bundlers. Use the
`zephyr-module-federation` guide for host/remote wiring and build order.
To consume per-platform remote environments from one selector, use the
`${target}` placeholder (`remote@dev-${target}` resolves `dev-ios` or
`dev-android`); see the `zephyr-module-federation` remote-resolution reference.

A host keeps its local remote declarations; Zephyr replaces those it resolves:

```javascript
new Repack.plugins.ModuleFederationPluginV2({
  name: 'MobileHost',
  remotes: {
    MobileCart: `MobileCart@http://localhost:9000/${platform}/MobileCart.container.js.bundle`,
  },
});
```

The build target is `ios` or `android`. By default it is Re.Pack's `platform`,
so each platform build resolves and publishes separately. Any other platform
or `target`, including `tap-app`, throws before your config function runs or a
Zephyr build starts. With a `var` or unset library type, the container `name`
must be a valid JavaScript identifier, such as `MobileCart`, not `mobile-cart`.

## Publication lifecycle

Zephyr uploads from each compilation's final asset-processing stage, using the
assets Re.Pack produced for that platform. A compilation with errors is not
uploaded. The optional `hooks.onDeployComplete` callback receives
the deployment URL after upload; a failing hook is logged and does not fail
the build. The deployment plugin does not skip development compilations, so
publish through the app's existing production bundle command for each platform.

## Set the Build Env

`buildEnv` is the config-file form of `ZE_ENV`: the Build Env of the upload,
which a tag's **Build Env** condition matches. It is not the name of an
application environment. A tag rule "Build Env is `production-ios`" picks up
builds whose Build Env is `production-ios`. Release builds bundle inside Xcode,
Gradle or EAS Build, which do not pass shell or `package.json` script variables
on, so set it in the app's `zephyr.config.*`; `${target}` becomes the build
target:

```javascript
// zephyr.config.cjs
module.exports = {
  buildEnv: 'production-${target}', // production-ios, production-android
};
```

Write it in plain quotes, not a template literal. A non-empty `ZE_ENV` wins
over the file, for a one-off CI override. The build log names the source:
`Using build env: production-ios (from zephyr.config)`. A plugin that rejects
the field as unknown (`ZE40002`) predates it; upgrade when authorized, or set
`ZE_ENV` in each native build. Only the `${target}` placeholder is accepted;
any other `${...}` fails config validation.

A committed `buildEnv` applies to every upload, from any machine and branch, so
a local release build moves a tag whose only condition is that Build Env.
When setting it up, either add an `isCI` or branch condition to the tag, or
set it only for CI builds:

```javascript
// zephyr.config.cjs
module.exports = {
  buildEnv: process.env.CI ? 'production-${target}' : undefined, // undefined: no Build Env
};
```

## Embed remotes for first-launch offline (optional)

Only when the user asks for remotes that load on a first launch without
network. Set `embedRemotes` in `zephyr.config.*`. It is not a `withZephyr()`
option. Type the file with `ZephyrRepackConfig`, exported by
`zephyr-repack-plugin`:

```ts
// zephyr.config.ts
import type { ZephyrRepackConfig } from 'zephyr-repack-plugin';

export default { embedRemotes: { exclude: ['analytics'] } } satisfies ZephyrRepackConfig;
```

In a JS config, use `/** @type {import('zephyr-repack-plugin').ZephyrRepackConfig} */`.
`true` embeds every declared remote; `exclude` lists remote names, at any level,
to leave out. `depth` (default `1`) also embeds the remotes those remotes declare:
set `depth: 2` when a remote the host loads loads remotes of its own (a Native
Shell loading a Host, for example) and those must work offline too. A remote
below the first level that cannot be embedded only warns. With `depth` above 1, use
`@module-federation/runtime` 2.5 or newer if a remote sets its own
`errorLoadRemote` fallback: older runtimes drop that fallback.
`defineConfig` from `zephyr-agent` types only the fields every integration
accepts: when the file uses it, switch the file to `satisfies ZephyrRepackConfig`.

- It requires `@callstack/repack` 5.1 or newer (`ScriptManager` hooks); older
  versions fail the build. `zephyr-native-cache` is not needed.
- Only production builds act on it. They download each remote as resolved for
  the platform and write `zephyr-remote-*` files where Re.Pack copies local
  chunks (`--assets-dest` on iOS, the `--bundle-output` directory on Android).
- A remote that did not resolve, cannot be downloaded, or has two files with the
  same name fails the build with `ZE10039` naming it, even outside CI. Fix the
  remote or add it to `exclude`.
- Runtime order per remote: network, then the embedded copy
  (`[zephyr-embed] <remote>: network unavailable; using the copy embedded in the app`).
  A remote on its embedded copy loads only embedded files: a chunk its
  `mf-manifest.json` does not list fails to load. Remotes below `depth` are not embedded.
- The plugin owns `ScriptManager.shared.hooks.load`. Keep the app free of its
  own `load` tap: one added earlier turns the embedded fallback off, and one
  added later never runs.

## Avoid misleading fixes

- Do not pass a config object to the inner call. `withZephyr()(config)` with an
  object fails when Re.Pack invokes it; wrap a function.
- Do not hard-code `target: 'ios'` in a config shared by both platforms. An
  explicit `target` overrides `platform`, so the Android build would resolve
  and publish as iOS.
- Do not treat a successful bundle as publication. Errors while Zephyr
  configures the build, such as a failed remote resolution or an invalid
  container name, are logged and the deployment plugin is not added, unless
  `ZE_FAIL_BUILD=true` makes them fail the build. Upload errors are likewise
  logged rather than thrown by default. By default, a CI build with `ZE_CI_TOKEN`
  set fails too. A denied deploy (`ZE10038`) fails any CI build when `ZE_FAIL_BUILD`
  is not set. See [Deploy denied](../troubleshooting.md#deploy-denied).
- Do not put credentials in `ZE_PUBLIC_*`; those values are client-visible.

## Verify completion

Run the authorized bundle command for each required platform with the app's
package runner. Confirm the platform bundle and container files are emitted and
Zephyr reports a successful upload with a version URL for that platform. A
build without credentials can show local bundle correctness, not deployment.
Report that distinction, per platform.

On failure, keep the actionable Zephyr error and fix the matching config,
platform, or credential issue. Do not suppress errors or claim that one
platform's publication covers the other.
