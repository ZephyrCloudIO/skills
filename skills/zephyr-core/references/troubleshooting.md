# Troubleshooting

Use this file for common Zephyr setup and build failures.

## First checks

- Confirm the stack is using the right SDK/plugin.
- Confirm the project is a git repo with a remote, branch, and commit.
- Confirm the user is authenticated and has access to the target app/org.
- Confirm the Zephyr integration is attached to the actual build config being executed.

## Common failure classes

### Wrong plugin for the stack

- Vite -> `vite-plugin-zephyr`
- Rspack -> `zephyr-rspack-plugin`
- Webpack -> `zephyr-webpack-plugin`
- TanStack Start, Vinext, Astro, Rspress, Nuxt, Nitro -> prefer their dedicated integration paths

### Git context missing

Common symptoms:

- app identity cannot be resolved
- build ID / auth / application UID errors
- deployment metadata is incomplete

### Auth/access mismatch

Common symptoms:

- login succeeds locally but deploy cannot write
- CI token works for one org/app but not another
- build accepts config but publish fails later
- a permission profile denies the deploy (`ZE10038`): see Deploy denied

### File skipped because it exceeds the storage limit

Start with the local warning. It names the file, provider, target and file size
once per affected edge. The CLI continues deploying, even with
`ZE_FAIL_BUILD=true` or `ZE_CI_TOKEN`. **An environment can move to a version
with a missing runtime file.** Check the affected URL, reduce or split the
bundle, redeploy and verify that the app loads. Keep a skipped source map
separately for debugging. The upload summary counts successful writes to
the primary edge. The CLI leaves skipped hashes out of its cache.

With `ze-cli deploy --format json`, inspect `skippedFiles` for affected paths
and targets. Bundler integrations that support `onDeployComplete` expose the
same list on the hook argument. Both report skips after deployment. If you
have access to remote logs, filter by `zeBuildId` and look for
`snapshot:assets:upload:skipped` events with the `skipped_too_large` outcome.

Updated edges return HTTP 413 to CLI versions through 1.11.0, which fail the
upload. Upgrade the CLI or reduce the file size. Older edges may acknowledge
a write before storage rejects it, leaving even an updated CLI unable to warn.
With an updated client, HTTP 413 on a file upload or signed PUT produces a
warning. A 413 when requesting a signed URL, uploading a required snapshot
or publishing still fails the operation.

On Akamai, EdgeKV accepts up to **999,999 encoded bytes** per value. The
500,000-byte threshold only controls routing to a configured Object Storage
bucket on the primary edge (up to 5 GB after compression per PUT).
Without a bucket, the full EdgeKV capacity remains
available. HTML, XHTML, SVG, XML, `.gz` files, Zephyr manifests, snapshots and
uploads to separate Akamai environment edges stay in EdgeKV. An oversized
required snapshot or manifest override stops publication with
`rejected_too_large`. See “Oversized asset warnings” in the installed
`zephyr-cli` README for the limits and CI checks for your version.

### Zephyr unreachable

Error code `ZE50001` (category `unreachable`) means the plugin could not reach Zephyr
or Zephyr failed on its side: network, DNS, timeout, HTTP 5xx, 408, 425 or 429. A
wrapper code such as `ZE20014` can sit on top of it; the reason line shows `ZE50001`.
Nothing in the project or the credentials needs a fix. Retry later and check
https://status.zephyr-cloud.io. By default the build still succeeds without a deploy,
except in CI with `ZE_CI_TOKEN` set. `ZE_FAIL_BUILD=true` makes it fail. Other 4xx
responses are `ZE40035` (config), not an outage. `ze-cli deploy <dir> --format json`
prints one JSON document on stdout with `error.kind: "unreachable"` and exits 1.

### Deploy denied

Error code `ZE10038` (category `forbidden`) means a permission profile on an
environment did not let the uploader deploy. Zephyr keeps the uploaded version, but no
tag or environment of the app moves. The error is
`ZE10038: Deploy denied for <app> (version kept, nothing moved)`.
The error includes a version URL only when Zephyr has confirmed that target.

Then it lists each denied environment, its profile, and what the uploader needs. When
the environment follows a tag, the line names the tag. The uploader can need the Member
or Maintainer role on the profile, a seat, the app edit role, or an org admin. An
environment without details shows `details not available`. The last line says to ask
an org admin and, when known, gives the number of owners and admins in the org. It does
not print their names, because CI logs can be public.

Fix it in Zephyr: get a grant on the profile, or change which environments the
upload's branch or tag matches. Retrying the build does not help.

Other errors fail a CI build by default only when `ZE_CI_TOKEN` is set. `ZE10038` fails
every CI build, whatever credential the build uses. To opt out, for example for one app
of a monorepo, set `ZE_FAIL_BUILD=false`, or `failBuild: false` on the webpack or Rspack
plugin. Any `ZE_FAIL_BUILD` value other than `true` opts out, an empty value too. A
local build logs the error and continues, unless `ZE_FAIL_BUILD=true` or
`failBuild: true` is set. `ze-cli deploy` exits 1 on `ZE10038` in CI and locally. With
`--format json` it prints `error.kind: "forbidden"`.

Older gateways or plugins can finish the upload before a slow permission check
returns. If a build passes but its environments did not move, check the app in Zephyr.

A Zephyr write that the API refuses with HTTP 403 and code `ENVIRONMENT_DENIED` also
gives `ZE10038`, with the same failure policy. This includes the upload itself. Its
heading is `Denied by a permission profile (nothing changed)`: nothing is kept, and the
write can be a settings change.

### Publication pending

`Publication pending` means Zephyr queued a retry after an edge write could not
be confirmed. Some destinations may already serve the new version. Check the
version in Zephyr before using it or starting another deploy. The plugin omits
deployment URLs and skips `onDeployComplete` for this upload.

`ze-cli deploy <dir> --format json` exits 0 for a queued upload and includes
`pendingPublicationId`, a null `versionUrl` and an empty `targetUrls` list.
Check for that ID before starting steps that need a live version. Set
`ZE_WAIT_FOR_DEPLOYMENTS=1` when the job must wait for edge confirmation.
Older gateways can acknowledge an upload before publication finishes without
reporting a queued retry.

An unconfirmed publication or conflict (`ZE20040`) exits with a failure.
In failure JSON schema `1.2.0`, check `error.httpStatus` and
`error.publicationAttemptId` when present. HTTP 409 with an attempt ID
identifies a pending replay. A 409 without one can indicate a different
conflict. After HTTP 504, the original attempt can still finish.

The agent submits build stats once, even if the connection drops or the gateway
returns a server error. Zephyr may already have registered the build. If the
result is unclear or HTTP 409 indicates a conflict, check the current version
and intended release before starting another build. Never resend an older build
to replace a newer release automatically.

### Deploy pending approval

A build that prints `Deploy pending approval for <app> (version uploaded; N environments
wait for approval)` uploaded a version. If the build also prints `Publication pending`,
check that publication finishes separately. Each listed environment keeps its version
until its deployment request has the approvals it needs from profile Maintainers. The build and `ze-cli
deploy` exit 0.

Each line names the environment, `pending approval`, how many approvals it needs, and
the link to the environment page where the request is approved. When the environment
follows a tag, the line names the tag. The last line counts the Maintainers who can
approve each environment (never the requester, and no names or ids, because CI logs can
be public); `nobody else can approve` means an org admin has to add a Maintainer to the
profile first, and `unknown` means Zephyr could not read them in time.

In GitHub Actions the run summary page has the same environments, approver counts and
links, one section per upload, so there is no need to search the log. In a public
repository, or when the visibility cannot be read, the summary says only that a deploy
waits for approval. The section does not change after the decision.

Fix it in Zephyr: open the link and ask a Maintainer of the environment's profile to
approve. Retrying the build creates a new request for the new version and cancels the
old one; it does not skip approval. With `--format json`, `ze-cli deploy` lists the same
environments in `pendingApprovals`, with the request id and the link, and counts the
ones it could not read in `pendingApprovalsUnreadable`.

### Docs drift to call out

- If Rspack docs and examples disagree, prefer `zephyr-rspack-plugin` from the SDK picker and examples.
- Public docs around status names have some drift; keep answers focused on immutable versions plus mutable routing targets.

## Good error docs

- Error index: `https://docs.zephyr-cloud.io/errors.md`
- Git remote missing: `https://docs.zephyr-cloud.io/errors/ze10014.md`
- Git config missing: `https://docs.zephyr-cloud.io/errors/ze10016.md`
- Auth error: `https://docs.zephyr-cloud.io/errors/ze10018.md`
- Build ID failure: `https://docs.zephyr-cloud.io/errors/ze10019.md`
