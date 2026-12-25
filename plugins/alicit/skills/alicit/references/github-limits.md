# GitHub adapter limits

Twelve GitHub adapter limits fail quietly or with a misleading message:

- `gh pr checks` prints a warning before any Sign-in or credential Request:
  the App token cannot read `statusCheckRollup` (`Resource not accessible by
  integration`). This is check-rollup access, not an Approval or Provider
  readiness failure. The warning does not change the command's authority or
  stop its execution. Read the PR's identity and current head with an explicit
  GET of `repos/<owner>/<repo>/pulls/<number>`, then use repository-scoped
  `gh run list` and `gh run view` calls. Compare each returned `headSha`
  (REST `head_sha`) with the PR's `head.sha` before judging CI; a filter alone
  is not proof. Actions results do not enumerate all non-Actions required
  checks. See [read CI with repository-scoped Actions](github-runner.md)
  for complete commands. Do not request broader authority for check rollups.
- For full patch output, `gh pr diff` can fail with HTTP 403 on the PR-read
  token. Fetch the PR's head through the controlled Git route and compare it
  locally. Use `gh pr diff --name-only` for the repository-scoped changed-file
  read described in the [PR workflow](pull-requests.md).
- A `gh api` endpoint outside the runner table (for example
  `repos/<owner>/<repo>/hooks`) is refused by the runner. Use
  `alicit run --profile github-operator-all -- gh api ...` for it.
- A `gh` started inside `sh -c` does not get the approved token: the adapter
  prepares only a `gh` that is the direct child. On a host with a stored `gh`
  login, the nested `gh` silently runs as that login, outside the approval
  (#198). On a host without one, its output is empty, not an error. Never nest
  `gh` in a shell: loop in the outer shell and start one
  `alicit run -- gh ...` per call.
- An API call outside one repository, such as `gh api orgs/<org>/repos` to
  create a repository, is refused before approval: the adapter needs a
  `repos/<owner>/<repo>/...` endpoint right after `api`. No Profile creates a
  repository. Ask the Operator to create it, then push through
  `alicit run -- git push`.
- A query string in the endpoint, such as
  `gh api "repos/<owner>/<repo>/actions/runs?head_sha=<sha>"`, is refused with
  `GitHub API endpoint contains a query string`. Pass each parameter as
  a field instead: `gh api repos/<owner>/<repo>/actions/runs --method GET -f head_sha=<sha>`.
  A path segment with a character outside `A-Za-z0-9_.-` is refused with
  `GitHub API endpoint contains an unsafe path segment`. This includes a
  branch name with an encoded slash (`branches/research%2Flearnings`). To read
  such a branch, list it by prefix:
  `gh api repos/<owner>/<repo>/git/matching-refs/heads/research --method GET`.
  Keep stderr: with `2>/dev/null` the refusal looks like a missing branch.
- `gh api repos/<owner>/<repo>/actions/jobs/<id>/logs --method GET` prints
  nothing and says `the response contains terminal escape sequences`. Add
  `--allow-escape-sequences`, write the log to a file, and strip the codes
  before you search it. GitHub serves a job's log only after the job ends.
- `gh pr ready` requires a compatible CLI and the active draft-transition
  Capability Model. Check that support before requesting the operation.
  Inspect the same PR after an unconfirmed outcome. See the
  [PR workflow](pull-requests.md).
- `gh pr view --json mergeCommit` fails with `Resource not accessible by
  integration (repository.pullRequest.mergeCommit)`. Request `state,mergedAt`
  instead. After an uncertain `gh pr merge`, read that state before any retry:
  a merge that a second call reports as `already merged` did succeed.
- `gh api --paginate` is refused before authentication while its reported
  empty output remains unresolved (#408). Read one page per call with the
  endpoint immediately after `api` and `--method GET -f per_page=100 -f page=<n>`.
- A `gh api .../actions/runs -f head_sha=<sha>` result can hold runs of other
  commits. Keep only `select(.head_sha == "<sha>")` before you judge CI, and
  wait until each expected workflow appears.
- `gh pr merge` with a Profile that has no pull request scope (for example
  `github-skills-write`) fails with `Resource not accessible by integration
  (repository.pullRequest)`. After commit-signing activation, use
  [Approved Merges](commit-signing.md). Before activation, where no
  `github-<repo>-pr-merge` Profile exists,
  merge with `--profile github-operator-all` and
  `gh api repos/<owner>/<repo>/pulls/<n>/merge --method PUT -f merge_method=squash -f sha=<head>`.
  `gh workflow run` also needs `github-operator-all`; `alicit-workflows` is not
  a `github-<permission-set>` Profile. Each such call is one phone approval, so
  ask the Operator before a run of many (for example one delete per artifact).
