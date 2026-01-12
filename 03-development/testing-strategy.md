# Testing Strategy

## Core Principles

- Write tests as you code, not after
- Focus on behavior testing over implementation testing
- Maintain fast, reliable test suite

## Rules

### Testing Pyramid

- MUST write unit tests for complex business logic and utilities
- MUST write integration tests for component interactions
- MUST write end-to-end tests for critical user journeys

### Test Coverage

- MUST test all critical business logic
- SHOULD NOT chase 100% coverage at expense of test quality
- SHOULD focus coverage on complexity, not lines of code
- SHOULD exclude generated code from coverage metrics
- MAY have lower coverage for UI components focusing on behavior

### Unit Testing

- MUST test functions and methods in isolation
- MUST use mocks and stubs for external dependencies
- MUST test edge cases and error conditions
- MUST keep tests independent and atomic
- SHOULD test one thing per test
- SHOULD use descriptive test names that explain behavior
- SHOULD keep test setup minimal and clear

### Integration Testing

- MUST test interactions between components/modules
- MUST test database interactions with real database
- MUST test API contracts between services
- SHOULD use test containers or in-memory databases
- SHOULD isolate tests from external services when possible
- SHOULD test failure scenarios and error propagation
- MAY use contract testing for service boundaries

### End-to-End Testing

- MUST test critical user workflows
- MUST test cross-functional requirements
- SHOULD run e2e tests in CI/CD pipeline
- SHOULD keep e2e tests maintainable and stable
- SHOULD use realistic test data
- SHOULD minimize flaky tests
- MAY use visual regression testing for UI

### Test Organization

- MUST co-locate tests with source code or use parallel structure
- MUST name test files consistently (.test.js, .spec.ts)
- SHOULD group related tests using describe/context blocks
- SHOULD organize tests by behavior, not implementation
- MAY use test factories or builders for complex objects

### Test Naming

- MUST use descriptive test names explaining behavior
- SHOULD follow "should [expected behavior] when [condition]" pattern
- SHOULD make test failures self-explanatory
- SHOULD avoid technical jargon in test names
- CAN use BDD-style naming (Given/When/Then)

### Test Data

- MUST use realistic test data
- MUST clean up test data after tests
- SHOULD use data builders or factories
- SHOULD avoid hardcoded test data when possible
- SHOULD seed databases with consistent test data
- MAY use anonymized production data for testing

### Mocking and Stubbing

- MUST mock external services and APIs
- MUST mock slow operations (file I/O, network calls)
- SHOULD prefer real implementations over mocks when fast
- SHOULD verify mock interactions for behavior testing
- SHOULD avoid over-mocking that hides bugs

### Test Performance

- MUST keep unit tests fast (< 1 second per test)
- MUST run tests in parallel when possible
- SHOULD optimize slow tests
- SHOULD separate slow tests into different suite

### Continuous Integration

- MUST run all tests on CI for every commit
- MUST block merges if tests fail
- MUST run tests in production-like environment
- SHOULD run tests on multiple platforms/browsers
- SHOULD report test failures quickly
- SHOULD track test execution time

### Test Maintenance

- MUST update tests when requirements change
- MUST remove obsolete tests
- SHOULD refactor tests alongside production code
- SHOULD keep test code quality as high as production code
- SHOULD regularly review and improve test suite

### Regression Testing

- MUST add tests for every bug fix
- MUST test previously-broken scenarios
- SHOULD automate regression tests

### Performance Testing

- SHOULD establish performance baselines
- SHOULD test performance of critical paths
- SHOULD run load tests before major releases

### Security Testing

- MUST test authentication and authorization
- MUST test input validation
- SHOULD test for common vulnerabilities (OWASP Top 10)
- MAY use automated security scanning tools
