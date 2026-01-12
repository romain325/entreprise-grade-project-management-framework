# Documentation Standards

## Core Principles

- Documentation is code and should be treated as such
- Write for your audience, not yourself
- Keep documentation close to what it documents

## Rules

### README Files

- MUST include README.md in project root
- MUST include project purpose and overview
- MUST include setup/installation instructions
- MUST document how to run the project
- MUST include link to fine documentation
- SHOULD include prerequisites and dependencies
- SHOULD include usage examples

### Code Documentation

- MUST document complex algorithms and business logic
- MUST use docstrings/JSDoc for public functions and classes
- MUST explain "why" not "what" in comments
- SHOULD document non-obvious code decisions
- SHOULD document edge cases and assumptions
- SHOULD NOT over-comment obvious code
- SHOULD keep comments updated with code changes
- MAY use inline TODOs with issue references

### Architecture Documentation

- MUST document high-level system architecture
- MUST document major architectural decisions (ADRs)
- MUST include architecture diagrams
- MUST document integration points
- SHOULD use C4 model or similar framework
- SHOULD document data flows
- SHOULD document security architecture
- SHOULD update architecture docs with changes

### Runbooks and Procedures

- MUST create runbooks for operational procedures
- MUST document deployment procedures
- MUST document incident response procedures
- MUST document rollback procedures
- SHOULD include troubleshooting guides
- SHOULD document monitoring and alerting
- SHOULD test procedures regularly

### Decision Records (ADRs)

- MUST document significant architectural decisions
- MUST include context, decision, and consequences
- MUST never delete or modify existing ADRs
- MUST store ADRs in version control
- SHOULD use consistent ADR template

### Onboarding Documentation

- MUST provide new team member onboarding guide
- MUST include development environment setup
- SHOULD include glossary of terms
- SHOULD include common troubleshooting
- SHOULD regularly update based on feedback

### User Documentation

- MUST provide user-facing documentation
- MUST include getting started guide
- MUST document all features
- MUST include troubleshooting section
- SHOULD use screenshots and videos
- SHOULD provide searchable documentation
- SHOULD organize by user journey
- SHOULD gather user feedback on docs

### Change Documentation

- MUST document breaking changes
- MUST provide migration guides
- MUST maintain changelog (CHANGELOG.md)
- SHOULD document deprecations
- SHOULD link to relevant issues/PRs
- SHOULD document upgrade procedures

### Database Documentation

- MUST document database schema
- MUST include entity relationship diagrams
- MUST document migration strategy
- SHOULD explain design decisions

### Configuration Documentation

- MUST document all configuration options
- MUST include example configurations
- MUST document environment variables
- MUST document default values
- SHOULD explain when to change settings
- MAY use Json Schema

### Testing Documentation

- MUST document testing strategy
- MUST document how to run tests
- SHOULD document test data setup
- SHOULD document how to write tests
- MAY include testing checklists

### Documentation Structure

- MUST organize documentation logically
- MUST use consistent formatting
- MUST include table of contents for long documents
- SHOULD use headings hierarchically
- SHOULD use markdown or similar lightweight format
- SHOULD link related documentation
- SHOULD include navigation aids

### Documentation Maintenance

- MUST review documentation with code changes
- MUST update docs as part of feature development
- MUST NOT merge PRs with outdated documentation
- SHOULD schedule regular documentation reviews
- SHOULD track documentation debt
- SHOULD archive obsolete documentation

### Documentation Location

- MUST place documentation close to code when possible
- SHOULD use docs/ directory for comprehensive docs
- SHOULD use inline comments for implementation details
- SHOULD use README files in subdirectories
- MAY use wiki for collaborative documentation

### Writing Style

- MUST use clear, concise language
- MUST avoid jargon without explanation
- MUST use active voice
- MUSE use english
- MUST define acronyms on first use
- SHOULD use diagrams for complex concepts

### Diagrams and Visuals

- SHOULD use diagrams to explain complex concepts
- SHOULD use architecture diagrams
- SHOULD use sequence diagrams for workflows
- SHOULD store diagrams as code when possible
- SHOULD keep diagrams up-to-date
- SHOULD use consistent diagramming notation
- MAY use screenshots for UI documentation

### Templates

- SHOULD provide documentation templates
- SHOULD use consistent structure across docs
- SHOULD include required sections in templates
- SHOULD make templates easily accessible
- MAY customize templates by document type

### Accessibility

- MUST make documentation accessible
- SHOULD provide alternative text for images
- SHOULD use semantic markdown
- SHOULD ensure readable contrast
- SHOULD support screen readers
