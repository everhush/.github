# Everhush Organization Baseline (`.github`)

Central organization repository for shared Everhush policies and baseline automation:

- [`AI_POLICY.md`](AI_POLICY.md): Public organization policy for AI-assisted development, pull requests and review. The complete canonical policy is also available on the website.

- [`SECURITY.md`](SECURITY.md): Canonical coordinated vulnerability disclosure policy inherited by all Everhush repositories that do not define a repository-specific `SECURITY.md`.
- [`.github/workflows/reconcile-security-baseline.yml`](.github/workflows/reconcile-security-baseline.yml): Idempotent organization reconciliation workflow that detects newly created public repositories and reconciles the **Everhush Security Baseline**, branch deletion/force-push rulesets, Dependabot settings, and team permissions when an authorized `EVERHUSH_BASELINE_TOKEN` secret is configured.
- [`.github/workflows/draft-conflicting-prs.yml`](.github/workflows/draft-conflicting-prs.yml): Reusable (`workflow_call`) and `push`-triggered workflow that marks open non-draft pull requests with merge conflicts as draft and posts a reminder comment to mark them ready for review once resolved.
