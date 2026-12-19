# Zed recent projects

Run `./zed-recent`, type to filter, and press Enter to open a workspace in Zed.
The newest workspaces stay at the top even while filtering. Press Esc to cancel.

Requires Python 3, `fzf`, and the Zed CLI (`zed` or `zeditor` on PATH).

```sh
./zed-recent --list                       # Print history without opening Zed
./zed-recent --database /path/to/db.sqlite # Use another Zed workspace database
```

The script opens `$XDG_DATA_HOME/zed/db/0-stable/db.sqlite` (default:
`~/.local/share/zed/db/0-stable/db.sqlite`) in SQLite read-only mode. It shows
all saved local workspaces, not just the current session. It opens all paths
of a multi-folder workspace together. Missing paths are marked `[missing]` and
aren't opened. Remote workspaces, empty windows, and history Zed no longer
retains aren't included.
