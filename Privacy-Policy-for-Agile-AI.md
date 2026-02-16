# Privacy Policy — Agile AI (Jira Ticket to Claude Code)

**Last updated:** February 17, 2026

This privacy policy describes how the Agile AI Jira app ("the App") collects, uses, and stores information when installed on your Atlassian Jira Cloud instance.

## 1. Overview

Agile AI is an Atlassian Forge app that connects Jira issues to GitHub Actions workflows powered by Claude Code. It allows users to trigger AI-generated code changes directly from Jira issues and receive pull request links back in Jira.

## 2. Data We Collect and Store

### Jira Issue Data (read-only, not stored externally)

- Issue key (e.g., PROJ-123)
- Issue summary/title
- Issue description (plain text, truncated to 10,000 characters)

This data is read from Jira at the time a workflow is triggered and passed to GitHub Actions via the workflow dispatch API. It is **not** stored by the App beyond the duration of the workflow trigger request.

### Project Configuration Settings

The following settings are stored per-project using Atlassian Forge's built-in app storage:

- GitHub repository owner and name
- GitHub Actions workflow file path
- Default branch name

### GitHub Personal Access Token (PAT)

- A GitHub PAT is stored per-project using Atlassian Forge's **encrypted secret storage** (`storage.setSecret`).
- The token is used solely to authenticate with the GitHub API to trigger workflows and test connections.
- The token is never exposed in the UI after being saved (only a boolean `hasToken` flag is returned).

### Workflow Status

- Per-issue status records (running, success, failure) are stored in Forge app storage.
- These records include: status, pull request URL, pull request title, branch name, and a timestamp.
- This data is used to display PR results in the Jira issue panel.

## 3. Where Data Is Stored

All App data is stored within **Atlassian Forge's infrastructure**. The App does not operate any external servers, databases, or third-party storage services. Forge app storage is scoped to your Jira Cloud site and is not accessible by other Atlassian sites or apps.

## 4. External Services

The App communicates with the following external service:

| Service | Purpose | Data Sent |
|---|---|---|
| **GitHub API** (`api.github.com`) | Trigger workflows, test repository connections | GitHub PAT (as auth header), repository owner/name, workflow path, Jira issue key, title, and description (as workflow inputs) |

The App does **not** send data to Anthropic or any AI service directly. AI processing occurs within your own GitHub Actions runner when the workflow executes.

## 5. Data Shared with GitHub

When a workflow is triggered, the following Jira data is passed to GitHub Actions as workflow dispatch inputs:

- Jira issue key
- Jira issue title
- Jira issue description (truncated to 10,000 characters)
- Target branch name

This data is visible in your GitHub repository's Actions logs, subject to your GitHub repository's access controls.

## 6. Data Retention

- **Project settings and tokens:** Stored until explicitly deleted by a project administrator via the App's settings page, or until the App is uninstalled.
- **Workflow status records:** Stored indefinitely in Forge app storage. They are overwritten each time a new workflow is triggered for the same issue.
- **Jira issue data:** Not persisted by the App. Read at trigger time and passed through to GitHub.

When the App is uninstalled from your Jira site, all Forge app storage data (settings, tokens, and status records) is deleted by Atlassian in accordance with the [Forge data residency and deletion policies](https://developer.atlassian.com/platform/forge/data-residency/).

## 7. Data Access

- Only users with access to the Jira project can see the issue panel and trigger workflows.
- Only Jira project administrators can configure settings and manage the GitHub PAT.
- The App does not provide any external API or endpoint that exposes stored data, except for the Forge web trigger which accepts workflow completion callbacks from GitHub Actions.

## 8. Cookies and Tracking

The App does **not** use cookies, analytics, tracking pixels, or any form of user tracking.

## 9. Sub-processors

The App relies on the following sub-processors:

| Sub-processor | Role |
|---|---|
| **Atlassian (Forge)** | App hosting, data storage, secret storage |
| **GitHub** | Workflow execution, code repository hosting |

## 10. Security

- GitHub PATs are stored using Forge's encrypted secret storage and are never logged or returned to the frontend.
- All communication with external services uses HTTPS.
- The App runs entirely within Atlassian Forge's sandboxed environment.
- Input validation is performed on all user-provided configuration values.

## 11. Your Rights

You can exercise the following rights at any time:

- **Access:** View all stored settings via the project settings page.
- **Deletion:** Delete all stored settings and tokens via the "Delete Settings" action in project settings.
- **Portability:** Settings are visible in plain text in the project settings UI.
- **Uninstall:** Removing the App from your Jira site deletes all associated Forge storage data.

## 12. Changes to This Policy

We may update this privacy policy from time to time. Changes will be reflected in the "Last updated" date at the top of this document.

## 13. Contact

If you have questions about this privacy policy or the App's data practices, please open an issue on the project's GitHub repository.
