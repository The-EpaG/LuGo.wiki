# Installation

Lugo is currently built from source.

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
git clone https://github.com/The-EpaG/Lugo.git
cd Lugo
go build -o lugo .
./lugo --version
```

Optional: embed a version at build time:

```sh
go build -ldflags "-X github.com/The-EpaG/Lugo/cmd.appVersion=1.2.3" -o lugo .
```

## Next step

Continue with [Quick Start](Quick-Start).
