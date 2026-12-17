# Everhush Organization Baseline (`.github`)

Central organization repository for shared Everhush policies and baseline automation:

- [`SECURITY.md`](SECURITY.md): Canonical coordinated vulnerability disclosure policy inherited by all Everhush repositories that do not define a repository-specific `SECURITY.md`.
- [`.github/workflows/reconcile-security-baseline.yml`](.github/workflows/reconcile-security-baseline.yml): Idempotent organization reconciliation workflow that detects newly created public repositories and reconciles the **Everhush Security Baseline**, branch deletion/force-push rulesets, Dependabot settings, and team permissions when an authorized `EVERHUSH_BASELINE_TOKEN` secret is configured.
