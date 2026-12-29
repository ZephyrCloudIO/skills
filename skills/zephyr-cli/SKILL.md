---
name: zephyr-cli
description: Upload build output to Zephyr with zephyr-cli (ze-cli); use when a
  stack has no Zephyr bundler plugin, when wrapping a build command or deploying
  a prebuilt directory, when managing branch-based CI preview tags, or when
  running ze-cli doctor to inspect project readiness.
metadata:
  library: zephyr-cli
  purpose: Publish build output, check readiness, or manage stable CI preview tags for an existing application.
  domain: cli
  type: core
---

# Publish build output with ze-cli

## Choose the integration

Prefer the stack's Zephyr bundler or framework plugin when one exists; the
bundled `zephyr-core` skill lists them. A plugin observes the real build graph,
while `ze-cli deploy` uploads a directory. Use `ze-cli` for stacks without a
plugin, such as plain `tsc`, `esbuild`, or `swc` builds, or for output produced
elsewhere.

Install `zephyr-cli` as a development dependency only when dependency changes
are authorized. It exposes the `ze-cli` binary. The project needs a
`package.json` and a Git repository with a remote, branch, and commit, because
Zephyr derives application identity from them.

## Pick the command

| Command                    | Use when                                                   |
| -------------------------- | ---------------------------------------------------------- |
| `ze-cli [options] <build>` | Run the build, then upload the output directory it detects |
| `ze-cli deploy <dir>`      | The output already exists in a known directory             |
| `ze-cli doctor [dir]`      | Inspecting readiness without installing, building, or auth |

```bash
ze-cli pnpm build
ze-cli deploy ./dist
ze-cli deploy ./dist --ssr
ze-cli doctor . --format json
```

For the default run command, put `ze-cli` options before the build command;
everything after the first non-flag argument is the command line. `deploy` takes
its options after the directory. `--target` accepts `web`
(default), `ios`, `android`, or `worker`. Use the CLI for worker builds;
bundler plugins do not accept `worker`.

Run mode detects the output directory statically from `npm`/`yarn`/`pnpm`
scripts (followed recursively), `tsc`, `webpack`, `rollup`, `vite`, `esbuild`,
and `swc`. Commands joined with `&&` run in order and upload their common output
ancestor. When a JavaScript config is too dynamic to analyze, run the build
yourself and use `ze-cli deploy <dir>` with the directory you know it writes.

For prebuilt Module Federation output, pass `--metadata <path>` if the build
emits a JSON publication sidecar. Use the bundler’s own watch mode for local
rebuilds, such as `rsbuild build --watch`.

## Manage a stable CI preview tag

Check that `ze-cli --help` lists `tag` first: older versions interpret unknown
commands as builds. These commands require the scoped CI preview tag API
and `ZE_CI_TOKEN` alone. Set `TAG` to `eph-pr-<number>` for the pull request.
Ensure it **before** publishing through the usual CLI or bundler plugin:

```bash
ze-cli tag ensure "$TAG" --app "$APP_UID" --branch "$SOURCE_BRANCH" --ci true --format json
```

Use the lowercase `app.project.org` UID and the exact PR head branch. The
unlocked tag matches the branch and CI, regardless of contributor. A conflict
with different rules is an error, not permission to overwrite the tag. Use the
returned `url` and verify it serves the new build after deployment.

Save the returned `id` before building. If the response was lost, repeat `ensure`
with the same CI token, application, PR tag and branch. `created: false` can
mean a retry recovered the original ID. Stop on conflict or a changed ID.
Only remove this lifecycle's tag with its original identity:

```bash
ze-cli tag delete "$TAG" --app "$APP_UID" --branch "$SOURCE_BRANCH" --ci true --id "$TAG_ID" --format json
```

## Authentication

In an interactive terminal, Zephyr opens a browser login when no session
exists. In CI or any non-TTY shell there is no prompt: provide `ZE_CI_TOKEN`
through the CI secret store. Never print, commit, or echo the token, and never
place credentials in `ZE_PUBLIC_*` values, which are client-visible.

## Avoid misleading fixes

- Do not treat exit code 0 from run mode as proof of upload. When ze-cli cannot
  detect an output directory it prints "Could not detect output directory.
  Skipping upload." and returns without failing. Check stderr for that line,
  or switch to `ze-cli deploy <dir>`.
- Do not add `--target` or `--metadata` after the build command in run mode;
  they would be passed to the build tool instead of ze-cli.
- Do not stack `ze-cli` on top of a build that already runs a Zephyr bundler
  plugin; that publishes twice.
- For `ZD0501`, replace `ze-cli watch` with the bundler’s watch mode, even
  when flags such as `--verbose` precede `watch`. Remove the retired CLI
  `--debounce` option and its value. Leave flags that belong to the wrapped
  build command alone.
- Branch on doctor's `status`, `exitCode`, and finding `code`, not message text.
  Doctor exits `0` when healthy, `1` with findings, `2` for an invalid project
  path or manifest, and `3` when the scan cannot complete. Its deepest checks
  cover Rsbuild and Module Federation setups.

## Verify completion

For uploads, run the authorized command with `--verbose` to see the detected tool,
output directory, and asset count. Confirm the output directory holds the
expected assets and that Zephyr reports a published version URL. Without
credentials you can verify the build and directory detection, but not
deployment. Report that distinction, and keep any actionable `[ze-cli] Error:`
message rather than retrying blindly.
