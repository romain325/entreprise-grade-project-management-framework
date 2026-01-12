# API Standards

## Core Principles

- Design APIs for consumers, not for convenience of implementation
- Maintain backward compatibility unless breaking changes are justified
- Provide clear, consistent interfaces across all APIs

## Rules

### API Design Philosophy

- MUST design APIs contract-first before implementation
- MUST use RESTful principles for HTTP APIs or follow gRPC/GraphQL conventions
- MUST version APIs from initial release
- SHOULD design for extensibility and future evolution
- SHOULD follow industry standards and conventions
- CAN use different API styles for different use cases

### RESTful API Design

- MUST use appropriate HTTP methods (GET, POST, PUT, PATCH, DELETE)
- MUST use noun-based resource URLs, not verbs
- MUST return appropriate HTTP status codes
- SHOULD use plural nouns for collection endpoints
- CAN implement HATEOAS for navigable APIs when beneficial
- SHOULD use sub-resources for nested relationships

### API Versioning

- MUST include version in API path or header
- MUST maintain backward compatibility within major version
- MUST document breaking changes and migration path
- SHOULD support at least N-1 version in production
- SHOULD provide deprecation notices before removal

### Request and Response Format

- MUST use JSON as default format unless specific requirements dictate otherwise
- MUST validate all input data
- MUST return consistent error response format (RFC9457)
- SHOULD use camelCase or snake_case consistently across all APIs
- SHOULD include metadata in responses (pagination, timestamps)

### Authentication and Authorization

- MUST authenticate all non-public API endpoints
- MUST use HTTPS for all production API traffic
- MUST implement authorization checks for resource access
- SHOULD use token-based authentication (JWT, OAuth2)
- SHOULD log authentication and authorization failures
- SHOULD log usage rates

### Error Handling

- MUST return meaningful error messages
- MUST include error codes for programmatic error handling
- MUST NOT expose internal implementation details in errors
- SHOULD use standard HTTP status codes correctly
- SHOULD include Correlation ID in error responses for traceability
- SHOULD provide validation errors with field-level details

### Documentation

- MUST provide OpenAPI/Swagger specification for REST APIs
- MUST document all endpoints, parameters, and responses
- MUST include authentication requirements in documentation
- MUST provide example requests and responses
- SHOULD generate documentation from code/specs automatically

### Pagination and Filtering

- MUST implement pagination for collection endpoints
- MUST document pagination parameters and defaults
- MAY use cursor-based pagination for large datasets
- SHOULD support standard filtering and sorting parameters
- SHOULD return total count when feasible
- MAY implement field selection to reduce response size

### Performance

- MUST implement caching headers appropriately
- MUST optimize response payload size
- SHOULD support compression (gzip, brotli)
- SHOULD implement conditional requests (ETags, Last-Modified)
- SHOULD use async processing for long-running operations (Job pattern)
- CAN implement GraphQL for flexible client-driven queries

### API Evolution

> On tagged/deployed contract only

- MUST add new fields as optional, not required
- MUST NOT remove or rename existing fields without deprecation
- MUST NOT change field types or semantics
- SHOULD add new endpoints rather than modifying existing behavior
- SHOULD provide API changelog with each release
- CAN sunset deprecated APIs with sufficient notice period

### Testing

- MUST include API contract tests/lints
- MUST test error scenarios and edge cases
- SHOULD maintain API integration test suite
- SHOULD test backward compatibility with previous versions
