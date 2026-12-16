# CLI Reference

## Internal commands

| Command | Description |
| --- | --- |
| `lugo install <url> [--version <tag>] [--pre] [--yes]` | Install a plugin from a Git repository at a semver tag |
| `lugo install --local <path> [--yes]` | Development install: create a symlink to a local plugin directory |
| `lugo new <name> [dir] [--template <url>]` | Create a new plugin from the `Lugo-BasePlugin` template |
| `lugo list` | List installed plugins with description and `[local: /path]` marker |
| `lugo update [--pre] [plugins...]` | Check the remote for a newer semver tag |
| `lugo upgrade [--pre] [--yes] [plugins...]` | Upgrade plugins to the latest tag (with backup/rollback) |
| `lugo remove <name> [--yes] [--keep-data]` | Remove plugin or symlink, data directory and approvals |
| `lugo --version` | Print version/build info |

### Command flags

- `install --version <tag>`: tag or version to install (`1.2.3`, `v1.2.3`, exact tag, or `stable` for the moving stable tag). Without `--version`, Lugo prefers the `stable` tag if present, otherwise the latest stable semver tag.
- `install --pre`: include prerelease tags when choosing the latest version.
- `install --local <path>`: link a local directory instead of cloning a repository.
- `install --yes`, `upgrade --yes`: approve requested permissions without asking.
- `new --template <url>`: template repository URL (default: `https://github.com/The-EpaG/Lugo-BasePlugin.git`).
- `update --pre`, `upgrade --pre`: consider prerelease tags.
- `remove --yes`: remove without confirmation (required in non-interactive mode).
- `remove --keep-data`: keep the plugin data directory.

## Running plugins

```sh
lugo [global flags] <command> [args...]
```

The first non-flag argument is matched against the `command` field in installed plugins' `manifest.json` (defaults to the plugin `name`). Lugo forwards the remaining arguments to the plugin's `Commands` table.

Global flags must come **before** the plugin command:

| Flag | Description |
| --- | --- |
| `--read DIR` | Grant read-only access to a host folder (repeatable, mounted at the same absolute path) |
| `--write DIR` | Grant read-write access to a host folder (repeatable, overrides `--read` on the same folder) |
| `--net` | Grant full network access to the plugin process |
| `--no-sandbox` | Run without bubblewrap (not recommended) |
| `--debug` | Show `LugoLog(DEBUG, ...)` messages |

Examples:

```sh
lugo --debug lbp logs
lugo --read ~/Music lbp folder
lugo --write ./out lbp data
lugo --net lbp net
```

## Exit codes

- `0`: success.
- Plugin handler return value: used as exit code (`nil` returns `0`).
- `1`: Lugo error (unknown command, missing `Commands` table, failed approval, sandbox/runtime error, etc.).
