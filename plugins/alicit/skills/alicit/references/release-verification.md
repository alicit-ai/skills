# Verify a release or retry failed CI jobs

Use the checkout at the reviewed commit. Record the repository, full commit,
CI run ID and attempt, installation namespace, expected StatefulSet revision,
cluster ID and serving plugin SHA-256 from the reviewed release record.

For an enrolled host running automatic release delivery, start with the
tag's `~/.local/share/alicit/release-delivery/<tag>/status.md`. Read the
journal for its immutable identities, exact pin PRs and Request IDs. The
worker resumes after interruption. Inspect an uncertain effect using the
original Request and the remote result before another write. Deployment,
client publication and a processed Internal assignment have separate receipts.
See [release delivery](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#resume-a-release-on-the-enrolled-host).

Client delivery can finish while the server waits. Read the per-release status for both. If an approved Kubernetes read reports “no route to host”, check the route and the enrolled Mac worker’s Local Network permission. Verify the next scheduled read before reporting unattended recovery.

## Verify the running mount

Run this for both `alicit` and `alicit-hosted`, using each installation's own
cluster ID and expected checksum. The namespace observer reads the active
OpenBao mount. The serving command returns the cluster ID, serving checksum and UTC observation time.
The watcher also checks the Job’s Raft health result against pod readiness times. A failed latest observation, stale
receipt, identity mismatch or checksum mismatch blocks promotion.

```sh
scripts/release-observe.py serving --namespace "$namespace" \
  --cluster-id "$cluster_id" --expected-sha256 "$plugin_sha256"
```

A prerequisite CI run can finish last and build the release under the prerequisite commit’s run title. Check the package receipt’s source and digest, the rollback rehearsal, and the Settings job in the same attempt before requesting another build.

For a new build, retain the Settings receipt from the image workflow's job summary or log. Match the immutable image digest, serving checksum, active and
Invocation Settings digests, `github-read` rule, `read` action, `allow` effect
and zero additional Wakes before pinning the candidate.

## Retry and watch a failed attempt

Read the failed main push CI run in `alicit-ai/alicit`. Confirm the exact run
ID, prior attempt and reviewed full head commit. With the supported CLI and
Operator-activated `actions.rerun_failed` operation, submit one request.

```sh
alicit run --justification "Retry the failed CI jobs for reviewed $commit in alicit-ai/alicit" \
  -- gh run rerun "$run_id" --failed --repo alicit-ai/alicit \
     --attempt "$previous_attempt" --match-head-commit "$commit"
```

Follow the [pending Approval](pending-approvals.md) while it is live. On
refusal, report the reason. If the outcome is uncertain, read the original
run before considering another request. A successful response includes
`observed_attempt`. Record that value. GitHub schedules the failed jobs and
their dependents. GitHub accepts the retry by run ID. Alicit checks the prior
attempt immediately before the POST and checks the next attempt afterward.
Coordinate concurrent retries of the same run, including retries from GitHub.

```sh
scripts/release-observe.py watch --namespace "$namespace" --commit "$commit" \
  --run-id "$run_id" --attempt "$observed_attempt" --revision "$revision"
```

The watcher uses unattended reads. It resumes after temporary redirects with
the same run, attempt and target revision. Its result records the Kubernetes
jobs and their source attempt, three Ready and updated voters on the requested
revision, and the final partition of three. On timeout or denial, keep the
last evidence and report the outstanding condition.

### Recover or stop one Actions run

Discover the active Capability Model and dry-run the exact command on the enrolled host. For the following operations, use a profile-free `alicit run --justification` that names `alicit-ai/alicit`. Each operation carries its own Policy decision.

| Command after `--` | Required evidence |
| --- | --- |
| `gh run cancel RUN --repo alicit-ai/alicit --attempt N --match-head-commit SHA` | A failed contracts or changes job in the same active CI attempt. Queued jobs alone have unknown runner availability. |
| `gh workflow run build-openbao-plugin.yml --repo alicit-ai/alicit --match-head-commit SHA` | The latest qualified main push at that SHA. Read back the candidate SHA and qualified digest from the workflow. |
| `gh run retry-clients RUN --repo alicit-ai/alicit --attempt N --match-head-commit SHA` | A failed tagged Apple job. The release worker first checks the exact local upload receipt and reconciles the subsequent attempt. |
| `gh run delete-artifacts RUN --repo alicit-ai/alicit --attempt N --match-head-commit SHA --artifact-ids IDS` | One through sixteen sorted numeric IDs, each a Docker build record of the same completed run. After a partial result, read every original artifact ID before another decision. |

A denial, changed target or unavailable signed model ends the attempt. Retain the original Request for an unknown result. For a skills repository PR, use the exact-head controlled PR merge with that repository named in the Justification. Its contents and pull-request authority is restricted to that repository.
