---
title: Remote workspaces over SSH
description: Connect to a remote project, verify the host fingerprint, and forward a development port.
section: Remote development
order: 60
---

Use **Remote Explorer** to work on a project whose files and tools live on another machine. Before connecting, have the SSH host, your username, and the path to the project's folder handy.

## Add a server

:::steps
:::step title="Save the host"
Choose **Add host** or **Add SSH server** in **Remote Explorer**. Enter the hostname, username, and remote **Project folder**. Leave **SSH port** at `22` unless your server uses a different port. Use **Choose key** if the host requires a specific private key, then select **Save server**.
:::

:::step title="Connect and verify the host"
Choose **Open workspace** from the server's menu. If prompted, enter your SSH password or your private key's passphrase. At **Verify the SSH server**, compare the displayed fingerprint with the one from your server administrator before accepting it. If it differs, check with the administrator before connecting.
:::
:::

:::note
Files, terminal sessions, and Git operations in an SSH workspace use the remote host. If a command is missing, check whether the tool is installed on that machine.
:::

To work from a subfolder, right-click it in Explorer and choose **Set as SSH project folder**. Use the workspace picker to revisit a recent SSH project. Use **Disconnect** in **Remote Explorer** when you are finished.

## Forward a remote service

Start the service in the remote terminal, then use **Tunnel ports** and **Start tunnel** in **Remote Explorer**. See [Open a remote development server locally](port-forwarding.md#open-a-remote-development-server-locally) for how to choose the ports and test the connection.

## Share a local service with a Devyy address

Use the editor's **Ports** panel to publish a service running on your own computer. See [Share a service running on your computer](port-forwarding.md#share-a-service-running-on-your-computer) for visibility settings and how to stop sharing.
