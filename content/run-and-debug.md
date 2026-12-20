---
title: Run and debug a local project
description: Run project scripts, configure LLDB or debugpy, and inspect a program at a breakpoint.
section: Workbench
order: 34
---

Open **Run & Debug** in the sidebar with a local project open. Use **Run** for project commands and **Debug** when you need to pause execution and inspect program state.

## Run a project command

In the **Run** tab, choose a command and read its output in the integrated terminal. Devyy can show Cargo commands from a root `Cargo.toml`, scripts from a root `package.json`, or a pytest command for a Python project. For JavaScript scripts, the lockfile determines which package manager Devyy uses, with npm as the default. Check that the selected terminal is at the project root and ready to accept a command.

If you see **No project tasks found**, or the script belongs to a nested package, open the terminal, change to the directory that owns the script, and run it using the project's usual command. Install the project dependencies and toolchain using the project's own instructions.

## Pause at a breakpoint

1. Prepare the debugger on the computer running Devyy.

   | Project | Prerequisite |
   | --- | --- |
   | Rust, C, or C++ | Build a binary with debug symbols. Make `lldb-dap` available on Devyy's PATH. |
   | Python | Install `debugpy` into the interpreter Devyy launches. It runs `python` on Windows and `python3` on macOS and Linux. |

2. Open the source file and click beside an executable line number to add a breakpoint.
3. In **Run & Debug → Debug**, choose **Rust / C / C++ (LLDB)** or **Python (debugpy)**.
4. Enter the path to the compiled program or Python script relative to the workspace root. Use **Choose file** to select a file inside the workspace.
5. Select **Start debugging**. If the debugger stops at entry, choose **Continue** to reach your breakpoint.
6. When execution pauses, select a stack frame and inspect its variables. Use the step controls to advance through the code.

If the adapter fails to start, check its executable and restart Devyy after changing its PATH. If a compiled program misses a breakpoint, rebuild with debug symbols and confirm that **Program to debug** points to the fresh binary.

For an [SSH workspace](remote-workspaces.md), start the debugger using the project's tooling in the remote terminal.
