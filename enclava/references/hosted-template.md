# Journey: deploy a hosted template (fastest path)

Hosted templates are curated workload definitions managed by the Enclava PaaS — it
handles the runtime shape, sidecars, stable endpoint allocation, and config plumbing.
If a template matches the need, this is less work than the manual OCI path
(`deploy-oci.md`) and requires no image building or signing.

## 1. Log in and list

```bash
enclava login            # browser device flow; whoami to confirm org context
enclava template list [--json]
```

## 2. Deploy `debian-ssh-frp` (confidential SSH box)

```bash
enclava template deploy debian-ssh-frp --name shell \
  --ssh-public-key-file ~/.ssh/id_ed25519.pub
```

What the platform does: reserves a stable `host:port` endpoint on the Enclava relay,
stores that non-secret metadata, and injects the FRP relay credentials itself — the
user never handles relay credentials. The SSH public key is delivered to the workload
through a short-lived config-token path straight to the TEE.

Useful flags:

| Flag | Purpose |
| --- | --- |
| `--ssh-public-key KEY` | Key as an argument; repeatable. |
| `--no-wait` / `--ssh-timeout-seconds N` | Don't block on endpoint readiness (default waits up to 600s). |
| `--storage-password-file PATH` | Password-mode storage, no-prompt claim/unlock (same semantics as the OCI path). |
| `--log-key KEY_ID` / `--generate-log-key KEY_ID` | Bind org log-encryption to this deploy (see day-2 for the logs ceremony). `--generate-log-key` creates the key and writes its private half to `--log-private-key-file PATH`; the two key flags conflict. For a new key, give an unused path; the CLI creates the file owner-only. Do not pre-create an empty file. |
| `--set KEY=VALUE` / `--set-file KEY=PATH` | Config the template accepts, delivered to the TEE over the same channel as `deploy --set`/`--set-file` (cap#413; CLI ≥ v0.1.21). Secrets only via `--set-file`. |

## 3. Get the SSH command

```bash
enclava template ssh-command --name shell --wait
# ssh -p 20051 user@relay.enclava.me   (port allocated by PaaS)
```

The command is **fail-closed validated**: CLI and console compare the rendered command
against the stored stable endpoint, and a malformed command, wrong host, padded value,
or unexpected username is rejected rather than shown. Use `--json` when scripting.

## 4. Check state

```bash
enclava status --app shell
```

For scripts, check `status --app shell --json` → `stable_ssh_endpoint.state`
before using the endpoint. `ready` means the endpoint metadata is valid; it does
not prove SSH is reachable or storage is unlocked.

Hosted apps have no local `enclava.toml`. Pass `--app shell` to `status`, `logs`,
`unlock`, `recover`, `destroy` and `config set/get/unset`. For sensitive values use
`template deploy --set-file KEY=PATH`, not `config set` (see `day-2.md`). Generic
`deploy` is not a hosted restart command; legacy `auto-unlock disable` still loads
local `enclava.toml`.

## Notes and limits

- The user supplies the SSH public key plus owner choices such as the storage password
  or log key. Platform-managed endpoint and relay credentials stay server-side.
- Password-mode template apps follow the same ownership and recovery state machine as
  manual apps. After a restart, run `enclava unlock --app shell`; back up the mnemonic
  after the first claim.
- Unlock mode is **fixed by the template definition** — `debian-ssh-frp` is password
  mode. Auto-unlock is disabled for new use; no mode switch is offered.
- SSH lands in the workload's `web` container — a minimal device namespace. Absent
  `/dev/sev*` or sparse `lsblk` output there is a namespace artifact, not a fault;
  `enclava status` is the authoritative state.

## Other templates: `routstr-node`

`enclava template deploy routstr-node --name <app>` is zero-config: the Routstr node
generates its Nostr identity, secret key and wallet on first boot, and the template
allows public-internet egress (it must reach Cashu mints, Nostr relays and model
providers). What an agent needs to know:

- **The first-boot admin password exists only in the logs.** Generate a log key at
  the first deploy (`--generate-log-key KEY_ID --log-private-key-file PATH`); without
  a bound key `enclava logs` refuses `encrypted_logs_required` and the one-time
  password is unreachable. It is printed once per fresh node; a redeploy never
  reprints it.
- **Configuration lives in the app's own dashboard** (`https://<domain>/admin`):
  providers, pricing, mints, relays, and the public `HTTP URL` that triggers the
  Nostr listing. `template deploy --set`/`--set-file` deliver environment config the
  same way `deploy` does.
- **Restarts need `enclava unlock --app <app> --password-file …`** (password mode).
  Until then the app hostname cannot serve at all — a locked guest fails TLS (the
  certs live on the sealed volume), not a friendly 423; `enclava status` shows
  `TEE: locked`. Through v0.1.22 this could appear beside `Status: partial`.
  Since v0.1.23, when the platform reports `running` or `partial` and the CLI
  attests a locked guest, it prints `Status: locked` and an unlock hint. For
  scripts check `enclava unlock-status --app <app> --json` (see `day-2.md`).
- **It holds funds**: `/app/.wallet` and `/data` are on the encrypted volume.
  `enclava key backup` after the claim exports the recovery path to that volume —
  it does not copy the wallet; losing the password and the backup loses the sats.

The walkthrough, including the verification story (image and signer from
`template list --json`, `enclava verify` against a published policy):
https://docs.enclava.dev/use-cases/routstr-node
