# Technical Debt

## Core Principles

- Recognize technical debt is sometimes necessary and strategic
- Make debt explicit and visible to stakeholders
- Regularly service debt to prevent compounding interest

## Rules

### Identifying Technical Debt

- MUST recognize shortcuts taken for speed
- MUST identify outdated dependencies or frameworks
- MUST note areas with poor test coverage
- SHOULD document coupling and design compromises
- SHOULD identify code smells and violations of principles
- SHOULD track deprecated technology usage

### Documenting Debt

- MUST document intentional technical debt with rationale
- MUST create tracking items for significant debt
- MUST estimate impact and cost of debt
- SHOULD use TODO/FIXME comments with ticket references
- SHOULD categorize debt by type (design, testing, documentation, etc.)
- SHOULD include repayment strategy

### Debt Classification

- MUST distinguish between deliberate and accidental debt
- MUST assess severity and urgency of debt
- SHOULD classify as critical, high, medium, or low priority
- SHOULD consider blast radius of debt
- SHOULD evaluate cost of delay

### Taking On Debt

- MUST justify reasons for accruing technical debt
- MUST get approval from tech lead for significant debt
- MUST document trade-offs explicitly
- MUST create follow-up tasks immediately
- SHOULD avoid debt in critical systems
- SHOULD set deadline for debt repayment
- MAY use feature flags to isolate debt

### Debt Tracking

- MUST maintain visible technical debt backlog
- MUST include debt items in sprint planning
- MUST link code comments to tracking items
- SHOULD review debt register regularly
- SHOULD measure debt impact on velocity

### Preventing Debt

- MUST maintain quality gates
- MUST refactor while code is fresh
- SHOULD allocate time for quality improvements
- SHOULD address root causes, not symptoms

### Paying Down Debt

- MUST allocate time for debt repayment (10-20% of capacity)
- MUST prioritize high-impact, high-visibility debt
- SHOULD address debt when working in that area
- SHOULD pay down oldest debt first when severity is equal
- SHOULD celebrate debt reduction as feature work

### Refactoring Strategy

- MUST have tests before refactoring
- MUST make small, incremental changes
- MUST verify behavior doesn't change
- SHOULD refactor in separate commits from feature work
- MAY use strangler pattern for large refactorings

### Test Debt

- MUST add tests when fixing bugs in untested code
- MUST improve test coverage when modifying code
- SHOULD write tests for critical paths without coverage
- SHOULD remove obsolete tests

### Documentation Debt

- MUST update documentation when changing behavior
- MUST document complex or non-obvious code
- SHOULD maintain README and setup guides
- SHOULD update API documentation
- SHOULD document architectural decisions
- MAY prioritize documentation for public APIs

### Design Debt

- MUST address design violations that cause frequent bugs
- MUST refactor when adding third similar implementation
- SHOULD improve abstractions when patterns emerge
- SHOULD separate concerns when coupling causes issues
- SHOULD apply design patterns appropriately

### Communication

- MUST explain business impact of technical debt
- SHOULD share debt repayment progress
- SHOULD discuss debt in retrospectives
- MAY create visualizations of debt trends
