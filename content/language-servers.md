---
title: Set up a language server
description: Configure code navigation, diagnostics, completions, and formatting for a local project.
section: Workbench
order: 42
---

If you want **Go to definition**, diagnostics, or formatting, check whether a language server is running for the file you have open. Syntax colors can come from a grammar on its own. The server decides which analysis features are available.

## Check the active configuration

1. Open a local project and a source file in the language you want to configure.
2. Go to **Settings → Language servers** and filter by language or executable name.
3. If there is a matching entry, check its source, command, and whether it is enabled. Choose **Configure** to review its arguments and settings.
4. Return to the source file and put the cursor on a symbol defined elsewhere in the project. Run **Go to definition** from the Command palette or press **F12**.

## Add a server manually

Install the language server on the computer running Devyy. As an example, if you already have `gopls` installed for Go, use the following configuration.

| Field | Example |
| --- | --- |
| **Language identifier** | `go` |
| **Executable** | `gopls` |
| **Arguments** | `[]` |

1. In **Language servers**, choose **Add server** or **Configure** on the existing entry for that language.
2. Enter the language identifier and executable. Use an absolute path for **Executable** if Devyy cannot find the command.
3. Enter arguments as a JSON array, with each argument as its own string. Use **Server configuration** for initialization options or workspace settings required by your server.
4. Select **Enable this language server**, then choose **Save server**. Open a source file and try a capability your server provides.

## Diagnose navigation or formatting problems

:::accordion title="The executable won't start"
Check **Output** for startup messages, then verify the executable path and arguments. Open the folder containing the project's manifest so the server can discover it. Use **Reset server** to remove a custom override if you need to return to the detected configuration.
:::

:::accordion title="The server runs but a feature is missing"
Check **Problems** for diagnostics. An empty list can mean the server found nothing to report. Try a capability the server supports, such as **Find all references**. If formatting is unavailable, check whether your server or a compatible extension provides it.
:::

See [Extensions and settings import](extensions.md) if you also need a grammar, snippets, or an extension-provided feature.
