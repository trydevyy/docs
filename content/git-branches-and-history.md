---
title: Work with Git branches and history
description: Switch branches, review incoming and outgoing commits, and inspect earlier versions in the commit graph.
section: Workbench
order: 32
---

Open **Source Control** in a Git project. If the panel lists multiple repositories, select the one that contains the files you are working on. The branch, changes, and history shown in the panel belong to that repository.

## Start a branch

1. Save your open files and review **Changes**, including the **Staged** and **Working tree** groups.
2. Select **Create Git branch** near the current branch name. Enter a name such as `fix/empty-search` and confirm to create and switch to it.
3. Use **Repositories → Branches** to find and switch between local branches. **Fetch all remotes** refreshes remote branch information. Save your work and check Git's status before switching if you have local changes.
4. Confirm the active branch name before [staging and committing](terminal-and-git.md#review-and-commit-changes).

## Send and receive changes

The tracking line shows the upstream branch when one is configured. Incoming commits are commits on the tracked branch that your current branch lacks. Outgoing commits are local commits that the tracked branch lacks.

- Use **Pull changes** to bring in changes from the upstream branch.
- Use **Push changes** after committing to send your commits upstream. **Publish branch** creates an upstream for a new branch. Devyy uses the only configured remote, or `origin` when there are multiple remotes.
- If Git rejects a push, inspect the tracking line and error before retrying. Check the remote, branch, and credentials. If your branch has diverged from its upstream, use the terminal and follow your repository's merge or rebase workflow.

In an SSH workspace, Git uses the remote project, so investigate credentials and remotes from the [remote terminal](remote-workspaces.md).

## Find the commit that changed a file

1. Choose **History → Open commit graph**. Search by commit subject or hash, or pick a commit from the graph.
2. Select the commit and inspect its changed files. For a merge commit, select the parent you want to compare against.
3. Open a file from the commit details to read its historical diff. Open the file from Explorer to edit the current working copy.

If a file appears in both **Staged** and **Working tree**, review each entry separately. The staged diff is what you are about to commit. The working-tree diff shows edits made since staging.
