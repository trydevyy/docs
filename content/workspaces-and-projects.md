---
title: Open and organize projects
description: Choose a workspace root, move between projects, open a second window, and extract an archive into a project.
section: Workbench
order: 22
---

The folder you open becomes your workspace root. It decides what you see in Explorer, where workspace search looks, and where a new local terminal starts.

## Choose the project folder

Run **Open folder** from the Command palette or press **⌘ O** on macOS or **Ctrl O** on Windows and Linux. Select the directory containing the files you need, then check the workspace name in the title bar.

:::tip
In a monorepo, open the repository root to search across packages. If you are working in one package, open just that folder or use `cd` in the terminal before running its scripts.
:::

For code on another machine, follow [Remote workspaces over SSH](remote-workspaces.md).

## Switch projects or keep two open

Use the workspace name in the title bar to reopen a recent folder in the current window. Save your changes before switching, especially if you have unsaved tabs in a split.

Choose **File → New Window** and open the other folder to keep both projects visible. Each window runs in a separate process. Check the workspace name and terminal prompt when you move between them.

## Open a project from an archive

Choose **File → Open Archive** or drop a supported archive into Devyy. ZIP, 7z, TAR, and compressed TAR files are supported.

:::tabs
:::tab title="Welcome screen"
Devyy extracts the archive beside the original file and opens the extracted folder.
:::

:::tab title="Local project open"
Devyy extracts into a new subfolder in your current project. Open the extracted folder separately if it has its own project scripts or Git repository.
:::
:::

Use the extraction message to find the destination. If you opened a project at the wrong level, run **Open folder** again and select the directory you want.
