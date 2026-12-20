---
title: Customize Devyy
description: Set up themes, interface sizing, save behavior, and keyboard shortcuts for your day-to-day work.
section: Workbench
order: 44
---

Open **Settings** with **⌘ ,** on macOS or **Ctrl ,** on Windows and Linux. Use settings search to find a control by name.

## Choose a theme and adjust readability

1. Go to **Themes** and preview a theme in **Browse** or **Installed**. Apply it when you are happy with how it looks.
2. Use **Appearance** to change the accent color, interface scale, and interface text size. For the size of code text, use **Editor → Font size**.
3. Adjust **Window transparency** and **Editor transparency** independently. Use **Menu transparency** to change the contrast of menus and dialogs.

In **Themes**, use **Import theme JSON** for a Devyy theme file. If you installed a compatible theme from Open VSX, use **Extension color theme** in the same settings category to select its syntax colors. See [Extensions and settings import](extensions.md) for installing the package.

## Choose when edits reach disk

Open **Files & saving** to turn on **Auto save** and choose an **Auto save delay**. This affects tools that read files from disk, including Git and project commands. Keep auto save off if you want to decide when a partially edited file reaches those tools.

Use **Save all files** from the Command palette before running a test that depends on changes in several tabs.

## Change a shortcut

Open **Keyboard shortcuts** and search by command name, such as **Focus terminal** or **Go to file**. Edit the binding and try it with focus in the part of the editor where you will use it. If two commands use the same keys, search for both commands and assign distinct bindings.

To bring over settings from another editor, use [Setup & import](extensions.md#import-preferences). To share supported preferences between Devyy installations, see [Account and sync](account-and-sync.md).
