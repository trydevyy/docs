---
title: Open and organize projects
description: Choose a workspace root, move between projects, open a second window, and extract an archive into a project.
section: Workbench
order: 22
---

The folder you open is the workspace root. It gives Explorer and workspace search their scope and gives new local project terminals a starting directory. Pick a root that includes the files you need for the task.

## Choose the project folder

1. Run **Open folder** from the Command palette or press **⌘ O** on macOS or **Ctrl O** on Windows and Linux.
2. For a single application, choose the directory containing its project files. For a monorepo, choose the repository root to search across packages, or open a single package when you want a smaller search scope.
3. Check the workspace name in the title bar and open a project file from Explorer.
4. Open a terminal and check its working directory before running a project command. Use `cd` to move into a nested package when its scripts expect that directory.

For code on another machine, follow [Remote workspaces over SSH](remote-workspaces.md).

## Switch projects or keep two open

Use the workspace name in the title bar to reopen a recent folder in the current window. Save your changes before switching, especially if you have unsaved tabs in a split.

Choose **File → New Window** and open the other folder to keep both projects visible. Each window runs in a separate process. Check the workspace name and terminal prompt when you move between them.

## Open a project from an archive

Choose **File → Open Archive** or drop a supported archive into Devyy. ZIP, 7z, TAR, and compressed TAR files are supported.

- From the welcome screen, Devyy extracts beside the archive and opens the extracted folder.
- With a local project already open, Devyy extracts into a new subfolder in that project. Open the extracted folder separately if it has its own project scripts or Git repository.

Use the extraction message to find the destination. If you opened a project at the wrong level, run **Open folder** again and select the directory you want.
