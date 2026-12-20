---
title: Troubleshoot Devyy
description: Locate the cause of common editor problems and capture useful details for a bug report.
section: Get started
order: 18
---

Start with the symptom you can reproduce. Check whether it occurs in one file, one project, or every Devyy window. For project-specific problems, try the same action in a small local folder with a sample file.

## Find the relevant details

| Symptom | Where to look |
| --- | --- |
| Devyy fails to open or an update fails | Check the package and platform in [Install Devyy](installation.md#if-you-cannot-open-the-app), or follow the [update troubleshooting steps](update-devyy.md#if-the-update-fails). |
| A terminal command works in another window | Check the current directory and shell profile. In an SSH workspace, check that the tool is installed on the remote host. See [Terminal and Git](terminal-and-git.md#open-a-terminal). |
| The editor shows syntax colors but navigation or diagnostics fail | Check the server and its startup output in [Set up a language server](language-servers.md#diagnose-navigation-or-formatting-problems). |
| An extension installs but its command fails | Check its status in **Settings → Extensions**, then see [how to verify an extension](extensions.md#install-and-verify-an-extension). |
| A file is missing from workspace search | Confirm you opened the intended root, saved the file, and checked Git ignore rules and **Match case**. See [Editing and navigation](editing-and-navigation.md). |
| A forwarded page fails to load | Test the service where it runs, then check the selected port and protocol. See [Forward ports and share a preview](port-forwarding.md). |

Use **Problems** for file diagnostics and the **Output** tab for startup or integration messages. Read the first error related to the failing action. Later errors can follow from the same failed step.

## Report a problem

1. Open **Settings → About devyy** and choose **Copy app details**. If the app will not open, record the downloaded package name and operating system instead.
2. Write down what you expected, what happened, and the shortest sequence that reproduces it. Include whether you used a local folder or SSH, and which extension, language server, or provider was involved.
3. Include the relevant error or output lines and, when possible, a small example that reproduces the problem. Remove tokens, credentials, private paths, and customer data before posting.
4. File the report in the [Devyy issue tracker](https://github.com/trydevyy/devyy/issues/new/choose).
