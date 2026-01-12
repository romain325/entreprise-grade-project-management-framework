# Performance & Scalability

## Core Principles

- Design for scalability from the start
- Measure before optimizing
- Scale horizontally when possible

## Rules

### Performance Requirements

- MUST define performance requirements early
- MUST set response time targets
- SHOULD define acceptable latency percentiles (p50, p95, p99)

### Performance Testing

- MUST test with realistic data volumes
- MUST test under expected load
- MUST test performance before releases
- MAY use chaos engineering for resilience testing

### Profiling and Monitoring

- MUST profile performance bottlenecks
- MUST track key performance indicators
- SHOULD profile in production-like environments
- SHOULD identify slow database queries
- SHOULD monitor third-party service latency

### Database Performance

- MUST optimize slow queries
- MUST use appropriate indexes
- MUST implement connection pooling
- MUST monitor query performance
- SHOULD use query result caching
- SHOULD partition large tables

### Caching Strategy

- MUST cache expensive operations
- MUST define cache invalidation strategy
- MUST set appropriate TTLs
- SHOULD use multiple cache layers (client, CDN, application, database)
- SHOULD cache at appropriate granularity
- SHOULD monitor cache hit rates

### API Performance

- MUST optimize API response times
- MUST implement pagination for collections
- MUST use compression for responses
- SHOULD implement field selection/sparse fieldsets
- SHOULD use ETags for conditional requests
- SHOULD implement rate limiting
- SHOULD batch requests when possible
- MAY use GraphQL for flexible querying

### Frontend Performance

- MUST minimize bundle sizes
- MUST optimize images and assets
- MUST implement lazy loading
- MUST use CDN for static assets
- SHOULD implement code splitting
- SHOULD use browser caching effectively

### Horizontal Scalability

- MUST design stateless applications
- MUST use load balancing
- MUST handle distributed sessions
- SHOULD use container orchestration
- SHOULD partition data appropriately

### Vertical Scalability

- SHOULD understand vertical scaling limits
- SHOULD profile resource usage
- SHOULD optimize memory usage
- SHOULD optimize CPU usage
- MAY use vertical scaling as temporary solution

### Async Processing

- MUST use async processing for long-running operations
- MUST implement background job processing
- MUST use message queues for decoupling
- SHOULD implement job retry logic
- SHOULD implement circuit breakers
- SHOULD handle job failures gracefully

### Content Delivery

- MUST use CDN for static content
- MUST implement asset versioning
- MUST compress content (gzip, brotli)
- SHOULD use HTTP/2 or HTTP/3
- SHOULD implement image optimization
- SHOULD use responsive images
- SHOULD implement lazy loading for media

### Database Scaling

- MUST implement database connection pooling
- MUST monitor database performance
- SHOULD implement read replicas
- SHOULD consider database sharding for large datasets
- SHOULD use database caching layers
- SHOULD optimize schema design for scalability
- MAY use NoSQL for specific use cases

### Rate Limiting and Throttling

- MUST implement rate limiting for APIs
- MUST protect against abuse and DoS
- MUST communicate rate limits to clients
- SHOULD use adaptive rate limiting
- SHOULD implement different limits per tier/user
- SHOULD provide rate limit information in headers
- SHOULD implement retry-after headers

### Connection Management

- MUST use connection pooling
- MUST implement connection timeouts
- MUST handle connection failures
- SHOULD reuse connections
- SHOULD implement connection limits
- SHOULD monitor connection metrics
- SHOULD implement graceful connection shutdown

### Data Transfer Optimization

- MUST minimize data transfer
- MUST use pagination for large datasets
- MUST compress responses
- SHOULD implement delta/incremental updates
- SHOULD use binary protocols when appropriate
- SHOULD batch requests
- SHOULD implement streaming for large data

### Performance Regression Prevention

- MUST track performance metrics over time
- MUST detect performance regressions in CI/CD
- MUST include performance tests in PR checks
- SHOULD compare performance against baseline
- SHOULD alert on significant regressions
- SHOULD review performance in code reviews

### Documentation

- MUST document performance characteristics
- MUST document scaling procedures
- SHOULD document performance optimizations
- SHOULD document performance troubleshooting guides
- SHOULD share performance best practices
