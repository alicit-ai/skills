# Triage a failed request

Treat approval and provider readiness as separate gates. A human decision can
authorize only the exact request it names; it cannot repair missing live
profiles, permission sets, or provider material.

1. Record the request ID and its terminal outcome before retrying. A declined,
   expired, or otherwise terminal request is not revived by a later approval;
   a new run creates a new Request that needs its own decision.
   If the child prints a successful mutation and only the final `revoke-self`
   cleanup times out, assume the mutation may have happened. Do not repeat it;
   verify with a fresh read-only run and treat the original token as
   live until its short TTL expires.
2. Confirm that the Approver sent a signed decision before diagnosing the
   Provider. If the app fails while the request remains pending, the Provider
   has not run. A local proxy error ending in `poll Control Group approval: HTTP
   404` means the pending request expired; it does not prove a Provider failure.
   Check the Approver's sanitized diagnostic log for a signing failure first.
   `alicit doctor --records --trace <trace-id>` reads the records that the
   Approver, the CLI and `alicit-observe` stored in the alicit Vault for this
   Operator. A failed command prints its `trace_id`. The Operator can press
   **Send to Alicit** on the iPhone Diagnostics screen to upload every
   buffered Approver record again.
   `alicit doctor --request <request-id>` reads the stored outcome of one
   Request and never starts an Approval.
   If the device accepts the decision but the run remains `pending` or
   the card remains visible, do not extend polling or wait for expiry. Request
   and terminal-result state must survive plugin reloads and backend
   instance changes in OpenBao logical storage. Treat disagreement between the
   device and the run as a plugin deployment or storage defect, then create
   one fresh request only after that cause has changed.
   If a native Control Group operation returns HTTP 502 before an Approval card
   exists and the plugin trace reports `operation=requests`, diagnose the
   `auth/alicit/requests` registration path before the protected handler. With
   an active Policy, a legacy native registration has no qualified Request
   Envelope and must fail closed unless the operation has a deliberately
   bounded migration or recovery path. Inspect the protected effect before any
   retry; a registration failure does not by itself prove whether it committed.
3. A command that fails in under a second with "permission denied", before
   any Approval card, usually targets the wrong Vault. A self-hosted runner's
   own environment may set `BAO_ADDR` to another OpenBao; a script that only
   sets `BAO_ADDR` when it is absent keeps that value. Export the Alicit
   OpenBao address explicitly in every script that runs Alicit on a runner.
   On a launchd runner, a Trusted Host first needs a Session Request that the
   Operator must approve within two minutes, then the Request. A Trusted Host
   session was refused the broad `operator-credentials` Profile (HTTP 403 in
   under 10 ms, 2026-09-28); unattended jobs need an exact Profile.
4. Check the server-owned chain independently: the named profile exists, its
   policy targets the mounted backend path, the provider permission set exists,
   and the backing item or provider configuration exists. Policy acceptance
   alone does not prove the provider is ready.
5. Treat missing live state as a bootstrap or persistence incident. A dev-mode
   OpenBao restart can leave repository configuration intact while erasing KV
   data and permission sets. Reconcile the exact missing state instead of
   broadening policy or asking the user to approve repeated identical requests.
6. Retry once the observed cause has changed, then verify the new request ID
   and final provider operation. If the credential plane itself still prevents
   reporting, use the sanitized local handoff in the skill's
   **Report Alicit friction** section.

On macOS, Keychain status `-25293` after replacing or rebuilding the CLI is an
executable-identity ACL failure, not an absent credential. `alicit doctor`
reports it. Run `alicit doctor --fix` in a terminal: it shows the macOS prompt
that lets the new binary read the items. Otherwise keep using the exact binary
that enrolled the Trusted Host, or delete only Alicit's `trusted-host`,
`operator-session` and `bound-operator-session` items and run `alicit enroll`
with the replacement. Never export the stored values to work around the ACL.

`no hardware Host Key is available: this machine cannot use the stored Host
Key` means the Host Key of this Trusted Host is in the Secure Enclave of
another Mac, usually after a migration or a restore. The Trusted Host
credential is not usable here and no copy can repair it. Run `alicit enroll`
on this Mac with a person present; an unattended run exits 75.

`this Trusted Host has a Host Key, and the Sign-in Request has no signature of
it` means the installed CLI is older than the one that enrolled this Host.
Update alicit through the stable promotion procedure, or run `alicit enroll`.
Do not copy a Trusted Host credential to another machine to work around it:
the alicit Vault refuses that copy by design.

A message that names a **Host Key proof** or a **bound Operator Session** is
final: stop, keep the exact message, and read
[Bound Operator Session and Host Key proof](host-key-proof.md)
before a new run. It has the one next action for each message, the one extra
Sign-in Request after an update, and what to report. Examples: `the request
has no valid Host Key proof`, `bound to a Host Key that is not the enrolled
Host Key`, `bound to another Host Key than the key of this Host`, and `the
alicit Vault can now bind the Operator Session`. Run the command at most one
more time, and keep each Operator Session token and Keychain item on its own
Host.

Keychain status `-25308` is different: the Keychain is locked and this process
cannot prompt. That is the normal state of a launchd-started runner, not a fault
to repair on the machine. Do not unlock the login Keychain by hand to get a job
moving — a Trusted Host exists to start a run with no Operator present.
Enroll the host instead; the CLI stores its credential in the mode-0600 file
ADR-0026 names and reports the path. Only the Trusted Host credential ever lives
there. See "Headless macOS Trusted Hosts" in `docs/OPERATIONS.md`.

Keychain status `-25300` is a third state, and it is not a fault at all. It is
`errSecItemNotFound`: nothing is stored under that account. After
`alicit doctor --report`, it means the Reporter was never configured on this
host, and the command says so:

```text
alicit: load Reporter: credential is absent or unavailable (Keychain status -25300);
        run 'alicit doctor --reporter-file <path|->'
```

Run that `doctor --reporter-file` command to fix it, or file through the wrapped
`gh issue create` route in the skill's **Report Alicit friction** section. Do not read `-25300` as a broken or locked
Keychain; neither the `-25293` ACL case nor the `-25308` locked case applies.

For a simulator Approver, keep one explicitly named device and UDID for the
whole diagnostic. Never run a generic test helper that creates disposable
simulators against a live Enrollment. A Debug simulator build must be launched
with `-AlicitSoftwareKey`; `SecureEnclaveSignerError` proves the installed app
cannot use the Enrollment key, not that the Provider rejected the request. If
that inaccessible key also prevents in-app reset, clear only the dedicated
simulator: terminate and uninstall Alicit, reset that simulator's Keychain,
install a normally ad-hoc-signed Debug build, launch it with the software-key
flag, and enroll once. Do not build this recovery app with
`CODE_SIGNING_ALLOWED=NO`, because the resulting linker-signed bundle lacks the
application identity Keychain access needs.
