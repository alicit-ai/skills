# Bound Operator Session and Host Key proof

A Host with a Host Key keeps a bound Operator Session. The CLI signs each
request of that Operator Session with the Host Key, and the alicit Vault acts
on the request only with that Host Key proof. The Operator Session works only
on its own Host.

A refusal is final. The CLI stops the command, sends the request one time,
and sends no Sign-in Request. Do the same: one failed command, one diagnosis,
at most one new run.

## Recover from a refusal

1. Stop at the first message that names a Host Key or a bound Operator
   Session. Keep the exact message, the command, its exit status and the UTC
   time. This step is complete when no retry runs.
2. Find the message in the table below. It gives the one next action.
3. If the refused command was a write, read its effect before a new run. The
   alicit Vault accepts the proof of a write one time, so the first write can
   be complete.
4. Take the action of the table. Run the command one more time only when the
   table says so and the cause has changed.
5. Prove the repair with one real `alicit run` that completes. An
   `alicit doctor` report does not sign with the Host Key.
6. Report to the Operator, also when the new run passes.

## Messages

| The message contains | Cause | Action |
|---|---|---|
| `the request has no valid Host Key proof: the proof is missing, invalid, used or expired` | The alicit Vault refused the proof of this one request. It does not say which rule. | Compare the clock of the Host with a network time source. The limit is 30 seconds fast or one minute slow. Correct the clock, then run the command one more time. A second refusal on a correct clock needs the Operator: stop and report. |
| `bound to a Host Key that is not the enrolled Host Key of its Host; sign in again` | The alicit Vault has no usable Host Key for this Host. The Host Enrollment is revoked, expired or replaced. The CLI revoked the Operator Session and deleted the stored copy. | With a person present, run one `alicit run`: it sends one Sign-in Request. When that Sign-in Request fails, stop: the Operator runs `alicit enroll` on the Host. |
| `this alicit Vault could not check the Host Key proof` | A fault of the alicit Vault (HTTP 500), not of the Host. | Stop. A new Sign-in Request does not help. Report Alicit friction. |
| `the stored Operator Session is bound to another Host Key than the key of this Host` | The Host enrolled again after the Operator Session started. | With a person present, run one `alicit run`: it sends one Sign-in Request. An Unattended run exits 75: end the pass. For a command that never signs in, run `alicit doctor --fix`, then one `alicit run`. |
| `needs the Host Key of this Host, and the Host credential is unavailable` | This process cannot read the `trusted-host` item. The Operator Session is kept. | Run `alicit doctor --json` and follow the Keychain triage of the main skill. |
| `the alicit Vault bound the new Operator Session to another Host Key` | The stored Host credential and the alicit Vault name different Host Keys. The CLI stored nothing. | Stop. The Operator runs `alicit enroll` on the Host. |
| `the diagnostics of the stored Operator Session need a Host Key proof` | `alicit-observe` cannot sign for the bound Operator Session. | Run one `alicit run` on this Host, then start `alicit-observe` again. |

## The one extra Sign-in Request

`the alicit Vault can now bind the Operator Session to the Host Key of this
Host. This Host signs in one time for a bound Operator Session` is expected
one time after an update. It is not a refusal.

- The Operator approves it as each Sign-in Request. An Unattended run never
  sends it.
- When it fails, or the Operator declines it, that one command fails. Run the
  command one more time: the CLI uses the old Operator Session and does not
  ask again.
- The CLI then revokes the old Operator Session. A run of another process on
  this Host loses its Invocation at that moment, one time. Read the effect of
  that run before you start it again.

## What to report

Give the Operator these facts:

- The exact message, the command, the exit status and the UTC time.
- The Host, and whether the refused command ran on the Host that signed in.
- The clock comparison and its result.
- Each action that you took, and the result of the one new run.
- The effect of the refused write, if the command was a write.

When the machine that got the refusal is not the Host that signed in, its
Operator Session is a copy. Tell the Operator to revoke that Operator
Session.

For a fault of the alicit Vault, or a second refusal on a correct clock, use
"Report Alicit friction" in the main skill. The Operator checks that the
alicit mount passes the header `Alicit-Host-Key-Proof`. Read
[Bound Operator Session](https://github.com/alicit-ai/alicit/blob/main/docs/OPERATIONS.md#bound-operator-session).

## Guardrails

- Keep each Operator Session token, Keychain item and Host credential on its
  own Host. A copy on another machine cannot make a Host Key proof, and the
  alicit Vault refuses it by design.
- Keep the stored items. `alicit doctor --fix` and `alicit enroll` are the
  only repairs. `alicit enroll` needs a person present, and
  `alicit doctor --fix` can show a macOS prompt.
- Run each refused command at most one more time. Each new Sign-in Request
  can wake the Operator.
