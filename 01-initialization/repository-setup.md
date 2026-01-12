# Repository Setup

## Core Principles

- Repository structure reflects project boundaries
- Clear ownership and access controls from day one
- Consistent naming enables discovery and automation

## Rules

### Repository Creation

- MUST use kebab-case for repository names
- MUST include meaningful description in repository metadata
- MUST initialize with .gitignore appropriate for the technology stack
- SHOULD add repository topics/tags for discoverability

### Branch Configuration

- MUST protect main branch from direct pushes
- MUST use develop as rolling and main as stable
- SHOULD require pull request reviews before merging to default branch
- SHOULD enable branch deletion after merge to keep repository clean
- MUST use branch naming prefixes (feat/, fix/, docs/, cicd/, test/)

### Repository Settings

- MUST configure required status checks before merge
- SHOULD enable security alerts and automated dependency updates
- SHOULD disable merge commits if using squash or rebase strategy
- SHOULD configure automatic stale branch cleanup

### Access Control

- MUST define clear team roles (read, write, admin)
- MUST limit admin access to project leads and maintainers
- SHOULD use team-based permissions rather than individual assignments
- SHOULD document access request process for new contributors
- CAN use CODEOWNERS file to define code ownership boundaries

### Git Configuration

- MUST configure Git LFS for large binary files if needed
- SHOULD include .gitattributes for consistent line endings
- SHOULD configure merge strategy as merge at repository level
- MAY include git hooks in repository for automated checks
