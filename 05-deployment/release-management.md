# Release Management

## Core Principles

- Releases should be predictable and low-stress
- Clear communication prevents surprises
- Track and learn from every release

## Rules

### Release Versioning

- MUST use semantic versioning (major.minor.patch)
- MUST increment major version for breaking changes
- MUST increment minor version for new features
- MUST increment patch version for bug fixes
- SHOULD tag releases in version control
- SHOULD maintain version in single source of truth
- MAY use pre-release versions (alpha, beta, rc)

### Release Notes

- MUST create release notes for every release
- MUST include all user-facing changes
- MUST document breaking changes prominently
- MUST provide migration guides for breaking changes
- SHOULD categorize changes (features, fixes, improvements)
- SHOULD link to relevant issues or PRs

### Changelog

- MUST follow Keep a Changelog format
- MUST document all notable changes
- SHOULD update changelog with each release
- SHOULD include dates for each release
- SHOULD link versions to git tags or commits
- MAY auto-generate changelog from commits

### Deprecation Policy

- MUST announce deprecations in advance
- MUST provide migration path for deprecated features
- MUST include deprecation notices in documentation
- SHOULD give sufficient deprecation period (3-6 months)
- SHOULD support deprecated features during transition
- SHOULD communicate sunset timeline clearly
- MAY provide automated migration tools

### Release Metrics

- MUST track deployment frequency
- MUST track lead time for changes
- MUST track mean time to recovery
- MUST track change failure rate
- SHOULD track release duration
- SHOULD measure post-release stability
