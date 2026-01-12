# Coding Standards

## Core Principles

- Write code for readability and maintainability first
- Follow language idioms and community conventions
- Consistency across the codebase is more valuable than personal preference

## Rules

### General Style

- MUST follow language-specific style guide (google-java-format, airbnb prettier, etc.)
- MUST use consistent formatting automatically enforced by tools (Prettier, etc.)
- MUST configure linters and fix violations before committing

### Naming Conventions

- MUST use descriptive, meaningful names for variables, functions, and classes
- MUST follow language conventions (camelCase, snake_case, PascalCase)
- MUST use verbs for function names (getUserById, calculateTotal, isValid)
- MUST use nouns for class and variable names (UserService, orderTotal, isEnabled)
- SHOULD use intention-revealing names that explain purpose
- SHOULD avoid abbreviations unless universally understood
- SHOULD NOT use single-letter variables except in short loops or lambda functions

### Functions and Methods

- MUST keep functions focused on single responsibility
- SHOULD write pure functions without side effects when possible
- SHOULD place functions at consistent levels of abstraction
- SHOULD return early to avoid deep nesting
- MAY extract complex conditionals into well-named functions

### Comments and Documentation

- MUST document public APIs, interfaces, and complex algorithms
- MUST keep comments synchronized with code changes
- SHOULD explain "why" not "what" in comments
- SHOULD NOT comment obvious code
- SHOULD remove commented-out code before committing
- MAY use TODO comments with issue tracker reference

### Error Handling

- MUST handle errors explicitly, never silently ignore them
- MUST use exceptions for exceptional cases, not control flow
- MUST provide meaningful error messages with context
- SHOULD catch specific exceptions, not generic catch-all
- SHOULD log errors with sufficient context for debugging
- MAY define custom exception types for domain-specific errors

### Code Structure

- MUST separate concerns into appropriate layers
- MUST avoid code duplication (DRY principle)
- SHOULD extract magic numbers and strings to constants
- SHOULD use early returns to reduce nesting
- SHOULD keep classes focused and cohesive
- MAY use design patterns when they clarify intent

### Variables and Constants

- MUST declare variables in smallest possible scope
- MUST initialize variables at declaration when possible
- MUST use const/final for values that don't change
- SHOULD use meaningful names even for temporary variables
- SHOULD minimize mutable state
- SHOULD group related variable declarations
- MAY use destructuring for clearer code

### Dependencies

- MUST minimize dependencies between modules
- MUST depend on abstractions, not concrete implementations
- SHOULD use dependency injection for testability
- SHOULD avoid circular dependencies
- SHOULD prefer composition over inheritance
- MAY use facade pattern to simplify complex subsystems

### Performance Considerations

- MUST NOT optimize prematurely without profiling
- SHOULD be aware of time complexity for algorithms
- SHOULD avoid unnecessary object creation in hot paths
- SHOULD use appropriate data structures for access patterns
- MAY implement caching for expensive operations with proven need

### Language-Specific Rules

- MUST follow language-specific best practices and idioms
- MUST use language features appropriately (async/await, generics, etc.)
- SHOULD leverage standard library before external dependencies
- SHOULD use type systems effectively (TypeScript, type hints, etc.)
- SHOULD handle null/undefined/nil safely
- MAY use functional programming concepts when they improve clarity

### Security

- MUST validate and sanitize all user input
- MUST NOT store sensitive data in code or logs
- MUST use parameterized queries to prevent SQL injection
- MUST encode output to prevent XSS attacks
- SHOULD use secure random generators for cryptographic operations
- SHOULD follow principle of least privilege
