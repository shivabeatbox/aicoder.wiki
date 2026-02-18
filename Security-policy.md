# Security Policy — Agile AI (Jira Ticket to Claude Code)

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in Agile AI, please report it responsibly.

**Do not** open a public GitHub issue for security vulnerabilities.

### How to Report

1. **Email:** Send details to your designated security contact
2. **Atlassian AMS:** If you are an Atlassian Marketplace reviewer, file a ticket in the [Atlassian Marketplace Security (AMS)](https://ecosystem.atlassian.net) project

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline

- **Acknowledgement:** Within 2 business days
- **Initial assessment:** Within 5 business days
- **Critical vulnerabilities:** Patched within 10 business days
- **Non-critical vulnerabilities:** Patched within 30 business days

We follow the [Atlassian Marketplace Security Bug Fix Policy](https://developer.atlassian.com/platform/marketplace/security-bugfix-policy/).

## Security Architecture

### Platform

Agile AI runs entirely on **Atlassian Forge**, a serverless platform managed by Atlassian. There are no self-hosted servers, databases, or infrastructure.

### Data Storage

| Data | Storage Method | Encryption |
|------|---------------|------------|
| Project settings (repo, branch, workflow path) | Forge app storage (`storage.set`) | Encrypted at rest by Atlassian |
| GitHub PAT | Forge secret storage (`storage.setSecret`) | Encrypted at rest with additional isolation |
| Webhook HMAC secret | Forge secret storage (`storage.setSecret`) | Encrypted at rest with additional isolation |
| Workflow status (per issue) | Forge app storage (`storage.set`) | Encrypted at rest by Atlassian |

- All storage is scoped per Jira Cloud site
- No data is accessible across sites or apps
- All data is deleted when the app is uninstalled

### Authentication & Authorization

- The app uses `asApp()` for all Jira API calls (app identity, not user impersonation)
- GitHub PAT is used solely for GitHub API authentication (workflow dispatch and connection testing)
- License status is checked before allowing workflow triggers (both backend and frontend)
- The PAT is never returned to the frontend — only a boolean `hasToken` flag is exposed

### External Communication

| Destination | Protocol | Purpose |
|-------------|----------|---------|
| `api.github.com` | HTTPS (TLS 1.2+) | Trigger workflows, test repository connections |

No other external services are contacted. The app does not communicate with Anthropic or any AI service directly.

### Input Validation

- **Settings inputs:** Validated with strict regex patterns (alphanumeric + limited special characters)
- **URL parameters:** Encoded with `encodeURIComponent()` to prevent injection
- **Jira API parameters:** Sanitized via Forge's `route` tagged template literal
- **Issue descriptions:** Truncated to 10,000 characters before external transmission
- **Webhook payloads:** Parsed in try/catch with required field validation

### Logging

- The app does not log sensitive information (PII, credentials, tokens, API keys)
- The only log statement captures error messages from failed Jira API comment posts
- No end-user data is logged

### Permissions (Principle of Least Privilege)

| Scope | Justification |
|-------|---------------|
| `storage:app` | Store project settings, encrypted tokens, and workflow status |
| `read:jira-work` | Read issue details (key, title, description) for code generation |
| `write:jira-work` | Post comments on issues with PR results |

No admin scopes, user management scopes, or broad permissions are requested.

### Web Trigger

The app exposes a Forge web trigger endpoint (`/workflow-callback`) that receives GitHub Actions workflow completion callbacks. This endpoint:
- **Authenticates** every request via HMAC-SHA256 signature verification before processing
- The shared secret is stored in Forge Secure Storage (`storage.setSecret`) and never exposed in logs
- Callers must include an `x-agile-ai-signature` header containing the hex-encoded HMAC-SHA256 digest of the request body
- Requests with a missing or invalid signature are rejected with `401` / `403` before any data is written
- Uses timing-safe comparison (`crypto.timingSafeEqual`) to prevent timing attacks
- Validates JSON input structure
- Requires `issueKey` field
- Only writes to Forge app storage and posts Jira comments
- Does not execute arbitrary code or commands

### Third-Party Dependencies

- Dependencies are regularly scanned using `npm audit`
- Production dependencies are limited to `@forge/api` and `@forge/resolver`
- Frontend dependencies: `react`, `react-dom`, `@forge/bridge`
- Vulnerabilities are reviewed and addressed before each deployment

### Incident Response

In the event of a security incident or critical vulnerability:

1. Affected customers and Atlassian will be notified promptly
2. Communication will follow the [Atlassian App Security Incident Communication Template](https://developer.atlassian.com/platform/marketplace/app-security-incident-communication-template/)
3. Vulnerability notifications will follow the [Atlassian App Vulnerability Notification Template](https://developer.atlassian.com/platform/marketplace/app-vulnerability-notification-template/)
4. Incident management will follow the [Atlassian Security Incident Management Guidelines](https://developer.atlassian.com/platform/marketplace/app-security-incident-management-guidelines/)

## Compliance

- No personal user data (names, emails, account IDs) is stored by the app
- No cookies, analytics, or tracking mechanisms are used
- Data handling practices are documented in the app's Privacy Policy
- The app adheres to Atlassian Marketplace security requirements
