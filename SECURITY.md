# Security Policy

## About this repository

Telegram bot with a companion website for downloading video and music, written in TypeScript.

## Supported Versions

Only the latest code on the default branch receives security fixes. Older versions, forks and archived copies are provided as-is.

## Reporting a Vulnerability

Please do not report vulnerabilities through public issues, pull requests or discussions.

Use GitHub's private vulnerability reporting: open the **Security** tab of this repository and click **Report a vulnerability**. Include:

- a description of the vulnerability and its potential impact;
- steps to reproduce or a proof of concept;
- affected files, endpoints or components, if known.

If the **Report a vulnerability** button is unavailable, contact the repository owner privately via their GitHub profile.

## Response

- Acknowledgement within 7 days.
- Status updates at least every 14 days until resolution.
- Fixes and disclosure timing are coordinated with the reporter.

## Scope

- Exposure of the Telegram bot token, API keys or configuration secrets.
- Command injection or unauthorized actions through the bot.
- Vulnerabilities of the companion website: XSS, exposed data, insecure downloads or misconfigured hosting.
- Server-side issues that turn downloaded content or metadata into an attack vector.

## Out of Scope

- Abuse of the normal download functionality.
- Issues of third-party sources the bot downloads from.
- Telegram or hosting platform issues - report them to the platform.
