# tui-utils

Shared Claude Code skills for jeffdt's TUI apps (rolomux, boomerang,
teleport, bouncer, ...): `mockup`, `vhs-recording`, `cutting-a-release`,
`live-preview`, plus the `/ship-it` command. This repo is a Claude Code
plugin and its own marketplace -- install it once and its skills are
available in every Claude Code session on this machine, regardless of which
repo you're in.

## Installing

```
/plugin marketplace add jeffdt/tui-utils
/plugin install tui-utils@tui-utils   # choose user scope
```

That's a one-time, per-machine setup (not per-repo). No files get vendored
into rolomux/boomerang/teleport/bouncer -- the skills load straight from the
plugin install.

## Updating

```
/plugin marketplace update tui-utils
/plugin update tui-utils
```

Or just edit this repo and push; the commands above pull the latest.

## Per-app overrides

The skills stay app-agnostic. Each app declares how it differs in a
`[package.metadata.tui-utils]` table in its own `Cargo.toml`, and the
skills read it with `cargo metadata`. Every key is optional.

| Key | Used by | Default | Meaning |
|---|---|---|---|
| `asset_name` | `cutting-a-release`, `live-preview` | package name | Release asset and binary name |
| `formula_name` | `cutting-a-release` | package name | Homebrew formula name and `<NAME>_TAP_DIR` prefix |
| `launch` | `live-preview`, `mockup` | `pane` | `popup` if the app really runs in a tmux popup, `pane` if it fills the terminal |
| `popup_flags` | `live-preview` | none | The `display-popup` flags of the user's real bind; required with `launch = "popup"` |
| `config_isolation` | `live-preview` | `xdg` | `xdg`, `home`, or `none`: which variable the app resolves config and state from |
| `preview_setup` | `live-preview` | none | Shell line run in the preview pane first (`{preview_dir}`, `{scratch}` are substituted) |
| `preview_cmd` | `live-preview` | the binary | What the user types to run the app, left unsent |

For example, teleport's package is `tp-core`, it ships as formula `tp`,
it resolves config from `$HOME`, and it only works through its `tp` shell
function:

```toml
[package.metadata.tui-utils]
formula_name = "tp"
config_isolation = "home"
preview_setup = "export HOME={scratch} PATH={preview_dir}/target/release:$PATH; eval \"$(tp-core --init zsh)\""
preview_cmd = "tp"
```

Exceptions that don't fit a key go under a `## tui-utils overrides`
heading in the app's `AGENTS.md`; the skills check it. Never add an
app-specific branch to a skill: add a generic key here instead.

## Layout

```
.claude-plugin/
  plugin.json       # plugin manifest
  marketplace.json  # self-hosted marketplace, source: ./
skills/
  mockup/
  vhs-recording/
  cutting-a-release/
  live-preview/
commands/
  ship-it.md        # /ship-it
```
