# LuGo Wiki

**LuGo** (short for **Lua-Go**) is a lightweight CLI written in Go that installs and runs Lua plugins inside a [bubblewrap](https://github.com/containers/bubblewrap) sandbox. The CLI command is `lugo`. Plugins only see the plugin source (read-only), their own data directory, and the folders or network access you explicitly approve.

## Start here

- [Installation](Installation) — build LuGo from source
- [Quick Start](Quick-Start) — create, link and run a plugin
- [CLI Reference](CLI-Reference) — commands and flags

## Plugin development

- [Plugin Development](Plugin-Development) — manifest and `Commands` table
- [Host API](Host-API) — `LugoLog`, `LugoManifest`, `LugoExec`
- [Permissions and Sandbox](Permissions-and-Sandbox) — approvals, folders, network, limits
- [Versioning and Tags](Versioning-and-Tags) — semver tags, `update`, `upgrade`
- [Local Development](Local-Development) — `lugo install --local`
- [Linting](Linting) — lint script and CI
- [Examples](Examples) — walkthrough of `LuGo-BasePlugin`

## Reference

- [Paths and Configuration](Paths-and-Configuration)
- [Troubleshooting](Troubleshooting)
