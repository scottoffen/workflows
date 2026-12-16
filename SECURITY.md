# Security Policy

## Reporting a Vulnerability

Report security issues using GitHub's private vulnerability reporting feature: go to the Security tab of this repository and click "Report a vulnerability."

A private channel lets a fix be coordinated before disclosure, so use it instead of public issues, email, or social media.

## Scope

These workflows and actions are shared CI infrastructure for building, testing, and publishing .NET and PHP packages, WordPress themes and plugins, and Docusaurus sites. Plausible vulnerability classes include:

- Command injection through caller-supplied inputs.
- Secret exfiltration through workflow output, logs, or artifact contents.
- Path traversal in inputs that influence filesystem operations.

Issues in upstream actions (`actions/checkout`, `actions/setup-dotnet`, etc.) should be reported to those projects directly.

## Response Time

This is a solo-maintained open-source project, so response time is best effort and depends on availability. Expect acknowledgment within a week. Fixes are prioritized based on severity.

## Supported Versions

These workflows are not versioned. Callers reference them at `@main`, and fixes are made there.
