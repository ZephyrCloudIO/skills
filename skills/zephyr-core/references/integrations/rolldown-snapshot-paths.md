# Snapshot paths

Use this reference when choosing `output.dir` or debugging missing files in a
published Rolldown snapshot. This reference
describes behavior of the installed `zephyr-rolldown-plugin` release.

## How `output.dir` becomes a prefix

In `writeBundle`, the plugin passes Rolldown's `output.dir` value, exactly as
configured, to Zephyr as the snapshot base path. Rolldown reports `undefined`
when `dir` is omitted or when `output.file` is used. Zephyr then normalizes
that value:

- `undefined`, `''`, `'.'`, `'./'`, and `'/'` add no prefix.
- Leading and trailing slashes are removed. `'dist'` and `'./dist/'` both become
  `dist/`.
- An absolute path keeps all of its segments. `dir: path.resolve('dist')`
  therefore publishes under a prefix that contains the machine's directory
  names.
- A value containing `..` adds no prefix.

The prefix is applied to every uploaded file except paths ending in
`index.html`. With `dir: 'dist'`, `index.html` is published at the root while
`main.js` is published as `dist/main.js`. A page that references `./main.js`
then fails to load its script.

If the existing config already sets `dir` and the app is served from the
snapshot root, report the mismatch. Rolldown writes to `dist` when `dir` is
omitted, so removing an explicit `dir: 'dist'` removes the prefix and leaves
the local output location unchanged. Removing any other `dir` value also moves
the local output, which other tooling may depend on. Make either change only
when it is authorized.
