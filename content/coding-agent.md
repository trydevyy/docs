---
title: Use the coding agent
description: Connect a supported provider, choose what the agent can read, and review proposed edits.
section: Coding agent
order: 50
---

Open the agent in the right sidebar when you want help with code in Devyy. First connect a provider in **Settings → AI providers**. Depending on the provider, you may need to authorize an account, enter API credentials, or select a model.

## Ask about a file

:::steps
:::step title="Start a conversation"
Open your project and the agent sidebar, then select your configured model.
:::

:::step title="Attach the code you mean"
Select the relevant lines and choose **Attach** in the composer. You can also attach files, problems, or terminal output when they help explain the question.
:::

:::step title="Ask about a specific behavior"
Try “Where does this function handle an empty input, and what should a test cover?”
:::
:::

:::note
Review the attachment chips before sending. The configured provider receives the attached content. If a log contains credentials or private data, paste a sanitized excerpt. If an attachment is truncated, select a smaller range around the lines that matter.
:::

## Choose a mode for the task

Open **Agent options** in the composer.

| Mode | When to use it |
| --- | --- |
| **Ask** | Understand existing code or behavior |
| **Plan** | Outline an implementation before writing code |
| **Review** | Inspect a set of changes |
| **Agent** | Request an implementation |

Use **Agent workspace access** to choose which workspace operations the provider can request.

## Choose workspace access

| Access | What it allows |
| --- | --- |
| Attachments only | Use the context you explicitly include in the conversation. |
| Read workspace | List, search, and read eligible saved files in the current project. |
| Full workspace | Request broader file access and propose changes, subject to the provider integration and the workspace grant. |

These grants are scoped to the current workspace session. Start with attachments for questions about one file and use read access when the answer depends on several files. Use the access control in the agent toolbar to change or revoke a grant.

## Review and save a proposed edit

Use **Review diff** to inspect the proposal. For a text edit, **Apply to editor** puts the change in an unsaved buffer. Check the result, then save the file. If the file changed since the proposal was created, request a fresh proposal before applying.

After saving, review the [Git diff](terminal-and-git.md#review-and-commit-changes) and run the project's relevant [test command](run-and-debug.md#run-a-project-command).

AI code suggestions are a separate editor preference. You can use agent chat with AI completions disabled.
