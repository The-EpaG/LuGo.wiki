# Installation

LuGo (short for Lua-Go) is currently built from source. The CLI command is `lugo`.

## Requirements

- Linux
- Go 1.25 or newer
- Git (for `lugo new` and plugin installation)
- [bubblewrap](https://github.com/containers/bubblewrap) (`bwrap` on `PATH`) to run plugins in the sandbox
- `curl` (or another approved command) if a plugin needs network access through `LugoExec`

Install bubblewrap with your distribution package manager, for example:

```sh
sudo apt install bubblewrap
# or
sudo pacman -S bubblewrap
```

## Build from source

```sh
git clone https://github.com/The-EpaG/LuGo.git
cd LuGo
go build -o lugo .
./lugo --version
```

The default version is stored in `cmd/version.txt` (currently `1.0.2`) and embedded in the binary. You can override it at build time:

```sh
go build -ldflags "-X github.com/The-EpaG/LuGo/cmd.appVersion=1.2.3" -o lugo .
```

## Next step

Continue with [Quick Start](Quick-Start).
