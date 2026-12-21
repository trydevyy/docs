---
title: Update Devyy
description: Install an update from the desktop app or replace your Windows, macOS, or Linux installation manually.
section: Get started
order: 12
---

Start in **About devyy** to see your version and check for a newer public release. If the in-app update is unavailable, you can install the new package yourself.

## Update from the desktop app

:::steps
:::step title="Save your work"
Run **Save all files** from the Command palette in each window. Finish any terminal commands or debug sessions you need before Devyy restarts.
:::

:::step title="Check for an update"
Open **Settings → About devyy** and choose **Check for updates**. You can also use **Update** in the title bar when it appears.
:::

:::step title="Install and confirm the version"
Read **Release notes**, then select **Install v… → Install and restart**. Devyy verifies the download before installing it. A Debian installation can prompt for system authorization. When Devyy reopens, check **Version** in **About devyy**.
:::
:::

## Update manually

Save your work, quit Devyy, and open the [latest GitHub release](https://github.com/trydevyy/devyy/releases/latest). Under **Assets**, download the same package type and architecture as your current install. **About devyy** shows the architecture alongside **Build**. The [installation guide](installation.md#download-and-install) explains the package choices.

| Installation | What to do |
| --- | --- |
| Windows installer | Run the new `Devyy-Setup-…exe` and use the existing installation location. |
| macOS app | Open the new DMG and drag Devyy into **Applications**. Choose **Replace** if macOS asks. Launch the copy in **Applications**. |
| Debian package | Install the new DEB with your package manager. On Debian or Ubuntu, use `sudo apt install ./<downloaded-filename>.deb` with the actual filename. |
| Linux AppImage | Make the new AppImage executable and launch it. If you pinned the old AppImage or made a launcher for it, point that shortcut to the new file. |

:::note
If a package manager maintains your copy, use it to update Devyy.
:::

## If the update fails

| What you see | What to check |
| --- | --- |
| **Save your files before updating Devyy** | Run **Save all files**, resolve any save errors, and try again. |
| **Could not check for updates** | Check whether you can open the latest GitHub release in a browser. If the page opens, try **Check for updates** again or follow the manual steps. |
| **No public release available** | Check [all GitHub releases](https://github.com/trydevyy/devyy/releases) for published builds. |
| An asset is missing or fails verification | Check for updates again. For a manual download, compare the file with the checksum listed in the same release's assets. |
| Devyy cannot replace the app or package | On macOS, use the app in **Applications**. For an AppImage, make sure its directory is writable. If Debian authorization fails, use your package manager. |

If the problem persists, use **Copy app details** in **About devyy** and include the displayed update error when you [report the issue](troubleshooting.md#report-a-problem).
