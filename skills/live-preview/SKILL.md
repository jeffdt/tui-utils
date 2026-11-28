---
name: live-preview
description: Use once a feature in one of these TUI apps is implemented and tests pass, to launch the freshly built binary in a split pane beside the agent so the change is on screen rather than just green test output. Triggers on finishing a feature, "leave a preview", or before reporting a feature done.
---

A live preview is a QA session: the user tries the real binary in its real
launch context, to catch rendering issues, line-wrap problems, and other
bugs that a mockup or a test can't show. So the preview matches how the app
is really launched: a plain CLI app runs in a pane, and a tmux popup app
runs in a real popup at its real size. Skip it for test-only changes with
no user-facing behavior to try.

## 1. Read the app's modifiers

Apps declare how they differ in `[package.metadata.tui-utils]` in their
`Cargo.toml` (the full key list is in this plugin's README):

```bash
cargo metadata --no-deps --format-version 1 | jq '.packages[0].metadata."tui-utils" // {}'
```

The keys this skill uses, with their defaults:

- `asset_name` (default: the package name): the built binary's name.
- `launch` (`pane` or `popup`, default `pane`): how the app really runs.
- `popup_flags` (required when `launch = "popup"`): the `display-popup`
  flags from the user's real bind, e.g. `-E -B -w 84 -h 60%`.
- `config_isolation` (`xdg`, `home`, or `none`, default `xdg`): which
  variable the app resolves its config and state from.
- `preview_setup` (optional): a shell line to run in the preview pane
  before anything else, e.g. to load a shell wrapper around the binary.
- `preview_cmd` (optional): what the user runs instead of the bare binary.

In `preview_setup` and `preview_cmd`, replace `{preview_dir}` with the
pinned directory from step 2 and `{scratch}` with the isolation directory
from step 3.

Also read the app's `AGENTS.md` for a `## tui-utils overrides` section; it
holds any per-app exception that doesn't fit a key.

## 2. Build and pin paths

`cargo build --release`. Pin the absolute directory first, and use it
everywhere below: `preview_dir=/path/to/worktree`. When the feature lives
in a `wt switch --create` worktree, don't trust the agent shell's current
directory or any tool-side cwd override: `wt` can report `Cannot change
directory`, leaving `$PWD` in the original checkout. The binary is
`$preview_dir/target/release/<asset_name>`.

## 3. Isolate config

Without isolation, any poking during verification (toggling a row, editing
an entry) silently mutates the user's real config and state. Make a scratch
directory outside the repo (the session scratchpad if there is one, else
`scratch=$(mktemp -d)`) and pick the prefix from `config_isolation`:

- `xdg`: `XDG_CONFIG_HOME=$scratch`
- `home`: `HOME=$scratch`. If the repo has a demo seed script that prints
  a seeded home (e.g. `docs/demo/seed-demo.sh`), use `scratch=$(<script>)`
  instead of an empty directory, so the preview has data to show.
- `none`: no prefix.

Skip the prefix only when the change has no config-writing surface at all.

## 4. Open the preview pane

Split the agent's own pane, targeted by `$TMUX_PANE`. Never run a bare
`tmux split-window`/`new-window` with no `-t`: the agent's Bash tool has no
controlling tty, so tmux resolves "current window" against whichever window
is active in the session, and the preview can land somewhere else. `-d`
keeps focus on the agent pane; `-P -F` prints the new pane's id for later
steps.

**`launch = "popup"`**: a short strip below the agent is enough, because
the popup draws over the whole window, not inside the pane.

```bash
pane=$(tmux split-window -v -d -t "$TMUX_PANE" -l 4 -c "$preview_dir" -P -F '#{pane_id}')
```

**`launch = "pane"`**: the app renders inside the pane, so give it real
room. Split right at half width, unless that leaves under 80 columns for
either side; then split below at half height, if that leaves at least 24
rows. If neither fits, fall back to a new window:
`mux spawn --workspace caller --cwd "$preview_dir" --title <asset_name>-preview`,
and use its printed tab id in place of `$pane` below.

```bash
read w h < <(tmux display-message -p -t "$TMUX_PANE" '#{pane_width} #{pane_height}')
if (( (w - 1) / 2 >= 80 )); then   # the border takes 1 col
  pane=$(tmux split-window -h -d -t "$TMUX_PANE" -l 50% -c "$preview_dir" -P -F '#{pane_id}')
elif (( (h - 1) / 2 >= 24 )); then
  pane=$(tmux split-window -v -d -t "$TMUX_PANE" -l 50% -c "$preview_dir" -P -F '#{pane_id}')
fi
```

## 5. Load the command

Send commands to the pane's shell, not as the pane's own command. When the
app exits on a selection/quit keypress, the shell stays, so the pane
survives and the user can press up and Enter to run it again. Never open a
popup yourself: it would land on top of whatever the user is doing.

If `preview_setup` is set, run it first:
`tmux send-keys -t "$pane" "<preview_setup>" Enter`.

When the change lives in a view the app opens with a flag (see its
`--help`), add that flag so the preview opens straight into it.

**`launch = "popup"`**: type the popup command but do NOT press Enter, so
the user opens it by pressing Enter when ready:

```bash
tmux send-keys -t "$pane" -l "tmux display-popup <popup_flags> -d '$preview_dir' '<prefix> exec $preview_dir/target/release/<asset_name>'"
```

**`launch = "pane"`**: with no `preview_cmd`, run the binary so it sits at
its prompt waiting for input:
`tmux send-keys -t "$pane" "<prefix> $preview_dir/target/release/<asset_name>" Enter`.
With a `preview_cmd`, type it without Enter instead, since it usually needs
arguments the user picks: `tmux send-keys -t "$pane" -l "<preview_cmd> "`.
For `home` isolation with a `preview_setup`, export the prefix in the
setup line (`export HOME=$scratch; ...`) so the wrapper sees it too.

Verify the pane is live and in the intended directory with
`tmux list-panes -t "$TMUX_PANE" -F '#{pane_id} #{pane_current_command} #{pane_current_path}'`.

After a rebuild, the typed command picks up the new binary on its next
run, but an already-open preview keeps running the old one: close and
relaunch it rather than letting the user test a stale build.

## 6. Report

Report back a one-sentence summary of the problem being solved and a
one-sentence description of how to test it (which keys to press, what to
look for; for a popup app, "press Enter in the bottom pane"). The user can
then try it right away without having to re-read the conversation.

## 7. Cleanup

Once the user has reacted to the preview (approved it, asked for changes,
or moved on), close the pane: `tmux kill-pane -t "$pane"` (this also closes
the new-window fallback, since that window has only one pane). Delete the
scratch directory if you made one with `mktemp`.
