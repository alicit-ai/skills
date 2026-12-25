# Find the right Alicit operation

Use this index to choose a surface. Start with the [installed CLI and release
checks](global-cli.md) when behavior depends on which release is running.
Use [discovery](discovery.md) for configured access and plan the exact
operation before execution. A plan or catalog entry does not grant authority.

| Agent CLI command | Use |
|---|---|
| `alicit help` | Find the supported commands on this installation. |
| `alicit doctor` | Check health, discover access, read Request evidence, or report friction. |
| `alicit enroll` | Enroll the local execution host. |
| `alicit run` | Plan or run an exact operation. Use the routes below to choose access. |

| When the Operator asks to… | Use |
|---|---|
| Check the installed CLI, Vault, Host, or Operator Session | `alicit help`, `alicit --version`, and `alicit doctor --json`. Start with the read-only report. `doctor --fix` may require interaction. |
| Recover a tagged client retry, dispatch an image, cancel failed CI or clean up Docker build records | Use the exact-run [release operations](release-verification.md#recover-or-stop-one-actions-run). |
| Enroll a Trusted Host | `alicit enroll` on the execution host. Use the Approver for Host invitations and pass single-use invitations on stdin. Read [Trusted Hosts](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#trusted-hosts-and-operator-imports). |
| Use or recover Host CIBA Poll on an explicitly enrolled Host | Use the normal `alicit run` and Approver workflow. During a confirmed drain, recover admitted Requests by original ID and pause new work until the Operator reopens admission or re-enrolls the Host on the legacy path. Verify the Provider outcome before retrying. See [Host CIBA Poll](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#enrolled-host-ciba-poll) and [pending Approvals](pending-approvals.md). |
| Recover from a refused Host Key proof, or from a message about a bound Operator Session | Stop at the first refusal and read [Host Key proof](host-key-proof.md). Run the command at most one more time, prove the repair with one `alicit run`, and report the exact message. |
| Find configured Profiles, Providers, Capabilities or Git Targets without a Wake | `alicit doctor --catalog --json`. Read [discovery](discovery.md) for coverage and session requirements. |
| File or triage an issue, inspect CI, or check a release | Use the [GitHub runner](github-runner.md) and [issue tracker](issue-tracker.md). Tie CI evidence to the reviewed commit and read back any mutation. |
| Retry a failed main CI run or watch its rollout | Follow [release verification](release-verification.md). Bind the attempt to the reviewed commit and read back the Kubernetes result and StatefulSet revision. |
| Roll out a Vault image or recover a held promotion | Follow [Build and pin the image](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#build-and-pin-the-image). For a versioned release, bind the image and its Settings receipt to the release tag’s commit. Follow pending source CI before dispatching another build. Use the current two-pin workflow and matching verified base. Compare both Vaults' rendered workloads, review floors and live identities before requesting the reviewed change. Check the serving plugin and signed smoke results before promoting the Staging digest to Hosted. |
| List a PR's changed files, mark it ready or return it to draft | Follow the [PR workflow](pull-requests.md) for the exact repository, numeric PR, compatible Capability Model, and verified result. |
| Commit, fetch, push, create or merge a PR | Read [commit signing](commit-signing.md) and [pull requests](pull-requests.md). Git uses the local workspace and an explicit destination ref. Choose the merge route using live signing state. |
| Run AWS, Bao/Vault, or Kubernetes work | Use [command-derived access](command-access.md). For pod exec, one-off Approval, time-limited rules, or standing access, use [Kubernetes exec overrides](kubernetes-exec.md). |
| Choose an exact Profile, request explicit access, or run a multi-credential consumer | Use [discovery](discovery.md), [explicit access](explicit-access.md), or [batches](batches.md) as appropriate. Use [Provider proposals](provider-proposals.md) for reviewed native operations. |
| Diagnose or resume a pending Request | Use [pending Approvals](pending-approvals.md), `alicit doctor --request <request-id>`, and `alicit doctor --records --trace <trace-id>`. Verify the operation's effect before any retry. |
| Report Alicit friction | Use `alicit doctor --report` or follow “Report Alicit friction” in the main skill. |
| Promote a stable CLI or check marketplace delivery | Read [global CLI use](global-cli.md). Check the release, the installed binary, and the installed skill independently. |

## Operator operations

Check `alicit-ops help` for exact flags. Use the qualified checkout and the
[build and session procedure](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#trusted-hosts-and-operator-imports).
This binary is separate from the distributed agent CLI. An expired session
can require a Sign-in Request. Prepare the change and show the reviewed target
before any signed activation.

| Command family | Use |
|---|---|
| `alicit-ops settings` | Read effective Settings, inspect or edit a draft, and request signed activation. See [Settings policy](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#settings-policy-adr-0107) and [exec overrides](kubernetes-exec.md). |
| `alicit-ops policy` | Test or digest Cedar locally and request activation of a reviewed Policy revision. See [Cedar activation](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#web-cedar-activation-adr-0132). |
| `alicit-ops capabilities` | Use `capabilities show --json` to inspect live coverage through the installed CLI. Check `found`, the digest, generation and Provider operation. Digest a candidate locally or request signed activation separately. |
| `alicit-ops tenants` | Inspect Tenant Membership and Provider visibility. Use the reviewed Operator flow for changes. |
| `alicit-ops signing` | Manage or verify the Signing Record using the [TestFlight runbook](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#testflight-release). |
| `alicit-ops testflight` | Release, assign a processed build, or work with TestFlight feedback. Symbol uploads are optional. Only request the PostHog credential when `ALICIT_POSTHOG_SYMBOLS_ENABLED=true`. Hold a backend-dependent Release PR until the serving Vault digest and populated signed smoke are verified. For a timed-out workflow, follow [ordinary upload reconciliation](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#reconcile-an-ordinary-testflight-upload) using the reserved source, app, version and build. For Vault Test, select `app=hosted-test`, `upload=false`, the preserved `recover_build` and existing Internal testers. Verify processing and Internal visibility, and finish assignment without another upload when Apple received the build. |

Host invitations and Allowances live in the iPhone and Android Approvers.
Use the Approver for signed decisions and History revocation of a live Invocation.

## Remote MCP

The gateway exposes the following prefixed tools. The remote server has no
local workspace and returns projected results. Use the execution Host for
local Git, workspace files, interactive streams, and Operator writes. Check
the tool schema and deployed version before using a source feature.

| Tool | Use |
|---|---|
| `alicit_plan` | Plan a proposed run with no Request or Wake. Complete the local checks if the plan says the execution host is required. |
| `alicit_discover` | Pass `scope: command_access` for wake-free typed tool discovery. Configured access discovery can start a Sign-in Request. |
| `alicit_aws`, `alicit_bao`, `alicit_kubectl`, `alicit_flux` | Plan or execute published native operations against one configured destination. |
| `alicit_github` | Run one covered GitHub command with remote-supported authority. Use the local reviewed merge route for merges. |
| `alicit_result` | Resume a pending call by `call_id`. Keep polling the same call rather than submitting another operation. |
| `alicit_cancel` | Cancel a call by `call_id`. Read back any possible effect if the command had already started. |
| `alicit_request` | Read a retained Request by `request_id` without starting authentication or an Approval. |
| `alicit_diagnostics` | Read sanitized diagnostics, optionally by `trace_id`. |
| `alicit_settings` | Read active Settings, including signed overrides when the server exposes them. A missing session can start a Sign-in Request. |
| `alicit_catalog` | Inspect the Settings resource catalogue, including GitHub action decisions. It uses the remote Operator Session. For local access discovery without a Wake, use `alicit doctor --catalog` on the enrolled host. |

For GitHub calls, pass issue or pull request text inline with `--body`.
When a body, attachment, or typed API field comes from a file or stdin, plan
and run the command on the execution Host that owns the input. The MCP planner
and GitHub tool refuse these inputs before a Request. Read back the issue or
pull request on the named repository after an approved write.

On a Host advertising typed commands, call the family with `mode: plan`, an `operation`, and
the exact `target`. The result identifies Requested Access. Change to
`mode: execute` and supply a reviewable Justification to make the Request.
The alicit Vault checks the signed MCP command grant and Policy. A refusal
ends the attempt. Report its reason and the exact destination.

For Flux reconcile, generate a UUIDv7 `idempotency_key` once. Use the same
input and key if the initial response is lost, then follow `alicit_result`
with the `call_id`. For `outcome_unknown`, check the marker with a separate
`get_kustomization` call on the same target using `reconcile_call_id`. Use
`reconcile_observed` as controller evidence and inspect `ready` separately.
Keep both the Sign-in Request ID (when the Host needs a Session) and the
credential Request ID for Approval evidence. An enrolled Host reports
`denied` when the issuer denies access and `expired` when the decision window
closes. Report the Request ID and consult its recorded outcome before
attributing a denial to the Operator. The UUIDv7 timestamp starts a 24-hour
window for same-key retries, result, and cancel. Read the
[MCP command specification](https://github.com/alicit-ai/alicit/blob/main/docs/specs/mcp-command-parity.md)
for the exact fields and retention.
