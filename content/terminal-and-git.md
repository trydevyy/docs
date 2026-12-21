---
title: Terminal and Git
description: Open a project shell, inspect diffs, stage changes, and review commit history.
section: Workbench
order: 30
---

Open your project folder to start a terminal. To stage files or browse commit history, install Git and open a folder in the repository you want to work on.

## Open a terminal

Press **⌘ + backtick** on macOS or **Ctrl + backtick** on Windows and Linux to focus the terminal. Use its toolbar to create another session, split the current session, or choose an installed shell. Hiding the panel keeps its processes running. Close a session when you want to stop its shell.

:::note
Check the terminal prompt before running a command. In an [SSH workspace](remote-workspaces.md), your shell runs on the remote host.
:::

Use the arrow next to the new-session button to choose a shell for one terminal. To set the shell used by future sessions, change **Settings → Terminal → Default shell**.

## Review and commit changes

:::steps
:::step title="Review your saved edits"
Open **Source Control** and select the repository if the workspace contains more than one. In **Changes → Working tree**, choose a file to see its diff. Save the editor tab first if you want the diff to include your latest edits.
:::

:::step title="Stage and commit"
Stage the files you intend to commit and check the **Staged** list. Enter a message and commit. Devyy uses the Git identity and hooks configured for the repository.
:::
:::

Use **History → Open commit graph** to see commits and their changed files. Opening a historical diff is a read-only operation. Use the terminal for workflows that the panel does not expose, such as resolving a merge conflict.

See [Work with Git branches and history](git-branches-and-history.md) for branching, publishing, and comparing a merge commit with its parents.
