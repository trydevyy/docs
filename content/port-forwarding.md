---
title: Forward ports and share a preview
description: Open an SSH service in a local browser or share a local HTTP service through a Devyy address.
section: Remote development
order: 62
---

Choose the workflow based on where the service runs. Use **Remote Explorer** to view something running on your SSH host in your own browser. Use **Ports** to give a local web service a shareable Devyy URL.

## Open a remote development server locally

1. [Connect to your SSH workspace](remote-workspaces.md#add-a-server) and start the service in its remote terminal.
2. Edit the server entry in **Remote Explorer** and expand **Tunnel ports**. Set **Remote port** to the service's port on the SSH host. Choose an unused **Local port** on your computer.
3. Save the entry and choose **Start tunnel** from its server menu. If the service uses HTTP and the local port is `3001`, visit `http://127.0.0.1:3001` in your local browser.
4. Choose **Stop tunnel** when you are done.

:::tip
The two port numbers can differ. If the SSH service listens on `3000` and that port is in use on your computer, set **Remote port** to `3000` and **Local port** to `3001`. If your browser cannot connect, test the service on the SSH host and check that local port `3001` is free.
:::

## Share a service running on your computer

1. Start the service and verify it responds at its local address. Sign in to your Devyy account in the editor.
2. Open **Ports** in the bottom panel and open **Forward a port**. Enter the service's **Local port**, then select **HTTP** or **HTTPS** to match the local service.
3. Choose **Private** when only your account should be able to open the address, or **Public** when anyone with the link should be able to view it.
4. Choose **Forward port**, then use **Copy address** to copy the generated `https://<id>.devyy.xyz` URL.

:::warning
Before sharing a public URL, check that the service shows only the data you intend visitors to see. Use **Stop sharing** in the port's menu when the preview is finished.
:::

:::accordion title="The Devyy URL does not open"
For a private URL, sign in to the owning account at [Devyy](https://www.devyy.dev) in the browser you are using. For either visibility setting, check that the local service is still running and that the forward uses the service's **HTTP** or **HTTPS** protocol.
:::
