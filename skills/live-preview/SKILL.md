---
name: live-preview
description: Use once a feature in one of these TUI apps is implemented and tests pass, to launch the freshly built binary in a split pane beside the agent so the change is on screen rather than just green test output. Triggers on finishing a feature, "leave a preview", or before reporting a feature done.
---

A live preview is a QA session: the user tries the real binary in its real
launch context, to catch rendering issues, line-wrap problems, and other
bugs that a mockup or a test can't show. So the preview matches how the app
is really launched: a plain CLI app runs in a pane, and a tmux popup app
runs in a real popup at its real size.

## 1. Build and pin paths

`cargo build --release`, then determine the binary path. The package name
in `Cargo.toml` usually matches the built binary name; if the app overrides
this (see the `cutting-a-release` skill's `[package.metadata.tui-utils]`
convention), use that override's `asset_name` instead.

Pin the absolute directory first, and use it everywhere below:
`preview_dir=/path/to/worktree`. When the feature lives in a `wt switch
--create` worktree, don't trust the agent shell's current directory or any
tool-side cwd override: `wt` can report `Cannot change directory`, leaving
`$PWD` in the original checkout.

If the feature touches anything that persists to config (a settings file,
saved state, a dormant/pinned list), isolate the preview from the real
config by prefixing the command with
`XDG_CONFIG_HOME=$preview_dir/.preview-config`. Check this app's actual
config path first (grep for `XDG_CONFIG_HOME` or a hardcoded
`~/.config/<name>` in its source). Without this isolation, any poking
during verification (toggling a row, editing an entry) silently mutates
the user's real config. Skip it only for apps/changes with no
config-writing surface at all.

## 2. Open the preview pane

Split the agent's own pane, targeted by `$TMUX_PANE`. Never run a bare
`tmux split-window`/`new-window` with no `-t`: the agent's Bash tool has no
controlling tty, so tmux resolves "current window" against whichever window
is active in the session, and the preview can land somewhere else. `-d`
keeps focus on the agent pane; `-P -F` prints the new pane's id for later
steps.

**tmux popup app** (e.g. rolomux, boomerang; the README's install section
shows a `display-popup` bind): a short strip below the agent is enough,
because the popup draws over the whole window, not inside the pane.

```bash
pane=$(tmux split-window -v -d -t "$TMUX_PANE" -l 4 -c "$preview_dir" -P -F '#{pane_id}')
```

**Plain CLI app** (e.g. teleport, bouncer, backlog): the app renders inside
the pane, so give it real room. Split right at half width, unless that
leaves under 80 columns for either side; then split below at half height
instead. If neither fits, fall back to a new window:
`mux spawn --workspace caller --cwd "$preview_dir" --title <binary>-preview`,
and use its printed tab id in place of `$pane` below.

```bash
read w h < <(tmux display-message -p -t "$TMUX_PANE" '#{pane_width} #{pane_height}')
if (( w / 2 >= 80 )); then
  pane=$(tmux split-window -h -d -t "$TMUX_PANE" -l 50% -c "$preview_dir" -P -F '#{pane_id}')
elif (( h / 2 >= 24 )); then
  pane=$(tmux split-window -v -d -t "$TMUX_PANE" -l 50% -c "$preview_dir" -P -F '#{pane_id}')
fi
```

The 24-row floor is the smallest height where a list app shows enough rows
to judge the feature; raise it if this app needs more.

## 3. Load the command

Send the command to the pane's shell, not as the pane's own command. When
the app exits on a selection/quit keypress, the shell stays, so the pane
survives and the user can press up and Enter to run it again. No
`remain-on-exit` or `exec` tricks are needed.

**Popup app**: type the real popup command but do NOT press Enter, so the
user only has to press Enter. Copy the `display-popup` flags from the
app's README bind (rolomux: `-E -B -w 84 -h 60%`), and swap the installed
binary for the freshly built one:

```bash
tmux send-keys -t "$pane" -l "tmux display-popup -E -B -w 84 -h 60% -d '$preview_dir' 'exec $preview_dir/target/release/<binary>'"
```

**CLI app**: run it, so it sits at its prompt waiting for input when the
user returns:

```bash
tmux send-keys -t "$pane" "$preview_dir/target/release/<binary>" Enter
```

Fold the `XDG_CONFIG_HOME=...` prefix from step 1 into the innermost
command when needed (inside the popup's quoted command for popup apps).

Verify the pane is live and in the intended directory with
`tmux list-panes -t "$TMUX_PANE" -F '#{pane_id} #{pane_current_command} #{pane_current_path}'`.

## 4. Report

Report back a one-sentence summary of the problem being solved and a
one-sentence description of how to test it (which keys to press, what to
look for; for a popup app, "press Enter in the bottom pane"). The user can
then try it right away without having to re-read the conversation.

## 5. Cleanup

Once the user has reacted to the preview (approved it, asked for changes,
or moved on), close the pane: `tmux kill-pane -t "$pane"` (or
`mux close --tab "$tab"` for the new-window fallback), and
`rm -rf "$preview_dir/.preview-config"` if you created it.
