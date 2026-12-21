---
title: Work with Git branches and history
description: Switch branches, review incoming and outgoing commits, and inspect earlier versions in the commit graph.
section: Workbench
order: 32
---

Open **Source Control** and check the repository and branch names before you make a change. If the workspace contains several repositories, select the one that owns the files you are editing.

## Start a branch

1. Save your open files and review **Changes**, including the **Staged** and **Working tree** groups.
2. Select **Create Git branch** near the current branch name. Enter a name such as `fix/empty-search` and confirm to create and switch to it.
3. Use **Repositories → Branches** to find and switch between local branches. **Fetch all remotes** refreshes remote branch information. Save your work and check Git's status before switching if you have local changes.
4. Confirm the active branch name before [staging and committing](terminal-and-git.md#review-and-commit-changes).

## Send and receive changes

The tracking line shows the upstream branch when one is configured. Incoming commits are commits on the tracked branch that your current branch lacks. Outgoing commits are local commits that the tracked branch lacks.

| What you want to do | Action |
| --- | --- |
| Bring in commits from the upstream branch | **Pull changes** |
| Send your commits to the upstream branch | **Push changes** |
| Set an upstream for a new branch | **Publish branch** |

When publishing, Devyy uses the only configured remote, or `origin` when there are multiple remotes.

:::accordion title="Git rejected my push"
Check the tracking line and read the full error. Verify the remote, branch, and credentials. If your branch has diverged from its upstream, use the terminal and follow your repository's merge or rebase workflow.
:::

In an SSH workspace, Git uses the remote project, so investigate credentials and remotes from the [remote terminal](remote-workspaces.md).

## Find the commit that changed a file

1. Choose **History → Open commit graph**. Search by commit subject or hash, or pick a commit from the graph.
2. Select the commit and inspect its changed files. For a merge commit, select the parent you want to compare against.
3. Open a file from the commit details to read its historical diff. Open the file from Explorer to edit the current working copy.

:::tip
If a file appears in both **Staged** and **Working tree**, open both entries. The staged diff is what your commit will include. The working-tree diff shows edits made since staging.
:::
