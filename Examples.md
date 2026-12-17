# Examples

`LuGo-BasePlugin` is the reference template and a set of runnable examples. Its `manifest.json` requests:

```json
"permissions": {
    "folders": [
        { "path": "~/.config/lugo-demo", "mode": "read" }
    ],
    "commands": ["echo", "curl"],
    "network": true
}
```

Install it locally to try the examples:

```sh
lugo install --local /path/to/LuGo-BasePlugin --yes
```

## Commands

| Command | What it demonstrates |
| --- | --- |
| `lugo lbp version` | `LugoManifest()` name/version from the manifest |
| `lugo lbp author` | `LugoManifest()` author |
| `lugo lbp help` | Usage line and command list built from the `Commands` table |
| `lugo lbp logs` | `LugoLog` with `DEBUG`, `INFO`, `ERROR` (`--debug` shows `DEBUG`) |
| `lugo lbp exec` | `LugoExec("echo", ...)` with a pre-approved command |
| `lugo lbp exec-ask` | `LugoExec("uname", ...)` with a runtime `yes/no/always` prompt |
| `lugo lbp data` | Writing and reading a file in the private `/data` directory (`LUGO_DATA`) |
| `lugo lbp folder` | Reading a file from a manifest folder granted `read` |
| `lugo lbp net [url]` | Running approved `curl` with manifest `network: true` |
| `lugo lbp nope` | Unknown subcommand error with `help` hint |

### Folder example

Create the demo folder and file, then run the command:

```sh
mkdir -p ~/.config/lugo-demo
echo "hello from the granted folder" > ~/.config/lugo-demo/demo.txt
lugo lbp folder
```

If the folder does not exist, LuGo prints `Skipping unavailable folder ...` and the command reports that the file is missing.

### Command approval example

`uname` is not listed in `permissions.commands`, so:

```sh
lugo lbp exec-ask
```

asks:

```text
Plugin "LuGo-BasePlugin" wants to run: uname -s. Allow? [y]es/[n]o/[a]lways
```

- `y`: runs once
- `n`: fails with `Comando non approvato: command "uname" was not approved`
- `a`: runs and saves `uname` in `always_commands` in `approvals.json`

### Network example

```sh
lugo lbp net
lugo lbp net https://example.com
```

The manifest grants `network: true` and approves `curl`; DNS configuration and CA certificates are mounted read-only in the sandbox automatically. Without network permission, the same call fails to connect or resolve the host.

### Logs example

```sh
lugo lbp logs
lugo --debug lbp logs
```

This shows `INFO` on stdout and `ERROR` on stderr; `--debug` adds the `DEBUG` line.
