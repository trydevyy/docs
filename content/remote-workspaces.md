---
title: Remote workspaces over SSH
description: Connect to a remote project, verify the host fingerprint, and forward a development port.
section: Remote development
order: 60
---

Use **Remote Explorer** when the project files and tools live on another machine. You need a reachable SSH server, an account on that server, and access to the remote project directory.

## Add a server

1. Open **Remote Explorer** and choose **Add host** or **Add SSH server**.
2. Enter the host, username, and **Project folder** on the remote host. Leave **SSH port** at `22` unless your server uses a different port. Use **Choose key** if the server needs a specific private key, then select **Save server**.
3. Choose **Open workspace** from the server's actions menu. If prompted, provide the SSH password or the passphrase for an encrypted private key.
4. At **Verify the SSH server**, compare the fingerprint with a trusted value from the server administrator before accepting it. Investigate unexpected changes before proceeding.

Once connected, open a file and verify the remote path in the project tree. Files, terminal sessions, and Git operations in the workspace use the remote host. Install project tooling on that host if the remote terminal cannot find it.

To work from a subfolder, right-click it in Explorer and choose **Set as SSH project folder**. Use the workspace picker to revisit a recent SSH project. Use **Disconnect** in **Remote Explorer** when you are finished.

## Forward a remote service

Start the service in the remote terminal, then use **Tunnel ports** and **Start tunnel** in **Remote Explorer**. See [Open a remote development server locally](port-forwarding.md#open-a-remote-development-server-locally) for how to choose the ports and test the connection.

## Share a local service with a Devyy address

Use the editor's **Ports** panel to publish a service running on your own computer. See [Share a service running on your computer](port-forwarding.md#share-a-service-running-on-your-computer) for visibility settings and how to stop sharing.
