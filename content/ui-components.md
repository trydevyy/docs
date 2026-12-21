---
title: Markdown and UI components
description: Preview the Markdown styles and interactive components available in Devyy Docs.
section: Reference
order: 90
---

Try the examples here before using them in a guide. To copy an example's markup, open the menu next to **Copy page** and choose **View as Markdown**.

## Text and headings

Use **bold** for controls such as **Open folder**, *emphasis* when a word needs extra attention, and `inline code` for names like `package.json`. Use ~~strikethrough~~ when the old text still matters. You can link to [another guide](installation.md) or jump to [a section on this page](#code-blocks-and-groups).

### Keyboard shortcuts and badges

Press \<Kbd>Ctrl K\</Kbd> or \<Kbd>⌘ K\</Kbd> to open docs search.

\<Badge>Stable\</Badge> \<Badge variant="new">New\</Badge> \<Badge variant="beta">Beta\</Badge> \<Badge variant="warning">Deprecated\</Badge>

#### Subheading example

Use a smaller heading for a detail within a section.

> Open the project's root folder so the editor and terminal start from the same directory.

---

## Lists and tables

- Open a folder to populate Explorer.
  - Expand a directory to see its files.
- Choose a file to open it in a tab.

1. Make a change.
2. Save the file.

- [x] Open a project
- [ ] Run its tests

| Action | macOS | Windows and Linux |
| --- | --- | --- |
| Save the file | ⌘ S | Ctrl S |
| Open the Command palette | ⌘ Shift P | Ctrl Shift P |

## Cards and images

:::cards cols="2"
:::card title="Install Devyy" icon="download" href="installation.md"
Download the package for your operating system and open a project.
:::

:::card title="Workbench" icon="folder"
Keep your files, search results, and project commands within reach.
:::
:::

![Devyy workbench with Explorer, editor, terminal, and coding agent](https://raw.githubusercontent.com/trydevyy/devyy/v0.5.0/.github/assets/workbench.png)

## Callouts

:::note
Your project files stay in the folder you opened.
:::

:::info
The Command palette can find commands by name.
:::

:::tip
Use a second window to keep two projects open side by side.
:::

:::callout type="important"
Save all edited files before you package your project.
:::

:::warning
A public port forward can be opened by anyone with the address.
:::

:::callout type="caution"
Check the selected terminal before running a project command.
:::

:::danger
Discarding a working-tree change removes the unsaved and unstaged edits for that file.
:::

## Tabs and accordion

Use tabs for alternatives, such as shortcuts on different platforms. Put optional details in an accordion so the main steps stay easy to scan.

:::tabs
:::tab title="macOS" icon="apple"
Press **⌘ P** to open the file picker.
:::

:::tab title="Windows and Linux" icon="terminal"
Press **Ctrl P** to open the file picker.
:::
:::

:::accordion title="Find the same action in the Command palette" icon="search"
Open the Command palette and choose **Go to file**.
:::

## Steps and file tree

:::steps
:::step title="Open the project root"
Select the folder containing the project manifest.
:::

:::step title="Find the entry point"
Open Explorer and expand the source directory.
:::
:::

:::file-tree
sample-project/
  src/
    index.ts
  package.json
  README.md
:::

## Code blocks and groups

This block shows a title, line numbers, a highlighted line, and an emphasized word.

```ts title="index.ts" showLineNumbers {2} /workspace/
const workspace = "Devyy";
const message = `Open ${workspace}`;
console.log(message);
```

The diff shows a removed line and its replacement.

```diff title="README.md"
- Open the current directory.
+ Open the project's root directory.
```

:::code-group
```bash title="Bash"
printf 'Ready\n'
```

```powershell title="PowerShell"
Write-Output 'Ready'
```
:::
