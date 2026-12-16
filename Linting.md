# Linting

## Plugin linting (`Lugo-BasePlugin`)

The template repository includes `scripts/lint.sh`:

```sh
./scripts/lint.sh
```

It checks:

- `manifest.json`: valid JSON, valid plugin name, semver `version`, command name, string `description`/`author`, folder paths and modes, command names, boolean `network`;
- `main.lua`: valid Lua syntax, a global `Commands` table with only function handlers, at least one handler, and a `help` handler.

The Lua check needs a Lua interpreter (`lua5.1` in CI); `python3` is used for the JSON checks. If no Lua interpreter is installed the script skips that part with a warning.

## CI

`.github/workflows/ci.yml` in `Lugo-BasePlugin` runs `scripts/lint.sh` on push to `main` and on pull requests targeting `main`. CI installs `lua5.1` before running the lint script. On push to `main`, after lint passes, a `tag` job reads `version` from `manifest.json`, creates and pushes the tag `v<version>`, then force-updates the moving `stable` tag only if the version tag push succeeded; the job fails if that tag already exists (leaving `stable` untouched).

Automated integration tests for plugins are not part of CI yet. To try your plugin locally, use a local install and run its commands:

```sh
lugo install --local .
lugo <your-command> help
```

## Lugo repository checks

In the Lugo repository:

```sh
go vet ./...
go test ./...
go build -o lugo .
```

The repository also includes a `Containerfile` and `scripts/dev.sh` (`test`, `vet`, `build`, `shell`, `image`) to run these checks inside an ephemeral Docker container that mounts only the source tree. CI runs `go vet`, `go test` and `go build` on push to `main` and pull requests targeting `main`. On push to `main`, after tests pass, a `tag` job reads `cmd/version.txt`, creates and pushes the tag `v<version>`, then force-updates the moving `stable` tag only if the version tag push succeeded; the job fails if that tag already exists (leaving `stable` untouched).
