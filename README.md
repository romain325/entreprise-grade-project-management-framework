# Project Management Framework

A comprehensive set of technical and non-technical rules for project initialization, development, and delivery.
Designed to provide structure without too much bureaucracy.

## Purpose

This framework provides clear, actionable rules using standard verbs (MUST, SHOULD, MAY, CAN, NEED)

## Navigation

### 01. Initialization

Project setup and environment configuration

- [Project Setup](01-initialization/project-setup.md) - Scaffolding, structure, initial setup
- [Repository Setup](01-initialization/repository-setup.md) - Git initialization, naming conventions
- [Environment Setup](01-initialization/environment-setup.md) - Local, dev, staging, prod environments

### 02. Architecture

Technical design and system architecture

- [Architecture Decisions](02-architecture/architecture-decisions.md) - ADRs, system design documentation
- [Technology Selection](02-architecture/technology-selection.md) - Stack selection criteria
- [Design Patterns](02-architecture/design-patterns.md) - Patterns, principles, service boundaries
- [API Standards](02-architecture/api-standards.md) - API design conventions
- [Database Design](02-architecture/database-design.md) - Schema management, migration strategies

### 03. Development

Coding practices and version control

- [Coding Standards](03-development/coding-standards.md) - Style guides, naming, error handling
- [Version Control](03-development/version-control.md) - Git branching, commit conventions
- [Pull Request Process](03-development/pull-request-process.md) - PR templates, review guidelines
- [Testing Strategy](03-development/testing-strategy.md) - Testing pyramid, coverage, approaches

### 04. Quality

Code quality and technical debt management

- [Quality Gates](04-quality/quality-gates.md) - Definition of Done, acceptance criteria
- [Technical Debt](04-quality/technical-debt.md) - Debt tracking, refactoring guidelines

### 05. Deployment

CI/CD and release management

- [CI/CD Pipeline](05-deployment/ci-cd-pipeline.md) - Build pipeline, automated testing
- [Release Management](05-deployment/release-management.md) - Release checklist, changelog

### 06. Operations

Monitoring, security, and incident management

- [Monitoring & Observability](06-operations/monitoring-observability.md) - Logging, metrics, alerting
- [Performance & Scalability](06-operations/performance-scalability.md) - Performance budgets, optimization

### 07. Collaboration

Team processes and documentation

- [Documentation Standards](07-collaboration/documentation-standards.md) - README, API docs, runbooks
- [Team Collaboration](07-collaboration/team-collaboration.md) - Communication, meetings, onboarding
- [Dependency Management](07-collaboration/dependency-management.md) - Evaluation, updates, licenses

## Rule Conventions

- **MUST** - Required, non-negotiable
- **SHOULD** - Strongly recommended, exceptions need justification
- **MAY** - Optional, use when beneficial
- **CAN** - Permitted but not required
- **NEED** - Prerequisite condition

## Usage

Start with the initialization section for new projects, then reference specific areas as needed. Rules are designed to be pragmatic and focused on impact.
