---
title: Troubleshoot Devyy
description: Locate the cause of common editor problems and capture useful details for a bug report.
section: Get started
order: 18
---

Try the same action in a small local folder with a sample file. If it works there, compare what is different about the original project, such as its workspace root, terminal profile, or language server.

## Find the relevant details

| Symptom | Where to look |
| --- | --- |
| Devyy fails to open or an update fails | Check the package and platform in [Install Devyy](installation.md#if-you-cannot-open-the-app), or follow the [update troubleshooting steps](update-devyy.md#if-the-update-fails). |
| A terminal command works in another window | Check the current directory and shell profile. In an SSH workspace, check that the tool is installed on the remote host. See [Terminal and Git](terminal-and-git.md#open-a-terminal). |
| The editor shows syntax colors but navigation or diagnostics fail | Check the server and its startup output in [Set up a language server](language-servers.md#diagnose-navigation-or-formatting-problems). |
| An extension installs but its command fails | Check its status in **Settings → Extensions**, then see [how to verify an extension](extensions.md#install-and-verify-an-extension). |
| A file is missing from workspace search | Confirm you opened the intended root, saved the file, and checked Git ignore rules and **Match case**. See [Editing and navigation](editing-and-navigation.md). |
| A forwarded page fails to load | Test the service where it runs, then check the selected port and protocol. See [Forward ports and share a preview](port-forwarding.md). |

:::tip
Use **Problems** for file diagnostics and **Output** for startup or integration messages. Read the first error tied to the action you just tried. Later messages can be caused by that same failure.
:::

## Report a problem

:::steps
:::step title="Copy your app details"
Open **Settings → About devyy** and choose **Copy app details**. If Devyy will not open, record the downloaded package name and your operating system.
:::

:::step title="Write down what happened"
Include what you expected, what happened, and the shortest steps that reproduce it. Mention whether the workspace was local or over SSH and which extension, server, or provider was involved.
:::

:::step title="File the report"
Share the relevant output and a small example if you have one. Remove tokens, credentials, private paths, and customer data before posting in the [Devyy issue tracker](https://github.com/trydevyy/devyy/issues/new/choose).
:::
:::
