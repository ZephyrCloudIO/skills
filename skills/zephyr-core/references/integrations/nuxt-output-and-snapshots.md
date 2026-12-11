# Output and snapshots

Use this reference for module options, custom output paths, static sites, or
`app.baseURL`. It describes behavior of the installed `zephyr-nuxt-module` release.

## Options

Set options under the `zephyr` key in `nuxt.config`:

| Option         | Default                                | Meaning                                            |
| -------------- | -------------------------------------- | -------------------------------------------------- |
| `outputDir`    | `nitro.output.dir`, else `.output`     | Nitro output root, resolved from the project root. |
| `entrypoint`   | first of `server/index.{mjs,js,cjs}`   | Server entry relative to the output root.          |
| `snapshotType` | `ssr` if an entry is found, else `csr` | Snapshot transport type.                           |
| `target`       | Zephyr's default web artifact          | One of `web`, `ios`, or `android`.                 |
| `mfConfigs`    | none                                   | Federation containers in the snapshot.             |
| `federation`   | none                                   | Build-stat metadata paired with `mfConfigs`.       |
| `hooks`        | none                                   | `ZephyrBuildHooks`, such as `onDeployComplete`.    |

An unsupported `target` throws when the module is set up. The module reads
`nitro.output.dir` and `nitro.output.publicDir` from `nuxt.config`, not from
Nitro's resolved defaults, so leaving them unset means `.output` and no
separate public directory.

## Which files are uploaded

- SSR snapshot: the whole output root, so the server entry and `public/` keep
  their emitted paths. If `nitro.output.publicDir` points outside the output
  root, its files are added under a `public/` prefix.
- CSR snapshot: `nitro.output.publicDir` when configured, otherwise the whole
  output root.
- Setting `zephyr.outputDir` ignores `nitro.output.publicDir` entirely.

For a static build with no server entry, such as `nuxt generate`, check the
`output=` path in the `Zephyr upload starting` log. Without a configured public
directory the snapshot root is the Nitro output root, with the generated pages
under `public/`. If the pages must sit at the snapshot root, point
`zephyr.outputDir` at the public directory:

```typescript
export default defineNuxtConfig({
  modules: ['zephyr-nuxt-module'],
  zephyr: {
    outputDir: '.output/public',
  },
});
```

## Entry points and base URL

An explicit `entrypoint` may be relative or absolute; leading `./` and `/` and
the output root prefix are stripped. Existence is not checked, so confirm the
file was emitted. `snapshotType: 'csr'` drops any entrypoint. When
`app.baseURL` is set, it is applied as the snapshot base path for assets and
the SSR entrypoint.

## Retries and skipped runs

Upload runs once per process from Nuxt's `close` hook; a failed attempt can be
retried if the hook fires again. The module is skipped entirely when Nuxt is
in dev mode, when `npm_lifecycle_event` is `postinstall`, when the Nuxt
command is `prepare`, or when `prepare` appears anywhere in the process
arguments.

## Module Federation metadata

A single complete container is also copied to the legacy `mfConfig` snapshot
field. With multiple containers, use the full `mfConfigs` array.
