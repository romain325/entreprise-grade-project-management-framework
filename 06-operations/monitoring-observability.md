# Monitoring & Observability

## Core Principles

- Monitor what matters to users and business
- Make systems observable to understand behavior
- Alert on symptoms, not causes

## Rules

### Metrics

- MUST track key business metrics
- MUST track system health metrics (CPU, memory, disk, network)
- MUST track application performance metrics (response time, throughput, errors)
- SHOULD use consistent metric naming conventions
- SHOULD aggregate metrics at multiple levels (instance, service, system)
- SHOULD retain metrics for sufficient time period (30-90 days minimum)
- MAY use custom metrics for domain-specific monitoring

### Logging

- MUST implement structured logging
- MUST include correlation IDs in logs
- MUST log at appropriate levels (ERROR, WARN, INFO, DEBUG)
- MUST NOT log sensitive data (passwords, tokens, PII)
- SHOULD use consistent log format across services
- SHOULD include contextual information in logs
- SHOULD implement log aggregation
- SHOULD retain logs per compliance requirements

### Health Checks

- MUST implement health check endpoints
- MUST distinguish between liveness and readiness
- MUST check critical dependencies in health checks
- SHOULD implement deep health checks
- SHOULD expose health check metrics
- SHOULD use appropriate timeouts
- MAY implement degraded state responses

### Alerting

- MUST alert on critical issues affecting users
- MUST define clear alert severity levels
- MUST NOT alert on non-actionable conditions
- MUST include context and runbook links in alerts
- SHOULD use alert aggregation to prevent alert fatigue
- SHOULD implement escalation policies
- SHOULD tune alert thresholds to minimize false positives
- SHOULD track alert accuracy and response time

### Service Level Indicators (SLIs)

- MUST define SLIs for critical services
- MUST measure SLIs continuously
- SHOULD focus on user-centric metrics (availability, latency, correctness)
- SHOULD make SLIs visible to stakeholders
- SHOULD review SLIs regularly
- MAY use SLI data for capacity planning

### Service Level Objectives (SLOs)

- MUST define realistic SLOs based on SLIs
- MUST align SLOs with business requirements
- MUST track SLO compliance
- MUST use error budget concept
- SHOULD make SLO status visible
- SHOULD review and adjust SLOs regularly
- SHOULD use SLO violations to prioritize reliability work

### Service Level Agreements (SLAs)

- MUST honor external SLA commitments
- MUST set internal SLOs stricter than external SLAs
- MUST monitor SLA compliance
- SHOULD document SLA terms clearly
- SHOULD communicate SLA violations promptly
- SHOULD track SLA credits and penalties

### Error Tracking

- MUST track error rates and types
- MUST collect error stack traces
- MUST group similar errors
- SHOULD implement error budget tracking
- SHOULD prioritize errors by impact
- SHOULD track error resolution time
- MAY use error tracking service

### Data Retention

- MUST define retention policies for metrics, logs, and traces
- MUST comply with data retention regulations
- SHOULD balance retention with storage costs
- SHOULD archive historical data when needed
- SHOULD implement automated cleanup

### Documentation

- MUST document monitoring architecture
- MUST maintain runbooks for alerts
- SHOULD document metric definitions
