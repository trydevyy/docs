---
title: Run and debug a local project
description: Run project scripts, configure LLDB or debugpy, and inspect a program at a breakpoint.
section: Workbench
order: 34
---

With a local project open, select **Run & Debug** in the sidebar. Use **Run** to start a script or test. Switch to **Debug** when you want to stop on a line and look at the program's values.

## Run a project command

Choose a command in **Run** and watch its output in the integrated terminal. Devyy looks for a root `Cargo.toml`, a root `package.json`, or a Python project. For `package.json` scripts, Devyy uses the lockfile to pick a package manager and defaults to npm. Check that the selected terminal is at the project root and ready for a command.

:::accordion title="The script is missing from Run"
If you see **No project tasks found** or the script belongs to a nested package, open the terminal in the directory that owns it. Run the project's usual command there. Follow the project setup instructions for dependencies and tooling.
:::

## Pause at a breakpoint

Prepare the debugger on the computer running Devyy.

:::tabs
:::tab title="Rust, C, or C++"
Build a binary with debug symbols and make `lldb-dap` available on Devyy's PATH. Choose **Rust / C / C++ (LLDB)** in **Run & Debug → Debug**.
:::

:::tab title="Python"
Install `debugpy` into the interpreter Devyy launches. It uses `python` on Windows and `python3` on macOS and Linux. Choose **Python (debugpy)** in **Run & Debug → Debug**.
:::
:::

1. Open a source file and click beside an executable line number to add a breakpoint.
2. Enter the path to the compiled program or Python script relative to the workspace root. **Choose file** can fill in the path for a file inside the workspace.
3. Select **Start debugging**. If the debugger pauses at entry, choose **Continue** to reach your breakpoint.
4. Select a stack frame and inspect its variables. Use the step controls to move through the code.

If the adapter fails to start, check its executable and restart Devyy after changing its PATH. If a compiled program misses a breakpoint, rebuild with debug symbols and confirm that **Program to debug** points to the fresh binary.

For an [SSH workspace](remote-workspaces.md), start the debugger using the project's tooling in the remote terminal.
