# Database Design

## Core Principles

- Design for data integrity first, optimize for performance second
- Choose the right database type for the access pattern
- Plan for schema evolution and backward compatibility

## Rules

### Database Selection

- MUST choose database based on data model and access patterns
- SHOULD evaluate operational complexity and team expertise
- SHOULD consider backup, recovery, and scaling capabilities
- MAY use polyglot persistence when different data models have different needs
- CAN use specialized databases for specific use cases (time-series, graph, search)

### Schema Design

- MUST normalize data to eliminate redundancy and maintain integrity
- MUST define uuid as primary keys for all tables
- MUST use foreign keys to enforce referential integrity
- SHOULD denormalize strategically for performance when justified
- SHOULD use appropriate data types for columns
- SHOULD define NOT NULL constraints where data is required

### Naming Conventions

- MUST use consistent naming conventions across all database objects
- MUST use descriptive and semantic names for tables and columns
- SHOULD use snake_case or camelCase consistently
- SHOULD name foreign keys descriptively (fk_table1_table2)

### Indexes

- MUST index all foreign key columns
- MUST index columns frequently used in WHERE, JOIN, ORDER BY clauses
- MUST monitor index usage and remove unused indexes
- SHOULD consider index selectivity and cardinality
- MAY use partial indexes for frequently filtered subsets

### Schema Migrations

- MUST use migration tool for all schema changes
- MUST version and track all migrations
- MUST test migrations on production-like data volumes
- MUST make migrations reversible with down migrations
- SHOULD write idempotent migrations when possible
- SHOULD avoid long-running migrations in production
- MAY implement large data migrations as separate background processes

### Data Integrity

- MUST enforce data constraints at database level (CHECK, UNIQUE, NOT NULL)
- MUST use transactions for multi-step operations
- MUST define cascade rules for foreign keys (CASCADE, SET NULL, RESTRICT)
- SHOULD use database triggers sparingly and document their behavior

### Performance Optimization

- MUST analyze query execution plans for slow queries
- SHOULD implement connection pooling
- SHOULD use read replicas for read-heavy workloads
- SHOULD implement query result caching strategically
- SHOULD partition large tables when appropriate
- MAY use database views for complex frequently-used queries

### Security

- MUST use principle of least privilege for database access
- MUST encrypt sensitive data at rest
- MUST use SSL/TLS for database connections
- MUST NOT store passwords in plain text
- SHOULD use separate database users for different services
- SHOULD implement row-level security when multi-tenancy is required
- SHOULD audit access to sensitive tables

### Backup and Recovery

- MUST implement automated backup strategy
- MUST define recovery time objective (RTO) and recovery point objective (RPO)
- SHOULD store backups in separate physical location
- SHOULD encrypt backups

### Documentation

- MUST document schema design decisions and entity relationships
- MUST maintain entity-relationship diagrams (ERD)
- SHOULD document all stored procedures and triggers
- SHOULD maintain data dictionary with column descriptions

### NoSQL Considerations

- MUST design data model for access patterns, not normalized structure
- MUST consider eventual consistency implications
- SHOULD implement application-level data validation
- SHOULD plan for schema-less flexibility vs consistency trade-offs
- SHOULD design partition keys for even data distribution
- MAY implement caching layer for frequently accessed data
