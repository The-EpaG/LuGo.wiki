# Host API

LuGo exposes these globals to `main.lua`.

## `LugoLog(level, message)`

Writes a log line.

- `level`: one of `LogLevels.DEBUG`, `LogLevels.INFO`, `LogLevels.ERROR`
- `LogLevels.INFO` and `LogLevels.DEBUG` go to stdout
- `LogLevels.ERROR` goes to stderr
- `DEBUG` lines are printed only when LuGo runs with `--debug`

```lua
LugoLog(LogLevels.INFO, "Starting")
LugoLog(LogLevels.DEBUG, "Details visible with --debug")
LugoLog(LogLevels.ERROR, "Something went wrong")
```

## `LugoManifest()`

Returns a copy of the plugin metadata read from `manifest.json`, with folder paths resolved by LuGo:

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Plugin name |
| `version` | string | Plugin version |
| `command` | string | Plugin command (`command` or `name`) |
| `description` | string | Description (may be empty) |
| `author` | string | Author (may be empty) |
| `folders` | table | Array of tables with `path` (resolved absolute path) and `mode` (`read` or `read-write`) |

Changing the returned table has no effect on the manifest.

```lua
local info = LugoManifest()
LugoLog(LogLevels.INFO, info.name .. " " .. info.version .. " by " .. info.author)
```

## `LugoExec(command, argsTable)`

Runs a command **inside the sandbox** and captures its output.

```lua
local code, stdout, stderr = LugoExec("echo", { "hello" })
```

- `command`: command name (letters, digits, `. _ + -` only; no paths or slashes)
- `argsTable`: array of string arguments (may be `nil`)
- returns: `exitCode` (number; `-1` if the command could not be started), `stdout` (string), `stderr` (string)

### Approval rules

- If `command` is listed in the approved manifest `permissions.commands` (or was previously remembered as "always"), it runs directly.
- Otherwise LuGo asks the user at runtime: `Plugin "..." wants to run: <command> <args>. Allow? [y]es/[n]o/[a]lways`.
  - `y`: allowed for this call only
  - `n`: denied; `LugoExec` raises a Lua error (`command "..." was not approved`)
  - `a`: allowed and remembered in `approvals.json` for future runs
- Without an interactive terminal or pre-approval, the call fails.

Use `pcall` if you want to handle a denial gracefully:

```lua
local ok, code, out, err = pcall(LugoExec, "uname", { "-s" })
if not ok then
    LugoLog(LogLevels.ERROR, "Not allowed: " .. tostring(code))
    return 1
end
```

`os.execute` and `io.popen` are not available; `LugoExec` is the only way to run commands. Output is captured (`stdout`/`stderr` strings), not streamed to the terminal.
