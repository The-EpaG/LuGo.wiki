# Paths and Configuration

## Host paths

### Plugin directory

Resolved in this order:

1. `$LUGO_PLUGIN_DIR` if set
2. `$XDG_DATA_HOME/lugo/plugins` if `XDG_DATA_HOME` is set
3. `~/.local/share/lugo/plugins`

Each installed plugin is a directory named after `manifest.json`'s `name` (or, for local development installs, a symlink to your source directory).

### Plugin data directory

Resolved in this order:

1. `$XDG_DATA_HOME/lugo/data/<plugin>` if `XDG_DATA_HOME` is set
2. `~/.local/share/lugo/data/<plugin>`

Inside the sandbox it is mounted read-write at `/data`, and the environment is set to:

- `HOME=/data`
- `LUGO_DATA=/data`
- `TMPDIR=/tmp`
- `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

### Approvals

Approval records and always-allowed commands are stored in:

1. `$XDG_CONFIG_HOME/lugo/approvals.json` if `XDG_CONFIG_HOME` is set
2. `~/.config/lugo/approvals.json`

The file is written atomically with mode `0600` (directory `0700`).

### Temporary files

- Clone staging: hidden directories `.lugo-tmp-*` inside the plugin directory (ignored by `lugo list`)
- Upgrade backups: hidden directories `.lugo-backup-*` inside the plugin directory's parent (restored on failure, removed on success)
- Command approval IPC: a temporary Unix socket directory under the system temp directory, passed into the sandbox and removed after the run

### Default template

`lugo new` clones `https://github.com/The-EpaG/Lugo-BasePlugin.git` by default. Override with `--template <url>` (for example a local path or another Git URL).
