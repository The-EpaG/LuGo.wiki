# Permissions and Sandbox

LuGo runs plugins inside [bubblewrap](https://github.com/containers/bubblewrap) (`bwrap`) with all namespaces unshared and cleared environment.

## Runtime rules

| Resource | Declared in manifest and approved | Not declared/approved |
| --- | --- | --- |
| Host folder | Visible (read or read-write as declared) | Invisible, unless granted with `--read`/`--write` |
| Network | Available | Blocked, unless `--net` is passed |
| Command (`LugoExec`) | Runs without asking | Runtime prompt `yes`/`no`/`always` |
| Plugin data directory `/data` | Always available read-write | — |
| Plugin source | Mounted read-only | — |

## Manifest permissions

```json
"permissions": {
    "folders": [
        { "path": "/etc/alsa", "mode": "read" },
        { "path": "~/.config/pulse", "mode": "read-write" }
    ],
    "commands": ["ffmpeg", "pactl"],
    "network": false
}
```

- Folder paths must be absolute or start with `~` or `$HOME`.
- Mode is `read` or `read-write`.
- Folders are mounted inside the sandbox at the same absolute path.
- Missing manifest folders are skipped at runtime with a warning.

## Approvals

- On `lugo install` (and `install --local`) LuGo prints the requested permissions (with resolved paths) and asks for approval.
- `--yes` approves without prompting. Without a terminal and without `--yes`, installation fails with `confirmation required: run interactively or pass --yes`.
- Refusing permissions aborts the installation (or upgrade) without modifying installed files.
- On `upgrade`, if the remote manifest changes permissions, LuGo prints a diff (`+ folder ...`, `~ command ...`, `+ network`, etc.) and asks again. The new approval is stored only after a successful upgrade.
- For local installs, if the manifest permissions change, the next run asks again.
- Approvals are stored per plugin in `~/.config/lugo/approvals.json` (or `$XDG_CONFIG_HOME/lugo/approvals.json`), with file mode `0600`.
- "Always" command approvals are stored in the same record and cleared if the manifest permissions change.

## Inside the sandbox

Read-only mounts:

- system: `/usr`, `/bin`, `/lib`, `/lib64`, `/sbin`
- system config needed by commands/network: `/etc/ld.so.cache`, `/etc/resolv.conf`, `/etc/hosts`, `/etc/nsswitch.conf`, `/etc/host.conf`, `/etc/protocols`, `/etc/services`, `/etc/ssl`, `/etc/ca-certificates`, `/etc/pki` (only those present on the host)
- the plugin source directory at its absolute host path
- manifest folders with mode `read` and `--read` folders (mounted at the same absolute path)

Read-write mounts:

- `/data` — the plugin data directory (`~/.local/share/lugo/data/<plugin>` or `$XDG_DATA_HOME/lugo/data/<plugin>`)
- manifest folders with mode `read-write` and `--write` folders (at the same absolute path)

Other:

- private tmpfs at `/tmp`, minimal `/dev` and `/proc`
- the `lugo` binary is bound read-only at `/lugo` and re-invoked with the hidden child command `__exec`
- environment is cleared and set to `PATH`, `HOME=/data`, `LUGO_DATA=/data`, `TMPDIR=/tmp`
- namespaces: `--unshare-all --die-with-parent --new-session`; `--share-net` only when network is granted (manifest `network: true` approved, or `--net`)

## Limits and caveats

- Linux only; requires `bwrap`. If `bwrap` is missing LuGo refuses to run the plugin (fail-closed) unless you explicitly pass `--no-sandbox`.
- `--no-sandbox` runs the plugin without bubblewrap: filesystem and network isolation no longer apply. Not recommended.
- No native network library in Lua: network use requires an approved command such as `curl` via `LugoExec`.
- The plugin data directory `/data` is the only location always writable by the plugin.
- A plugin cannot modify its source or manifest while sandboxed.
- CPU/memory limits are not enforced.
- Extra folders granted with `--read`/`--write` must exist; `--write` overrides `--read` on the same folder. Granting `/` is rejected.
