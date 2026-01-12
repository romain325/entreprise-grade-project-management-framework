# Dependency Management

## Core Principles

- Minimize dependencies to reduce complexity and risk
- Keep dependencies up-to-date for security and stability
- Evaluate dependencies carefully before adoption

## Rules

### Dependency Selection

- MUST evaluate need before adding dependency
- MUST assess dependency quality and maintenance
- MUST review dependency license compatibility
- MUST check dependency security track record
- SHOULD prefer established, well-maintained dependencies
- SHOULD evaluate dependency size and performance impact
- SHOULD consider alternatives including implementing yourself
- SHOULD check dependency update frequency and community

### License Compliance

- MUST verify all dependency licenses
- MUST ensure licenses compatible with project license
- MUST maintain inventory of all dependency licenses
- MUST comply with license attribution requirements
- SHOULD automate license scanning
- SHOULD flag restrictive licenses (GPL, AGPL) for review
- SHOULD avoid licenses with patent clauses when possible
- SHOULD document license compliance procedures

### Version Management

- MUST use lock files to ensure reproducible builds
- MUST specify version ranges appropriately
- MUST document version pinning rationale
- SHOULD use semantic versioning constraints
- SHOULD allow patch updates automatically
- SHOULD review minor updates carefully
- SHOULD plan for major version upgrades
- SHOULD test updates in non-production first

### Monorepo Dependency Management

- MUST use workspace/multi-package features
- MUST share dependencies across packages when possible
- SHOULD centralize dependency versions
- SHOULD avoid duplicate dependencies
- SHOULD define clear dependency boundaries
- MAY use dependency hoisting carefully

### Dependency Removal

- SHOULD regularly review and remove unused dependencies
- SHOULD test thoroughly after removing dependencies
- SHOULD check for orphaned transitive dependencies
- MAY use tools to detect unused dependencies

### Build Tool Configuration

- MUST configure dependency management in build tool
- MUST use consistent package manager across team
- MUST commit lock files to version control
- SHOULD optimize dependency resolution speed
- SHOULD configure private registry access
- SHOULD document build tool configuration
- MAY use caching for faster builds

### Deprecated Dependencies

- MUST plan migration from deprecated dependencies
- MUST monitor deprecation notices
- SHOULD prioritize migration based on sunset timeline
- SHOULD allocate time for deprecation migrations
- SHOULD communicate deprecation impacts to team
- SHOULD test alternatives before migrating
