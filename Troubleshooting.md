# Troubleshooting

| Message / symptom | Cause and fix |
| --- | --- |
| `bubblewrap (bwrap) not found: install bubblewrap to run plugins, or use --no-sandbox` | Install `bubblewrap` on the host. `--no-sandbox` exists but removes isolation. |
| `confirmation required: run interactively or pass --yes` | A permission or remove confirmation needs a terminal; run interactively or pass `--yes` (install/upgrade/remove). |
| `permissions for plugin "..." were not approved` | The approval prompt was answered `n` (or input ended); installation was aborted and cleaned up. |
| `upgrade of plugin "..." aborted: permissions not approved` | The new manifest requests different permissions and the diff was refused; nothing was changed. |
| `repository "..." has no tags` | Plugins must be installed from semver tags. Create a tag matching `manifest.json`'s `version`. |
| `no stable tag found in repository` | Only prerelease tags exist; pass `--pre` or `--version <tag>`. |
| `tag "..." not found in repository` | Requested version does not match any tag; available tags are listed in the error. |
| `manifest version "..." does not match tag "..."` | The tag version and `manifest.json` version must match; fix the manifest or the tag. |
| `plugin "..." is already installed` | Remove it first or use another name. |
| `plugin "..." is a local development install and cannot be updated/upgraded` | Local `--local` installs track your working tree; update the source directly. |
| `plugin ... does not define Commands` | `main.lua` must define the global `Commands` table (there is no `Create` entrypoint anymore). |
| `missing command; run 'lugo <cmd> help' for available commands` | Invoke the plugin with a subcommand, e.g. `lugo lbp help`. |
| `unknown command "..."; run 'lugo <cmd> help' for available commands` | The subcommand is not a function in `Commands`; check `lugo <cmd> help`. |
| `command must return a number or nil` | Handler return values must be a number (exit code) or `nil`. |
| `invalid command name "..."` | `LugoExec` command names may only contain letters, digits and `. _ + -`. |
| `command "..." was not approved` | The runtime approval prompt was denied or could not be shown. Declare it in manifest `permissions.commands` or answer `y`/`a`. |
| `Skipping unavailable folder "..." declared in manifest` | A manifest folder does not exist on the host; create it if the plugin needs it (or ignore if optional). |
| `Skipping local development plugin "..."` | `update`/`upgrade` skip `--local` plugins on purpose. |
| `Skipping plugin ... without bubblewrap sandbox (--no-sandbox)` | You passed `--no-sandbox`; filesystem and network isolation are disabled. |
| Plugin cannot write to its own directory or `manifest.json` | Expected: the plugin source is mounted read-only. Use `/data` or ask the user to grant a writable folder (`--write DIR`). |
| `curl: (6) Could not resolve host` / connection errors | Network is not granted: add `"network": true` to approved manifest permissions or pass `--net`. `curl` must also be in `permissions.commands` (or approved at the prompt). |
| `lugo new` cannot clone the default template | The template repository is not accessible; pass `--template <url-or-local-path>`. |
| `bwrap: Can't mount proc ... Operation not permitted` inside a container | Nested bubblewrap needs elevated container privileges; the repository `scripts/dev.sh` runs the dev container with `--privileged` for this reason. |
| Permission approvals seem stale after editing a local plugin | Local plugin manifest permissions are re-checked on every run; approve the new prompt or reset the record with `lugo remove <name>` and reinstall. |
