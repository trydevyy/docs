---
title: Update Devyy
description: Install an update from the desktop app or replace your Windows, macOS, or Linux installation manually.
section: Get started
order: 12
---

Devyy checks GitHub for the latest public release. You can install it from the desktop app or update manually using the package for your operating system and CPU.

## Update from the desktop app

1. In each Devyy window, run **Save all files** from the Command palette. Finish any terminal or debug work you need before restarting.
2. Open **Settings → About devyy** and choose **Check for updates**. You can also use **Update** in the title bar when it appears.
3. If an update is available, choose **Release notes** to see what changed, then select **Install v…**.
4. Choose **Install and restart**. Devyy downloads and verifies the update before handing off installation. A Debian installation can prompt for system authorization.
5. After Devyy reopens, check **Version** in **About devyy**. Reopen your project from the workspace picker if needed.

## Update manually

Save your work, quit Devyy, and open the [latest GitHub release](https://github.com/trydevyy/devyy/releases/latest). Under **Assets**, download the same package type and architecture as your current install. **About devyy** shows the architecture alongside **Build**. The [installation guide](installation.md#download-and-install) explains the package choices.

| Installation | What to do |
| --- | --- |
| Windows installer | Run the new `Devyy-Setup-…exe` and use the existing installation location. |
| macOS app | Open the new DMG and drag Devyy into **Applications**. Choose **Replace** if macOS asks. Launch the copy in **Applications**. |
| Debian package | Install the new DEB with your package manager. On Debian or Ubuntu, use `sudo apt install ./<downloaded-filename>.deb` with the actual filename. |
| Linux AppImage | Make the new AppImage executable and launch it. If you pinned the old AppImage or made a launcher for it, point that shortcut to the new file. |

If a package manager maintains your copy, use that package manager to update it.

## If the update fails

| What you see | What to check |
| --- | --- |
| **Save your files before updating Devyy** | Run **Save all files**, resolve any save errors, and try again. |
| **Could not check for updates** | Check whether you can open the latest GitHub release in a browser. If the page opens, try **Check for updates** again or follow the manual steps. |
| **No public release available** | Check [all GitHub releases](https://github.com/trydevyy/devyy/releases) for published builds. |
| An asset is missing or fails verification | Check for updates again. For a manual download, compare the file with the checksum listed in the same release's assets. |
| Devyy cannot replace the app or package | On macOS, use the app in **Applications**. For an AppImage, make sure its directory is writable. If Debian authorization fails, use your package manager. |

If the problem persists, use **Copy app details** in **About devyy** and include the displayed update error when you [report the issue](troubleshooting.md#report-a-problem).
