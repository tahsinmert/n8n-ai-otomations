# Security Policy

## Supported Content

This repository contains importable n8n workflow templates. Users are responsible for reviewing every workflow before production use.

## Reporting a Vulnerability

If you find a security issue, open a private GitHub security advisory when available or contact the repository maintainer. Do not publish working exploits, live tokens, credentials, webhook secrets, or private customer data in public issues.

## Security Checklist for Users

- Rotate any credentials that were accidentally committed.
- Replace all sample webhook URLs, sheet IDs, folder IDs, email addresses, and Slack channels.
- Use least-privilege credentials for each workflow.
- Add error handling, retries, and rate limits before high-volume execution.
- Review every AI prompt and external API action before activation.
