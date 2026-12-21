---
title: Install Devyy
description: Choose a Windows, macOS, or Linux build and open your first project.
section: Get started
order: 10
---

Pick the installer for your computer, then open a folder to start editing. You can edit, search, and use the terminal as a guest.

## Download and install

Open [Devyy downloads](https://www.devyy.dev/download/) and match the package to your operating system and CPU.

:::tabs
:::tab title="Windows" icon="windows"
Run the EXE installer, then open Devyy from Start. Devyy uses the Microsoft Edge WebView2 runtime to display the editor.
:::

:::tab title="macOS" icon="macos"
Choose **ARM64** for Apple silicon or **x64** for Intel. Open the DMG, drag Devyy into **Applications**, and launch it from there.
:::

:::tab title="Linux" icon="linux"
Use the DEB if your package manager supports it. For the AppImage, open a terminal in the download folder and replace the example filename with the file you downloaded.


```sh
chmod +x ./Devyy.AppImage
./Devyy.AppImage
```
:::
:::

## Open a project

:::steps
:::step title="Choose a folder"
Launch Devyy and complete setup if you want to set preferences now. Press **⌘ O** on macOS or **Ctrl O** on Windows or Linux, then select your project folder.
:::

:::step title="Open and save a file"
Choose a file in Explorer or press **⌘ P** or **Ctrl P** and type part of its name. Make a change and press **⌘ S** or **Ctrl S** to save.
:::
:::

Use the workspace name in the title bar to switch recent folders. See [Editing and navigation](editing-and-navigation.md) for search, splits, themes, and keyboard shortcuts.

:::cards
:::card title="Already have Devyy?" icon="download" href="update-devyy.md"
Check for an update or replace your installation manually.
:::

:::card title="Working across packages?" icon="folder" href="workspaces-and-projects.md"
Choose a workspace root or open a second project window.
:::
:::

## If you cannot open the app

- Match the release package to your operating system and CPU. An ARM64 Mac and an Intel Mac need compatible builds.
- On Windows, check that WebView2 is installed if the editor window fails to render.
- On Linux, if the AppImage cannot start on your distro, try the DEB on a compatible system or check your distro’s AppImage runtime requirements.
