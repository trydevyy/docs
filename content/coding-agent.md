---
title: Use the coding agent
description: Connect a supported provider, choose what the agent can read, and review proposed edits.
section: Coding agent
order: 50
---

Devyy has a built-in agent in the right sidebar. Configure a provider in **Settings → AI providers** before starting a conversation. The setup depends on the provider. For example, ChatGPT uses an account authorization flow, while an API provider can require credentials and a model selection.

## Ask about a file

1. Open a project, then open the agent sidebar.
2. Select your configured model and start a new conversation.
3. Select the relevant code and choose **Attach** in the composer. You can also attach files, problems, or terminal output when the question depends on them.
4. Ask a specific question, such as “Where does this function handle an empty input, and what behavior should a test cover?”

Review the attachment chips before sending. Devyy sends the attached content to the configured provider. If a log contains credentials or private data, copy a sanitized excerpt into your message. If a snapshot is truncated, attach a smaller selection with the relevant lines.

## Choose a mode for the task

Open **Agent options** in the composer. Choose **Ask** to understand code, **Plan** to outline an implementation, **Review** to inspect changes, or **Agent** to request an implementation. The **Agent workspace access** setting controls which workspace operations the provider can request.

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
