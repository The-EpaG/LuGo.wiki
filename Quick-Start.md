# Quick Start

This walkthrough uses the `lugo` binary you built in [Installation](Installation).

## 1. Create a plugin

```sh
lugo new my-plugin
cd my-plugin
```

This clones the `Lugo-BasePlugin` template (you can override it with `--template <url>`), resets `name`/`command` in `manifest.json`, clears the demo permissions, sets `author` from `git config user.name`, and creates an initial Git commit.

## 2. Link it for local development

```sh
lugo install --local .
```

Lugo validates `manifest.json`, creates a symlink in its plugin directory and prints a warning that local installs are for development only. As part of installation it shows the requested permissions; approve them (or pass `--yes` for non-interactive use).

## 3. Run a command

```sh
lugo my-plugin help
```

The first argument after the plugin command is the subcommand. If the subcommand is missing or unknown Lugo exits with an error suggesting `help`.

## 4. Inspect and remove

```sh
lugo list
lugo remove my-plugin
```

`lugo list` marks local plugins with `[local: /path]`. Removing a local plugin deletes only the symlink, never your source files.

## Installing a tagged plugin

Plugins are installed from Git tags. By default Lugo uses the moving `stable` tag if present, otherwise the latest stable semver tag:

```sh
lugo install <repo-url> --yes
lugo install <repo-url> --version 1.2.3 --yes
lugo install <repo-url> --pre --yes
```

See [Versioning and Tags](Versioning-and-Tags) for details.
