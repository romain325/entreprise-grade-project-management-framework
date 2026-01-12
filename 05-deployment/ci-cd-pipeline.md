# CI/CD Pipeline

## Core Principles

- Automate everything that can be automated
- Fail fast with clear, actionable feedback
- Keep pipeline fast to encourage frequent commits

## Rules

### Pipeline Configuration

- MUST define pipeline as code
- MUST version control pipeline configuration
- MUST document pipeline structure
- SHOULD make pipelines self-contained and reproducible
- SHOULD minimize pipeline dependencies on external services

### Environment Variables

- MUST use environment variables for configuration
- MUST use secret management systems

### Pipeline Performance

- MUST keep pipeline under 10 minutes when possible
- MUST parallelize independent stages
- SHOULD cache dependencies and build outputs
- SHOULD use incremental builds and tests
- MAY split pipeline for different branches

### Failure Handling

- MUST provide clear failure messages
- MUST notify team of pipeline failures immediately
- MUST block merges if pipeline fails
- SHOULD preserve failed build artifacts for debugging
- SHOULD distinguish between transient and permanent failures
- MAY auto-rollback on deployment failures

### Branch Policies

- MUST run full pipeline on main/master branch
- MUST require pipeline success before merging
- SHOULD run subset of tests on feature branches for speed
- SHOULD run full tests on pull requests
- SHOULD allow manual triggering of pipeline stages
- MAY have different pipelines for different branch types

### Infrastructure as Code

- MUST define infrastructure as code
- MUST version control infrastructure definitions
- MUST validate infrastructure changes in pipeline
- SHOULD use infrastructure testing tools
- SHOULD apply infrastructure changes through pipeline
- SHOULD implement infrastructure drift detection
- MAY use infrastructure change previews

### Documentation

- MUST document pipeline architecture
- MUST document how to run pipeline locally
- MUST document deployment process
- SHOULD include troubleshooting guide
- SHOULD document pipeline variables and secrets
- SHOULD maintain runbooks for common issues

### Compliance and Audit

- MUST maintain audit logs of deployments
- MUST track who deployed what and when
- MUST implement approval workflows for production
- SHOULD maintain compliance evidence
- SHOULD implement change management integration
- SHOULD archive build artifacts per retention policy
