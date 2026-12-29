# Journey: day-2 — status, logs, config, domains, recovery, lifecycle

For apps that already exist (either on-ramp). The unlock state machine and
secret-handling rules live in the skill spine (`../SKILL.md`) — this file assumes them.

## Status and triage

```bash
enclava status [--app NAME] [--json]
```

Read `Status`, `TEE` and `Unlock`. For startup failures, check `failed_step`
(the init stage, when supplied) and `tee_error` (the diagnostic). Hosted status
can name the step even when there's no error text.

Since v0.1.23, an attested locked guest changes a platform `running` or `partial`
report to `Status: locked`. `status --json` includes the suggested unlock command
in `next_actions`. Don't infer a lock from `partial` alone.

For automation use `enclava unlock-status --app NAME --json` (omit `--app` for
all apps in the org). Check each `apps[]` row: require `verified: true` before
acting on `state`. Otherwise read `reason`; even `locked` can be an unverified
platform report. A verified row comes from an attested TEE running an org-signed
deployment.

## Logs (tenant-encrypted; needs a one-time ceremony)

Tenant logs are end-to-end encrypted — the platform cannot read them. To stream:

```bash
enclava login --approve-logs                          # grant this CLI session log access
enclava log-key generate --app NAME --key-id logs-laptop-2026q3
# tenant-held X25519 key: private key stays local; only the public key is registered
# (re)deploy so the app is bound to the key — or select an existing one at deploy time
enclava logs --app NAME -f --log-private-key-file <private-key-file>
```

`log-key list/select/revoke` manage the registered keys (`log-key list --json` for
scripted inventories — one key-entry shape for both app- and org-scoped views).
Losing the private key means
losing log access (data itself is unaffected).

## Config secrets

```bash
enclava config set FEATURE_FLAG=enabled --app NAME  # non-secret example
enclava config get --app NAME --json               # key names only
enclava config unset FEATURE_FLAG --app NAME
```

All three take `--app NAME` for hosted or manual apps; omit it to use the name in
`enclava.toml`. `config set` writes to the attested TEE, not the local TOML file.
The running process keeps its environment until the next boot (restart or redeploy,
then unlock in password mode).

`config set` takes `KEY=VALUE` arguments, not files. Keep sensitive values out of
local process arguments and shell history: use `--set-file KEY=PATH` with `deploy`
or `template deploy`. The workload still receives the value in its environment.

## Custom domains

An app can have **one custom domain**. For a first domain:

```bash
enclava domains add app.example.com --app NAME
# Publish the TXT record and, if printed, the ACME delegation CNAME. Wait for DNS.
enclava domains verify app.example.com --app NAME
enclava domains list --app NAME --json
```

- Neither challenge record routes traffic. Point the hostname itself to the
  platform domain (`Points at` when shown; otherwise check `domains list`). Use
  a CNAME for a subdomain or your provider's ALIAS/ANAME at the zone apex.
- Verification is not certificate issuance. An existing app can restart to pick
  up the route; unlock it again if needed. The certificate picks up the name on
  the next deploy. Use the app's normal deployment path.
- To intentionally replace a different domain, add `--replace` to **both** `add`
  and `verify`. Re-verifying the current name needs no replacement flag.
- Only to remove a route: `enclava domains remove app.example.com --app NAME`.
  This is not a setup step.

## Rollback and destroy

```bash
enclava rollback --app NAME [--to DEPLOYMENT_ID]   # defaults to previous deployment
enclava destroy --app NAME [--force]
```

- `rollback` without `--to` asks for confirmation of the default (previous)
  deployment; unattended runs pass `--to <deployment-id>`.
- `destroy` asks for double confirmation (yes/no, then type the app name) unless
  `--force` — agents pass `--force` only on explicit user instruction (spine's
  automation contract).
- **Busy 409** (`app mutation already in progress`): an in-flight deployment holds the
  app's mutation lease. Not an error to fix — wait for it to settle (watch `status`),
  then retry. On hosted, a queued destroy may also complete on its own after the
  in-flight operation finishes.
- A hosted `queued` response is not a completed destroy. Wait for completion
  before reusing the name. Destroy deletes data; if teardown fails, retry when
  the workload is reachable rather than assuming it was removed.

## Ownership, recovery, key hygiene (password mode)

The mnemonic is an independent recovery representation of the owner seed — not a
copy of the password. Practical rules:

1. **After the first deploy/claim**:
   `enclava key backup --out "$HOME/.enclava/my-app-recovery.json"` — the backup
   snapshots the whole org keystore (deploy keys + every stored app mnemonic), so
   re-run it after **every new app claim**; earlier backups omit apps claimed later.
   Verify with `enclava key status [--json]` what's covered locally.
   If the claim succeeded but its response was lost, an owner with the bootstrap
   key and password can use `enclava export-mnemonic --app NAME --password-file PATH`
   to store the same mnemonic in the protected keystore, then repeat the backup.
   It does not print the mnemonic or reset a lost password.
2. **Lost password, have mnemonic**:
   ```bash
   enclava recover --app NAME --mnemonic-file M --new-password-file P
   ```
   Requires a **freshly booted, locked TEE** — against a long-running pod it returns
   `recovery_requires_locked_init_verifier`; restart the workload (platform-side pod
   restart / redeploy) and retry. Recover leaves storage unlocked; a follow-up
   `enclava unlock` reporting "not locked" is expected, not a bug.
3. **Rotation**: `enclava change-password --app NAME` (old → new password; both can
   come from files via `--current-password-file`/`--new-password-file` for scripted runs).
   `enclava key restore <backup>` re-derives local key material from a backup (e.g.
   new laptop) — after which `deploy`/`claim` work again.
4. **Same-name recreation**: if `destroy --abandon-teardown` recorded a waiver,
   `stale_owner_seed` blocks recreation. Choose another name or ask the operator
   to resolve the waiver. Do not recover a new app with an old app's mnemonic.
5. **Unattended restarts** (v0.1.23+): run `enclava unlock-agent --app NAME=PASSWORD_FILE`
   on a signed-in machine you control. Confirm the org owner's public key out of
   band and trust it locally first. Use an owner-only password file, never the
   password itself. The agent polls by default, verifies the guest and org-signed
   deployment, and reads the file again for each unlock. Update it after rotation.
   For a single restart use `enclava unlock --app NAME --password-file PATH`.
   Platform auto-unlock remains disabled for new use.

If both password and mnemonic are gone, the encrypted volume is unrecoverable by
design — the platform cannot help; say so plainly rather than suggesting tricks.

## What not to reach for

- There is no CLI path to read config plaintext back; the control plane does not store
  it, and there is no platform-side "reset" for owner secrets. Anything promising
  otherwise is a misunderstanding of the trust model.
- A verification/attestation failure that blocks startup is the system working as
  designed — diagnose the named cause (`tee_error`, signature mismatch, policy), don't
  hunt for a bypass.
