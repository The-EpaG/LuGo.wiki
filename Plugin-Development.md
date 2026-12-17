# Plugin Development

A LuGo plugin is a Git repository containing:

- `manifest.json` — metadata and requested permissions
- `main.lua` — the plugin code, exposing a global `Commands` table
- semver Git tags — one per released version

## `manifest.json`

```json
{
    "name": "LuGo-BasePlugin",
    "version": "1.0.1",
    "command": "lbp",
    "description": "Example LuGo plugin",
    "author": "The-EpaG",
    "permissions": {
        "folders": [
            { "path": "~/.config/lugo-demo", "mode": "read" }
        ],
        "commands": ["echo", "curl"],
        "network": true
    }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `name` | yes | Plugin name and installation directory. Cannot be empty, `.`, `..` or contain `/` or `\`. |
| `version` | yes | Semver version; must match the installed Git tag. |
| `command` | no | Command that runs the plugin; defaults to `name`. No whitespace. |
| `description` | no | Shown by `lugo list`. |
| `author` | no | Available to the plugin through `LugoManifest()`. |
| `permissions` | no | Requested resources; see [Permissions and Sandbox](Permissions-and-Sandbox). |
| `permissions.folders` | no | List of `{ "path": ..., "mode": "read" \| "read-write" }`. Paths must be absolute or start with `~`/`$HOME`. No duplicates. |
| `permissions.commands` | no | List of command names the plugin may run without asking. Allowed characters: letters, digits, `. _ + -`. |
| `permissions.network` | no | Boolean; whether the plugin needs network access. |

If a `permissions.folders` entry does not exist at runtime, it is skipped with a warning instead of failing the run.

## `main.lua` and `Commands`

`main.lua` must define a global table `Commands` mapping subcommand names to functions:

```lua
local function version(args)
    local info = LugoManifest()
    LugoLog(LogLevels.INFO, info.name .. " " .. info.version)
    return 0
end

local function greet(args)
    local name = args[1] or "world"
    LugoLog(LogLevels.INFO, "Hello " .. name)
    return 0
end

Commands = {
    version = version,
    greet = greet,
}
```

- **Dispatch**: `lugo myplugin greet Bob` calls `Commands.greet` with `args = {"Bob"}` (arguments after the subcommand, 1-indexed table).
- **Return value**: a number used as the process exit code (`0` success); `nil` is treated as `0`; any other type is an error.
- **No default command**: if the subcommand is missing or not a function in `Commands`, LuGo exits with an error like `unknown command "foo"; run 'lugo myplugin help' for available commands`.
- **Help convention**: provide a `help` subcommand listing available commands. LuGo's error messages point users to `lugo <command> help`.
- **Lua errors** abort the run with a non-zero exit code and show the error message.

There is no `Create` entrypoint: the `Commands` table is the only contract.

## Plugin files and self-modification

LuGo runs the plugin with its source directory mounted **read-only**. A plugin cannot modify its own files or `manifest.json` without an explicit grant (`--write` on the plugin directory or an approved manifest folder) or `--no-sandbox`. `LugoManifest()` returns a copy of metadata, so changing the returned table does not alter the manifest.

## Available Lua libraries

LuGo runs Lua 5.1 through gopher-lua with a restricted library set:

- available: base (without `os.execute`), `package`, `table`, `string`, `math`, `coroutine`, `io` (without `io.popen`), `os` (without `execute`)
- not loaded: `debug`
- no built-in socket/HTTP library: network access happens through approved commands using `LugoExec` (for example `curl`)

See [Host API](Host-API) for the LuGo-specific functions.
