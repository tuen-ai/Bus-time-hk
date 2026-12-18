# Security Policy

## Supported Versions

The latest version on the default branch is actively maintained and supported for security updates. Older commits, forks, and locally modified builds are not supported.

This project is a static front-end application and does not publish separately versioned security releases. Fixes are applied on the default branch.

## Reporting a Vulnerability

Report suspected vulnerabilities privately via [GitHub Security Advisories](https://github.com/tuen-ai/Bus-time-hk/security/advisories/new) on this repository.

If private reporting is unavailable, open a minimal issue that only requests private contact. Do not include exploit details or other sensitive information in that public issue.

Please avoid public disclosure of sensitive details before a fix is ready. In your report, include:

- A short description of the issue and its impact
- Reproduction steps
- Affected files and URLs
- The commit or deployment you tested, if known

You can expect an initial response within 7 days. If the report is accepted, we will work on a fix and coordinate disclosure. If it is declined, we will explain why.

## Scope

This repository is a client-side web application (React, TypeScript, and Vite) for Hong Kong bus, minibus, light rail, and MTR arrivals. It has no application server of its own. The browser calls public transit, weather, and map data sources directly.

In scope:

- Cross-site scripting (XSS) and unsafe rendering of untrusted content
- Unsafe handling of user input, URLs, or share links
- Client-side issues that expose or misuse data stored in the browser
- Vulnerabilities in direct dependencies that affect the built application

Out of scope:

- Availability, accuracy, or security of third-party transit, weather, and map data sources
- Issues that require a compromised browser, device, or extension
- Denial of service against upstream public APIs
- Findings that only affect an outdated or locally modified build
