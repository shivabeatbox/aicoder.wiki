# Service Level Agreement — Scrum AI (Jira Ticket to Claude Code)

**Effective Date:** February 21, 2026
**Last Updated:** February 21, 2026

## 1. Overview

This Service Level Agreement ("SLA") defines the support and service commitments for Agile AI, an Atlassian Forge app that connects Jira issues to GitHub Actions workflows powered by Claude Code.

## 2. Business Hours

| Detail | Value |
|--------|-------|
| **Support Hours** | Monday to Friday, 9:00 AM – 6:00 PM |
| **Timezone** | IST (Indian Standard Time, UTC+5:30) |
| **Non-Working Days** | Saturdays, Sundays, and public holidays |

Support requests received outside of business hours will be acknowledged on the next business day.

## 3. Incident Severity Levels

| Severity | Description | Example |
|----------|-------------|---------|
| **Critical (P1)** | App is completely unavailable or a security vulnerability is actively exploited | Webhook endpoint compromised, all workflow triggers failing |
| **High (P2)** | Major functionality is impaired for multiple users | Code generation fails for all projects, settings cannot be saved |
| **Medium (P3)** | Partial loss of functionality with a workaround available | Status updates not reflecting in the issue panel |
| **Low (P4)** | Minor issue or cosmetic defect with no functional impact | UI alignment issue, typo in a comment |

## 4. Response Times

| Severity | Initial Response | Status Update Frequency |
|----------|-----------------|------------------------|
| **Critical (P1)** | Within 4 business hours | Every 4 business hours |
| **High (P2)** | Within 8 business hours | Every 1 business day |
| **Medium (P3)** | Within 2 business days | Every 3 business days |
| **Low (P4)** | Within 5 business days | As needed |

## 5. Resolution Times

| Severity | Target Resolution |
|----------|------------------|
| **Critical (P1)** | 1 business day |
| **High (P2)** | 3 business days |
| **Medium (P3)** | 10 business days |
| **Low (P4)** | 30 business days |

Resolution times are targets, not guarantees. Complex issues may require extended timelines, in which case affected users will be notified.

## 6. Uptime

Agile AI runs entirely on Atlassian Forge. App availability is dependent on the Atlassian Forge platform. The app itself does not introduce any additional hosted infrastructure. For Forge platform status, refer to [status.atlassian.com](https://status.atlassian.com).

## 7. Support Channels

| Channel | Details |
|---------|---------|
| **Email** | Designated support contact |
| **Atlassian Marketplace** | Via the app listing support link |

## 8. Exclusions

This SLA does not cover:

- Issues caused by third-party services (GitHub API outages, Atlassian Forge platform downtime)
- Problems resulting from misconfigured GitHub tokens, workflows, or repository permissions
- Feature requests or enhancement suggestions
- Issues arising from unauthorized modifications to the app

## 9. Security Incidents

Security vulnerabilities follow separate timelines as defined in our [Security Policy](SECURITY.md):

| Type | Response |
|------|----------|
| **Critical vulnerabilities** | Patched within 10 business days |
| **Non-critical vulnerabilities** | Patched within 30 business days |

## 10. Changes to This SLA

This SLA may be updated from time to time. Changes will be communicated through the Atlassian Marketplace listing and take effect upon publication.
