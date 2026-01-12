# Environment Setup

## Core Principles

- Minimize environment-specific differences to reduce bugs
- Make local development as close to production as possible
- Automate environment provisioning to ensure consistency

## Rules

### Environment Types

- MUST define at minimum local, staging, and production environments
- SHOULD include dedicated development environment for integration testing
- SHOULD use consistent naming conventions across all environments
- MAY include additional environments (QA, demo) based on project needs

### Local Development

- MUST provide automated setup script or detailed instructions for local environment
- MUST use containerization when possible
- SHOULD provide mock/stub services for external dependencies

### Environment Parity

- MUST use same technology stack across all environments
- SHOULD be able to switch infrastructure bricks when abstraction is a feature
- MUST maintain configuration parity except for environment-specific values
- SHOULD use infrastructure-as-code for environment provisioning (EAAS)
- SHOULD automate environment setup to prevent configuration drift
- MAY use different resource sizes but same architecture patterns

### Environment Configuration

- MUST use environment variables for environment-specific settings
- MUST provide clear documentation of all configuration variables
- MUST validate required configuration at application startup
- SHOULD provide sane defaults for non-sensitive local development settings

### Access and Security

- MUST restrict production environment access to authorized personnel only
- MUST share authorization via specialized tooling
- MUST use separate credentials for each environment
- MUST NOT use production data in non-production environments without anonymization
- SHOULD implement role-based access control for environment management
- CAN log all access to production environments

### Environment Health

- MUST implement health check endpoints for all environments
- SHOULD monitor environment resource usage and set alerts
- SHOULD automate environment smoke tests (non regression) after deployment
- MAY implement automatic environment refresh/rebuild schedules
