# Security Policy

Marketing OS is an open-source knowledge and software repository. We take security reports seriously, especially when they affect code, automation, integrations, agents, data handling or people using tools built from this repository.

This policy explains which versions we support and how to report a vulnerability responsibly.

## 1. Supported versions

Security fixes are generally applied to the latest version on the default branch.

| Version | Security support |
|---|---|
| Latest default branch | Supported |
| Older releases and forks | Not guaranteed |

If you use a copy, fork or older release, check whether the issue also affects the latest version before reporting it.

## 2. What to report

Please report vulnerabilities that could affect the confidentiality, integrity or availability of users, systems or data.

Examples include:

- Exposed API keys, credentials, tokens or other secrets
- Authentication or authorization weaknesses
- Insecure handling of personal or sensitive data
- SQL injection, command injection or cross-site scripting
- Unsafe file uploads, downloads or processing
- Vulnerable dependencies with a practical impact
- Server-side request forgery or insecure network access
- Agent or automation behaviour that can expose data or perform unauthorized actions
- Insecure defaults in scripts, integrations, examples or deployment instructions

If you are unsure whether something qualifies, report it privately and explain what you found.

## 3. How to report a vulnerability

**Do not publish suspected vulnerabilities in public GitHub issues, discussions, pull requests or social media posts.**

Use the repository's private vulnerability reporting feature on GitHub, if enabled:

1. Open the repository's **Security** tab.
2. Select **Report a vulnerability**.
3. Provide the details requested by GitHub.

If private vulnerability reporting is not enabled, use the private contact channel published by the repository maintainers. Do not include credentials, personal data or exploit details in a public issue while asking for that channel.

Please include as much of the following as you safely can:

- A clear description of the issue
- The affected file, component, version or commit
- The conditions needed to reproduce it
- Steps to reproduce, or a minimal proof of concept
- The likely impact and who could be affected
- Any suggested mitigation
- Whether the issue may already be publicly known

You do not need to prove the issue by accessing someone else's data, disrupting a service or going beyond systems you own or are explicitly authorized to test.

## 4. What happens after a report

Maintainers will make a reasonable effort to:

1. Acknowledge receipt of the report.
2. Review and validate the issue.
3. Assess its severity and practical impact.
4. Coordinate a fix or mitigation.
5. Prepare an update or advisory when appropriate.
6. Credit the reporter if they want to be credited and it is safe to do so.

Please allow maintainers reasonable time to investigate and coordinate a fix before disclosing the vulnerability publicly.

We cannot promise a particular response or resolution timeline. The time required depends on severity, complexity, maintainer availability and whether other parties need to be involved.

## 5. Responsible disclosure

Please:

- Act in good faith and avoid privacy violations.
- Test only systems and accounts you own or are authorized to test.
- Avoid accessing, changing or deleting other people's data.
- Avoid service disruption, denial-of-service testing or social engineering.
- Share only the minimum proof needed to demonstrate the issue.
- Give maintainers a reasonable opportunity to investigate and address the problem before public disclosure.

We will aim to work constructively with good-faith security researchers.

## 6. Secrets and sensitive information

Never commit real credentials, API keys, access tokens, private keys, passwords, production data or personal information.

If you discover a secret in the repository:

- Do not use it or test what it can access.
- Report it privately using the process above.
- If it belongs to you, revoke or rotate it immediately.
- Remember that deleting a secret from the latest commit does not remove it from Git history or copies already made.

Examples and tutorials should use clearly fake placeholder values.

## 7. Scope and limitations

This policy covers security issues in materials maintained in the Marketing OS repository, including code, scripts, automation, agent examples, configuration and deployment guidance.

It does not authorize testing third-party services, websites, APIs, infrastructure or accounts mentioned in the repository. Those systems have their own owners and security policies.

Marketing OS is an open-source project. Unless a separate written agreement says otherwise, this policy does not create a bug bounty, paid testing program, service-level agreement or guarantee of support.

## 8. Updates to this policy

Maintainers may update this policy as the repository, its software and its security practices evolve. Check the latest version in the repository before submitting a report.

---

**Found something real? Report it privately. Help us fix it without putting users or their data at risk.**
