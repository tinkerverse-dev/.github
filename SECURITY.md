# Security Policy

## Supported Versions

Security fixes are applied to the latest `main` branch and the current `v1.x` release line of each repository in the `tinkerverse-dev` organization.

| Version | Supported |
| --- | --- |
| `main` / `v1.x` | Yes |
| Older commits or forks | No |

## Reporting a Vulnerability

Do not open public issues for suspected security vulnerabilities.

Instead, report vulnerabilities privately through GitHub:

1. Open the affected repository under `https://github.com/tinkerverse-dev`.
2. Navigate to the **Security** tab and select **Report a vulnerability**.
3. Include a concise description, affected file or commit, reproduction steps, and potential impact.

Initial acknowledgment is aimed within 5 business days. Confirmed issues are patched on `main`, covered with a regression test when feasible, and documented in release notes.

## Scope

Repositories in `tinkerverse-dev` are standalone engineering implementations designed for study, experimentation, and local execution. Vulnerabilities that affect local sandbox isolation, parser memory safety, protocol parsing, or CI workflow security are welcome. Denial-of-service reports that assume unauthenticated internet exposure for local CLI tools or toy servers are generally outside scope.
