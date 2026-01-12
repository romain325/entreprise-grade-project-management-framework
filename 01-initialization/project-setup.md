# Project Setup

## Core Principles

- Start with minimal viable structure, expand as project grows
- Automate setup to reduce onboarding friction
- Document decisions early to prevent knowledge loss

## Rules

### Project Structure

- MUST define clear separation between source code, tests, and configuration
- MUST include a root-level README.md with project purpose and quick start and links to to more detailed doc
- SHOULD use consistent naming conventions across all projects in the organization
- SHOULD organize by feature or domain rather than technical layer when possible
- MAY use monorepo structure for closely related projects

### Scaffolding

- MUST use project templates or generators when available to ensure consistency
- MUST include package manager lock files in version control
- SHOULD explicitly provide out of the box formatting configuration
- CAN include EditorConfig file for consistent formatting across IDEs
- SHOULD define project metadata (name, version, description, license) in manifest file

### Dependencies

- MUST document all system-level dependencies (runtime versions, databases, tools)
- MUST specify minimum required versions for critical dependencies
- SHOULD minimize initial dependencies to reduce complexity
- SHOULD prefer stable, well-maintained dependencies over bleeding-edge alternatives
- MAY include dependency vulnerability scanning from project start

### Configuration Management

- MUST separate configuration from code
- MUST provide example configuration files (.env.example, config.example.yml)
- SHOULD document all required configuration variables with descriptions
- MAY provide a JSON Schema definition of the configurations files
- MUST NOT commit secrets or credentials to version control
- SHOULD use environment variables for environment-specific configuration

### Initial Documentation

- MUST include setup instructions that work on a fresh environment
- MUST document how to run the project locally
- SHOULD include architecture decision record (ADR) for initial tech stack choices
- SHOULD document known limitations or future considerations
- CAN include troubleshooting section for common setup issues
