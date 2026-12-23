# Reporter options

Use this reference when the Parcel reporter needs options or builds more than one Parcel target. This reference describes
behavior of the installed `parcel-reporter-zephyr` release, checked with Parcel
2.16.4.

## Project-local reporter module

Parcel loads reporters from `.parcelrc` and uses the module's default export.
The package's named `createZephyrReporter(options)` returns a reporter of the
same kind as the default export, so a project file can configure it:

```javascript
// zephyr-reporter.js
const { createZephyrReporter } = require('parcel-reporter-zephyr');

module.exports = createZephyrReporter({
  hooks: {
    onDeployComplete(info) {
      console.log(`Zephyr deployment: ${info.url}`);
    },
  },
});
```

```json
{
  "extends": "@parcel/config-default",
  "reporters": ["...", "./zephyr-reporter.js"]
}
```

Relative paths resolve from the `.parcelrc` file. Options are optional:
`target` (`'web'`, `'ios'`, or `'android'`), `hooks`, `mfConfigs`,
and `federation`. An unsupported target throws when
the module is loaded.

With one complete container the reporter also sends the legacy `mfConfig`
field. For several containers, supply the full `mfConfigs` array.

## Output paths for multiple targets

The reporter maps each emitted file to a snapshot path:

- With one `distDir`, paths are relative to that directory.
- With several `distDir`s, paths are relative to their nearest shared parent
  directory. For example, `dist/client` and `dist/server` publish as
  `client/...` and `server/...`.
- When the only shared parent is the filesystem root, each path is prefixed
  with its sanitized Parcel target name.
- Two different files that map to the same snapshot path fail the publication
  instead of overwriting each other.
