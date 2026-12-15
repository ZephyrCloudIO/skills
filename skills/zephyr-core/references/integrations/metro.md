# Configure Metro for Zephyr

## Setup

Read the app's existing `metro.config.js`, `react-native.config.js` or
`rnef.config.mjs`, and installed React Native, Metro, and
`@module-federation/metro` versions before editing. Keep the existing Metro and
federation configuration. Install `zephyr-metro-plugin` as a development
dependency only when dependency changes are authorized.

For a project using `nativeRuntime`, follow [Native runtime selection](#native-runtime-selection) before applying the standard upload steps.

The standard integration has two separate parts:

- `withZephyr()` is configuration-only and never uploads. Inside a
  `bundle-mf-host` or `bundle-mf-remote` run it targets that command's
  `--platform`, resolves the remotes passed to it, writes
  `assets/zephyr-manifest.json`, and rewrites `ZE_PUBLIC_*` reads into runtime
  lookups. Outside one (Metro or Expo dev server, plain `react-native bundle`)
  and without `target`, it does not configure Zephyr (no login, requests or
  manifest); it only compiles `ZE_PUBLIC_*` reads to their build-time values,
  writing a transformer module under `node_modules/.zephyr-metro/`. With
  `target` set outside a command, it configures Zephyr for that platform.
- The `bundle-mf-host` and `bundle-mf-remote` commands publish. They wrap the
  commands from `@module-federation/metro`, which is loaded from the app's own
  dependencies and is not a declared peer of this package.

Wrap the Module Federation Metro config, then register the commands:

```javascript
// metro.config.js
const { getDefaultConfig } = require('@react-native/metro-config');
const { withModuleFederation } = require('@module-federation/metro');
const { withZephyr } = require('zephyr-metro-plugin');

const config = withModuleFederation(getDefaultConfig(__dirname), {
  name: 'MobileCart',
  exposes: { './Cart': './src/Cart.tsx' },
});

module.exports = withZephyr()(config);
```

```javascript
// react-native.config.js
const { zephyrMetroReactNativeCli } = require('zephyr-metro-plugin');

module.exports = {
  commands: [...zephyrMetroReactNativeCli().commands],
};
```

For RNEF, add `zephyrMetroRNEFPlugin()` to the existing `plugins` array of
`rnef.config.mjs` instead. Merge rather than replace existing entries.

The package declares peers `metro >=0.70.0` and `react-native >=0.60.0`. The
commands are stricter: `@module-federation/metro@2.9.0` declares Metro packages
`^0.82.1`, `react-native >=0.79.0`, and `@babel/types ^7.25.0`. Upgrade only
when authorized.

## Configure Module Federation and platforms

Keep the federation container in `withModuleFederation(...)`. The commands read
it from the global that `withModuleFederation` sets while Metro config loads. A
missing config fails with a misleading message: `ZE00000: Unknown error:
Library name {{library_name}} must be a valid identifier...`. When that
template text appears with the placeholder unfilled, check that
`metro.config.js` wraps its config in `withModuleFederation` rather than
renaming the container. Before
bundling, Zephyr resolves `zephyr:dependencies` and federation `remotes`, then
rewrites each resolved remote to the plain `name@url` form that Metro accepts,
preferring the remote's manifest URL.
Use the `zephyr-module-federation` guide for host/remote wiring and build order.
To consume per-platform remote environments from one selector, use the
`${target}` placeholder (`remote@dev-${target}` resolves `dev-ios` or
`dev-android`); see the `zephyr-module-federation` remote-resolution reference.

Metro publishes native bundles only. Every entry point accepts `ios` or
`android` and rejects any other value, including `tap-app`, before Zephyr
creates a build. The publication platform comes from the command's
`--platform`; publish each platform with its own command run:

```bash
npx react-native bundle-mf-remote --platform ios
npx react-native bundle-mf-remote --platform android
```

`withZephyr()` takes the platform from that `--platform`; do not parse argv or
set an environment variable for it. `withZephyr({ target })` is optional and
accepts the same two values. Inside a command `--platform` wins: a `target`
that differs is ignored, with one warning per command naming both values;
remove `target` when you see it. Outside a command `target` opts in to
configuring Metro for that platform (login, remote resolution, manifest file,
dev-server manifest endpoint). Its `remotes` option only feeds the runtime
manifest; it is separate from the federation `remotes`.

This is the behavior of `zephyr-metro-plugin` releases after 1.10.0. Version
1.10.0 and older need `target`: without it they resolve remotes for `web`, and
they configure Zephyr on every Metro config load, including the dev server.

## Publication lifecycle

After the wrapped bundle command finishes, Zephyr uploads every file under
`<project root>/dist/<platform>`, the default output of the upstream remote
command. A missing directory publishes no bundle files, which the source treats
as normal for host bundles written elsewhere, such as by the Xcode bundling
phase. For custom output paths, RNEF details, or a hand-written command
wrapper, read [publication commands](metro-publication-commands.md).

## Set the Build Env

`buildEnv` is the config-file form of `ZE_ENV`: the Build Env of the upload,
which a tag's **Build Env** condition matches. It is not the name of an
application environment. A tag rule "Build Env is `production-ios`" picks up
builds whose Build Env is `production-ios`. Release builds bundle inside Xcode,
Gradle or EAS Build, which do not pass shell or `package.json` script variables
on, so set it in the app's `zephyr.config.*`; `${target}` becomes the
`--platform` value:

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
option. Type the file with `ZephyrMetroConfig`, exported by
`zephyr-metro-plugin`:

```ts
// zephyr.config.ts
import type { ZephyrMetroConfig } from 'zephyr-metro-plugin';

export default { embedRemotes: { exclude: ['analytics'] } } satisfies ZephyrMetroConfig;
```

In a JS config, use `/** @type {import('zephyr-metro-plugin').ZephyrMetroConfig} */`.
`true` embeds every declared remote; `exclude` lists remote names, at any level,
to leave out. `depth` (default `1`) also embeds the remotes those remotes declare:
set `depth: 2` when a remote the host loads loads remotes of its own (a Native
Shell loading a Host, for example) and those must work offline too. A remote
below the first level that cannot be embedded only warns. With `depth` above 1, use
`@module-federation/runtime` 2.5 or newer if a remote sets its own
`errorLoadRemote` fallback: older runtimes drop that fallback.
`defineConfig` from `zephyr-agent` types only the fields every integration
accepts: when the file uses it, switch the file to `satisfies ZephyrMetroConfig`.

- It needs `zephyr-native-cache` installed and `ZephyrNativeCache.register()`
  called at startup: only its native module reads the embedded files. Without
  it the build warns, and at runtime the app logs
  `[zephyr-embed] <remote>: zephyr-native-cache is not registered` and behaves
  as if the option were off.
- Only production `bundle-mf-host` runs act on it. They download each remote as
  resolved for the platform and write `zephyr-remote-*` files next to
  `--bundle-output` (iOS: `--assets-dest` when set). The release build then
  packages them, and the build log names the directory. Development bundles and
  `bundle-mf-remote` skip it, so a host can share the file with its remotes.
- A remote that did not resolve or cannot be downloaded fails the build with
  `ZE10039` naming it. Fix the remote or add it to `exclude`; do not remove the
  option to get a green build.
- Runtime order per remote: network, then the last manifest the network served
  (at launch or in an update check) when every bundle it lists is cached, then
  the embedded copy
  (`[zephyr-embed] <remote>: network unavailable; using the copy embedded in the app`).
  Remotes below `depth` are not embedded.

Verify by listing `zephyr-remote-*` files in the `.app` or the APK
(`unzip -l app-release.apk | grep zephyr-remote-`). A fresh install launched
offline should then render the remotes.

## Avoid misleading fixes

- Do not expect `withZephyr()` alone to deploy. Its success log states that no
  artifacts were uploaded; register a publication command.
- Do not pass `--output` to move a remote bundle out of `dist`. Zephyr still
  reads `dist/<platform>` and can miss the new output or upload stale files.
- Do not derive `target` from `process.argv` or an environment variable, and
  do not gate `withZephyr()` on the command name. It follows `--platform` and
  does not configure Zephyr outside the publication commands unless `target`
  is set.
- Do not load an object- or promise-exported `metro.config.js` before the
  publication command in the same process. Node caches that evaluation, and
  the command fails because `withZephyr()` ran without its platform.
- Do not set `global.__METRO_FEDERATION_CONFIG` by hand to silence the missing
  config error. Fix the `withModuleFederation` wrapping in `metro.config.js`.
- Do not put credentials in `ZE_PUBLIC_*`; those values are client-visible.

## Native runtime selection

Use the opt-in pilot only with a supporting SDK, API and Zephyr-hosted
Cloudflare worker. Confirm both apps are public and in one project, with one
Metro remote and a standard environment hostname per OS. Keep any existing
protections. Stop on unsupported settings, private apps, nested remotes,
environment overrides or approval-gated targets.

1. Generate a private record per platform with
   `createNativeShellRecord({ projectRoot, platform, shellApplicationUid, shared, capabilities })`
   from `zephyr-metro-plugin`. Use the shell's actual singleton shares and
   installed Expo version. Keep the record with the store build. An update
   for an older build needs that build's record. Never compare a remote's
   Expo fingerprint to a shell's fingerprint.
2. Set `nativeRuntime` in each app's `zephyr.config.*`. Use `role: 'remote'`
   and `shellRecord: '../shell/native-${target}.json'` in the remote. Keep
   the literal placeholder. Supply any required `capabilities`. Apply
   `withZephyr()` before `withModuleFederation` in the remote. Require
   exact shares with `import: false` in the remote and eager providers in
   the shell. Fix any missing modules or permissions before proceeding.
3. An authorized remote upload with a Zephyr CI token stages a version.
   Capture the snapshot, version ID, immutable manifest URL and SHA-256 of
   its exact uncompressed bytes. The host uses `role: 'shell'` with the
   same record, `dependencyUrlMode: 'version'`, `embedRemotes: true` and
   `nativeRuntime.selection` containing `applicationUid`, `manifestUrl`,
   `manifestDigest`, `origin` and `environmentId`. Use the remote app UID
   and the matching environment origin and lowercase UUID. Omit `runtimeManifest`.
4. Register the cache before loading the remote. Call
   `ZephyrNativeCache.confirmNativeRelease()` only after its first healthy
   render. Test an offline install, a cold restart, an older binary and
   failed activation recovery. A build or stage is separate from promotion.
5. For an authorized promotion, check the exact store build, snapshot,
   OS and runtime ID. Use the application native-releases API with the
   expected revision and a fresh operation UUID. Reuse the UUID only for
   an identical retry by the same actor. After a timeout or 503, inspect
   history for a pending write before retrying. Confirm edge publication.
6. Verify the revision, snapshot and digest at
   `/.well-known/zephyr/native/v1/{environmentId}/{platform}/{runtimeId}.json`
   on the environment host. Each selection uses a separate `ze_envs` key.
   The worker resolves the active snapshot locally. Allow for KV propagation
   before declaring success. Never edit KV directly, call the API from the
   device or substitute the ordinary URL on a miss.
7. Roll back with a new revision targeting a previously approved snapshot
   for the same fingerprint. Revoke with `?revoke=true` to stop future
   lookups. Check history and the public route. Revocation leaves existing
   cached and embedded copies on devices.

## Verify completion

Run the authorized publication command for each required platform with the
app's package runner. Confirm the bundle exists under `dist/<platform>` and
that the command printed `Bundle artifacts uploaded to Zephyr.` followed by
`Success.`, which appear only after publication resolves. A Metro dev server or
`react-native bundle` run without `target` does not contact Zephyr. Report
that distinction.

On failure, keep the actionable `ZephyrError` and fix the matching config,
platform, or credential issue. Do not suppress errors or claim that a build
for one platform deployed the other.
