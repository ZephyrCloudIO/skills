# Module Federation metadata

Use this reference when a Rollup build forwards
federation metadata through `mfConfigs` and `federation`. This reference
describes behavior of the installed `rollup-plugin-zephyr` release.

## What the options do

Rollup has no federation container discovery here. `mfConfigs` lists every
independently published container. `federation` carries the paired build-stat
records. The plugin forwards both to the upload and does not build, rewrite,
or load any container.

```typescript
import { withZephyr } from 'rollup-plugin-zephyr';

withZephyr({
  mfConfigs: [
    { name: 'cart', filename: 'cart/remoteEntry.mjs' },
    { name: 'checkout', filename: 'checkout/remoteEntry.mjs' },
  ],
  federation: [
    { name: 'cart', remote: 'cart/remoteEntry.mjs', library_type: 'module' },
    { name: 'checkout', remote: 'checkout/remoteEntry.mjs', library_type: 'module' },
  ],
});
```

Use the actual names and filenames emitted by the build. Both arrays are optional.

## Single and multiple containers

With exactly one complete `mfConfigs` entry, the plugin also sends it as the
legacy single `mfConfig`. The single `federation` record then fills the
dashboard's singular `remote`, `mf_manifest`, `library_type`, `exposes`, and
`shared` fields.

With several containers, only the full arrays are sent and those singular
fields are cleared. Do not reorder the arrays to promote a "primary" container,
because the plugin intentionally never selects one.
