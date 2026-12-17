# Local Development

For plugin development use a local install instead of tagging a release:

```sh
lugo install --local /path/to/my-plugin
# or from inside the plugin directory
lugo install --local .
```

What it does:

- validates `manifest.json` in the local directory;
- asks for permission approval (or accepts automatically with `--yes`);
- creates a symlink `<plugin dir>/<name>` pointing to the absolute path of your plugin;
- prints a warning: local installs are for development only and not recommended for normal use.

## Immediate edits

Because LuGo runs the plugin through the symlink, edits to `main.lua` or `manifest.json` apply on the next run without reinstalling.

If the manifest permissions change, the next run asks again for approval.

`lugo list` shows the plugin with a local marker:

```text
  - LuGo-BasePlugin (v1.0.1) - Example LuGo plugin [local: /path/to/plugin]
```

## Removal

`lugo remove <name>` on a local install removes only the symlink, never your source directory. Data directory and approval record are removed too (use `--keep-data` to preserve the data directory).

## Sandbox and read-only source

Even for local installs, the resolved source directory is mounted read-only inside the sandbox. The plugin cannot modify its own files while sandboxed.

`lugo update` and `lugo upgrade` do not apply to local development installs.
