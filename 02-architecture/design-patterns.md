# Design Patterns

## Core Principles

- Use patterns to solve common problems consistently
- Prefer simple solutions over complex patterns
- Apply patterns when benefits outweigh added complexity

## Rules

### Pattern Selection

- MUST understand problem domain before selecting pattern
- MUST NOT apply patterns dogmatically without clear benefit
- SHOULD prefer established patterns over custom solutions
- SHOULD document pattern usage and rationale
- SHOULD consider team familiarity with selected patterns
- MAY adapt patterns to fit specific context

### Architectural Patterns

- MUST define clear architectural pattern for project (layered, hexagonal, microservices, etc.)
- MUST maintain consistency with chosen architectural pattern
- SHOULD use dependency injection for loose coupling
- SHOULD separate concerns across architectural boundaries
- SHOULD define clear data flow through architecture layers
- CAN mix patterns when different subsystems have different needs

### Design Principles

- MUST follow SOLID principles in object-oriented code
- MUST separate business logic from infrastructure concerns
- SHOULD apply principle of least knowledge (Law of Demeter)
- SHOULD favor composition over inheritance
- SHOULD design for testability from the start
- SHOULD minimize global state and side effects

### Domain-Driven Design

- MUST define clear bounded contexts for complex domains
- MUST use ubiquitous language consistently within context
- SHOULD separate domain logic from application services
- SHOULD model aggregates with clear consistency boundaries

### Service Boundaries

- MUST define clear service responsibilities and boundaries
- MUST minimize inter-service coupling
- SHOULD use asynchronous messaging for eventual consistency
- SHOULD implement anti-corruption layers at service boundaries
- SHOULD design services around business capabilities

### Integration Patterns

- MUST define explicit integration contracts
- MUST handle partial failures in distributed systems
- SHOULD use circuit breaker pattern for external service calls
- SHOULD implement retry with exponential backoff
- SHOULD use idempotent operations for retryable requests
- SHOULD implement timeout and deadline propagation

### Data Patterns

- MUST separate read and write models when access patterns differ significantly
- SHOULD use repository pattern to abstract data access
- MAY implement unit of work pattern for transaction management
- MAY use materialized views for complex query optimization

### Resilience Patterns

- MUST implement health checks and readiness probes
- SHOULD use bulkhead pattern to isolate failures
- SHOULD implement graceful degradation for non-critical features

### Anti-Patterns

- MUST NOT create God objects or classes
- MUST NOT tightly couple business logic to framework
- MUST NOT use magic numbers or strings
- SHOULD NOT implement premature optimization
- SHOULD NOT over-abstract or over-engineer
- SHOULD NOT violate pattern intent when applying patterns
