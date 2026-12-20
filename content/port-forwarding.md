---
title: Forward ports and share a preview
description: Open an SSH service in a local browser or share a local HTTP service through a Devyy address.
section: Remote development
order: 62
---

For a service running on your SSH server, use **Remote Explorer** to connect it to a port on your own computer. For a service already running on your computer, use **Ports** to give it a Devyy URL.

## Open a remote development server locally

1. [Connect to your SSH workspace](remote-workspaces.md#add-a-server) and start the service in its remote terminal.
2. Edit the server entry in **Remote Explorer** and expand **Tunnel ports**. Set **Remote port** to the service's port on the SSH host. Choose an unused **Local port** on your computer.
3. Save the entry and choose **Start tunnel** from its server menu. If the service uses HTTP and the local port is `3001`, visit `http://127.0.0.1:3001` in your local browser.
4. Choose **Stop tunnel** when you are done.

For example, if the remote service listens on port `3000` and you already use `3000` locally, set **Remote port** to `3000` and **Local port** to `3001`. If the browser cannot connect, check that the service responds on the SSH host and that the local port is free.

## Share a service running on your computer

1. Start the service and verify it responds at its local address. Sign in to your Devyy account in the editor.
2. Open **Ports** in the bottom panel and open **Forward a port**. Enter the service's **Local port**, then select **HTTP** or **HTTPS** to match the local service.
3. Choose **Private** when only your account should be able to open the address, or **Public** when anyone with the link should be able to view it. Share only a service and data you intend visitors to see.
4. Choose **Forward port**, then use **Copy address** to copy the generated `https://<id>.devyy.xyz` URL.

For a private URL, use a browser signed in to the owning account at [Devyy](https://www.devyy.dev). If the public or private URL shows an error after opening, verify that the local service is still running and that the forward uses the correct local protocol. Use **Stop sharing** in the port's menu to remove access.
