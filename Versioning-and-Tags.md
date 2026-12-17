# Versioning and Tags

LuGo installs plugins from semver Git tags only.

## Tag format

- Valid: `v1.2.3`, `1.2.3`, `v1.2.3-rc.1` (canonical semver, optional leading `v`)
- Invalid/non-semver tags are ignored during version selection
- A repository with no tags cannot be installed (`repository "..." has no tags`)

The `version` field in `manifest.json` must match the tag version (ignoring an optional leading `v`). A mismatch aborts the installation or upgrade with `manifest version "..." does not match tag "..."`.

## Installing

```sh
# default: the moving "stable" tag if present, otherwise the latest stable semver tag
lugo install <repo-url>

# include prerelease tags
lugo install <repo-url> --pre

# specific tag/version (1.2.3, v1.2.3, or exact tag name)
lugo install <repo-url> --version 1.2.3

# moving stable tag (falls back to the latest stable semver tag if missing)
lugo install <repo-url> --version stable
```

Tags are resolved from the remote repository; installation clones exactly the selected tag. Annotated tags are peeled to their commit.

## Updating and upgrading

```sh
lugo update [--pre] [plugins...]     # check remote tags against installed versions
lugo upgrade [--pre] [--yes] [plugins...]
```

- `update` compares each installed plugin's `version` with the latest remote semver tag (stable only unless `--pre`).
- `upgrade` checks out the target tag in the existing repository, with a hidden backup copy (`.lugo-backup-*` in the plugin directory's parent) restored if checkout or manifest validation fails.
- Permission changes in the new manifest are shown as a diff and require approval before modifying the installation (`--yes` approves automatically).
- Local development plugins (`install --local`) are skipped by `update`/`upgrade` and rejected if requested explicitly.

## Releasing a plugin

1. Set `version` in `manifest.json` (for `LuGo-BasePlugin`, the CI tag job reads this value).
2. Commit and merge to `main`.
3. On push to `main`, after CI checks pass, the `tag` job creates and pushes the immutable tag `v<version>`. Only if that push succeeds it also force-updates the moving `stable` tag to the same commit. If `v<version>` already exists the job fails and `stable` is not touched: bump `version` before releasing. Manually, the equivalent is `git tag -a v1.2.3 -m "v1.2.3" && git push origin v1.2.3 && git tag -f -a stable -m "Latest stable release" && git push --force origin refs/tags/stable`.
