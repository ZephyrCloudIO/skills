# Publication details

Use this reference for integration options, deployment hooks, or uploaded file
selection. It describes behavior of the installed `zephyr-astro-integration` release.

## Options

`withZephyr()` takes an optional `ZephyrAstroOptions` object:

| Option       | Default                       | Meaning                                         |
| ------------ | ----------------------------- | ----------------------------------------------- |
| `target`     | Zephyr's default web artifact | One of `web`, `ios`, or `android`.              |
| `mfConfigs`  | none                          | Federation containers in the snapshot.          |
| `federation` | none                          | Build-stat metadata paired with `mfConfigs`.    |
| `hooks`      | none                          | `ZephyrBuildHooks`, such as `onDeployComplete`. |

An unsupported `target` throws when `withZephyr()` is called. The package
re-exports the `ZephyrAstroOptions`, `ZephyrBuildHooks`, and `DeploymentInfo`
types.

```typescript
import { defineConfig } from 'astro/config';
import { withZephyr } from 'zephyr-astro-integration';

export default defineConfig({
  integrations: [
    withZephyr({
      hooks: {
        onDeployComplete(info) {
          console.log(`Deployed ${info.url}`);
        },
      },
    }),
  ],
});
```

## Lifecycle

- `astro:config:setup` adds a Vite plugin that rewrites `ZE_PUBLIC_*` reads.
- `astro:config:done` creates the Zephyr engine from Astro's project root.
- `astro:build:done` starts a Zephyr build, collects the output directory, and
  uploads it.

`astro dev` does not run `astro:build:done`, so it never publishes.

## Uploaded files

Ordinary sites upload the files in Astro's client output directory, skipping
`.map` files, `node_modules`, `.git`, `.DS_Store`, and `thumbs.db`. A
directory read failure is only logged as a warning and can leave the upload
empty, so treat an empty or unexpectedly small publication as a failure to
investigate.

## Module Federation metadata

A single complete container is also copied to the legacy `mfConfig` snapshot
field. With multiple containers, use the full `mfConfigs` array.
