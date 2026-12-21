---
title: Editing and navigation
description: Find files and commands, search a project, split editors, and switch to Monochrome.
section: Workbench
order: 20
---

Open a folder to populate Explorer and search across the project. If you have just edited a file and want to find the new text in workspace search, save the file first.

## Move around your project

:::cards
:::card title="Find a file" icon="folder"
Open the file picker when you remember part of a filename or path. Use the arrow keys to select the match, then press **Enter**.
:::

:::card title="Find text across files" icon="search"
Use workspace search when you remember text from the file. Select a match to jump to its line.
:::
:::

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Find a file | ⌘ P | Ctrl P |
| Run a command | ⌘ Shift P | Ctrl Shift P |
| Find or replace in the current file | ⌘ F | Ctrl F |
| Search across the workspace | ⌘ Shift F | Ctrl Shift F |
| Save the active file | ⌘ S | Ctrl S |
| Go to a line | ⌘ L | Ctrl L |

To change a binding, go to **Settings → Keyboard shortcuts** and search for the command name.

:::tip
If workspace search misses a file, check Git ignore rules and generated folders. Turn on **Match case** when capitalization matters. For symbol navigation such as **Go to definition**, [configure a language server](language-servers.md).
:::

## Work with two files

Right-click a different file in the explorer and choose **Open in split editor**. Drag the divider to adjust the space given to each file. Selecting a tab in the pair restores its split. Opening another tab shows that file on its own.

For Markdown files, use the source, preview, or side-by-side controls. You can keep editing the source while the preview updates.

## Set the Monochrome theme

Open **Settings → Themes → Installed**, then preview and apply **Monochrome**. The theme uses black and neutral window surfaces with syntax colors for reading code. Use **Appearance** to adjust window and editor transparency independently.

See [Customize Devyy](customize-devyy.md) for theme previews, fonts, saving, and shortcuts.
