# Security Policy

This is the canonical security and vulnerability disclosure policy for the **Everhush** GitHub organization (`github.com/everhush`). Unless a repository defines its own local `SECURITY.md`, this policy applies across Everhush public repositories.

## Supported Scope

Everhush projects include pre-release tools, infrastructure specifications, and open-source developer utilities. Security fixes are prioritized on each repository's active default branch (`main` or `master`).

## Coordinated Vulnerability Disclosure Workflow

### 1. Private Vulnerability Reporting
**Do not open public GitHub issues, pull requests, or discussions containing exploit details, unpatched vulnerabilities, credentials, or sensitive logs.**

Report security vulnerabilities privately using one of these channels:
1. **GitHub Private Vulnerability Reporting (Preferred):** Open a private vulnerability report from the repository's **Security → Advisories → Report a vulnerability** tab.
2. **Private Maintainer Contact:** If private reporting is unavailable for a repository, email **ycantistudy@gmail.com** with the repository name, affected commit/version, vulnerability class, impact assessment, minimal reproduction steps, and redacted supporting evidence.

### 2. Initial Triage and Severity Assessment
- Maintainers aim to acknowledge receipt within **72 hours** and perform initial triage within **7 days**.
- Reports are assessed for scope, exploitability, and severity (CVSS v3/v4 qualitative severity: Critical, High, Medium, Low).
- Reporters receive confirmation of triage status and whether the report is accepted as a security issue.

### 3. Confidential Investigation and Remediation
- Confirmed vulnerabilities are investigated and patched confidentially using GitHub's private temporary forks inside **Security Advisories** (or private remediation branches for private infrastructure repositories).
- Avoid sharing unpatched exploit payloads or patch diffs publicly until fixes are merged and released.

### 4. Security Advisories and CVE Assignment
- For confirmed Medium, High, or Critical vulnerabilities affecting public software releases or libraries, maintainers publish a **GitHub Security Advisory**.
- Where appropriate for externally consumable packages or runtimes, maintainers request a **CVE identifier** directly through the GitHub Security Advisory workflow before publication.

### 5. Coordinated Public Disclosure
- Public advisories and release notes are published **after** a fix or effective mitigation is available on the default branch (or after a mutually agreed remediation window, typically up to **90 days** for coordinated disclosure).
- Credit is given to researchers who follow coordinated disclosure unless anonymity is requested.

## Research Rules & Safe Harbor
- Only test against your own local instances or explicitly authorized disposable environments.
- Never access, modify, or exfiltrate other users' data, production credentials, or private infrastructure.
- Never run denial-of-service, spam, or social engineering tests against Everhush contributors or hosted services.
