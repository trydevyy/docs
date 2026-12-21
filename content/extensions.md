---
title: Extensions and settings import
description: Install Open VSX or VSIX packages, check compatibility, and review imported preferences.
section: Workbench
order: 40
---

Open **Settings → Extensions** to browse Open VSX or manage what you already installed. If you have a trusted extension package on disk, you can install the `.vsix` directly.

## Install and verify an extension

1. Search by publisher and extension name in **Extensions**.
2. Open the matching entry and confirm the publisher before installing.
3. Check the **Installed** list for status or activation errors.
4. Open a file in the extension’s target language and try the feature you installed it for.

Devyy supports contributions such as TextMate grammars, snippets, themes, and file associations. Extensions that run JavaScript through the Devyy extension host need **Node.js 20 or later** on the desktop app's PATH.

:::accordion title="An installed extension does not activate"
Check the activation error under **Installed**. Run `node --version` and restart Devyy if you changed PATH. If Node is available, the extension may use a VS Code workbench API Devyy does not support yet. Install packages you trust because extension code runs with your user account's permissions.
:::

## Configure an extension

Open **Settings → Extension settings** to see the settings that the extensions you installed declare. Each extension gets its own section, and its values are shown next to the label. Changes are saved as soon as you confirm them, and the reset button restores the default the extension ships with.

Extensions that do not declare any settings do not appear here. Use their own commands or configuration file instead.

## Configure a language server

Open **Settings → Language servers** to see detected servers and add a manual configuration. A language server can supply features such as go to definition, formatting, and diagnostics independently of a theme or syntax grammar. If a command cannot be found, make sure the language server is installed and visible on the app’s PATH. Manual settings take priority over detected configurations.

:::card title="Set up a language server" icon="terminal" href="language-servers.md"
Configure a server and test **Go to definition** on a symbol in your project.
:::

## Import preferences

In **Settings → Setup & import**, choose a detected editor and review the proposed changes. Devyy can import compatible editor, appearance, saving, terminal, and global shortcut settings. It leaves the original settings files untouched. Suggested extensions still need to be installed separately.
