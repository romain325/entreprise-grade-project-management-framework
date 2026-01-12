# Technology Selection

## Core Principles

- Select technologies based on project requirements, not trends
- Prioritize team expertise and maintainability over novelty
- Evaluate total cost of ownership including operational complexity

## Rules

### Selection Criteria

- MUST define clear evaluation criteria before technology assessment
- MUST consider team current expertise and learning curve
- MUST evaluate community support and ecosystem maturity
- MUST assess long-term viability and maintenance commitments
- SHOULD evaluate operational complexity and tooling requirements

### Decision Process

- MUST involve team in technology selection discussions
- MUST create proof-of-concept for unproven technology choices
- MUST document technology selection rationale in ADR
- SHOULD evaluate at least two alternatives with objective comparison
- SHOULD consider migration and exit strategy from selected technology
- MAY conduct spike or time-boxed research for new technologies

### Licensing and Legal

- MUST verify license compatibility with project requirements
- MUST assess intellectual property and patent implications
- MUST consider license compliance and audit requirements
- SHOULD prefer permissive licenses for core dependencies
- SHOULD maintain inventory of all technology licenses
- CAN engage legal review for complex licensing scenarios

### Vendor and Lock-in

- MUST evaluate vendor lock-in risks for proprietary technologies
- MUST consider multi-cloud or vendor-neutral alternatives when possible
- SHOULD prefer open standards over proprietary protocols
- SHOULD evaluate data portability and migration complexity
- SHOULD assess vendor financial stability and acquisition risks
- MAY accept lock-in when benefits significantly outweigh risks

### Security and Compliance

- MUST assess security track record of selected technologies
- MUST verify compliance with organizational security policies
- MUST evaluate vulnerability disclosure and patching processes
- SHOULD prefer technologies with active security maintenance

### Performance and Scale

- MUST validate technology meets performance requirements
- MUST assess scalability characteristics for expected growth
- SHOULD benchmark critical performance paths with realistic workloads
- SHOULD evaluate resource efficiency and operational costs
- SHOULD consider latency, throughput, and concurrency requirements
- MAY prototype with production-like data volumes

### Operational Considerations

- MUST evaluate monitoring and observability capabilities
- MUST assess operational complexity and required expertise
- SHOULD consider deployment and rollback complexity
- SHOULD evaluate backup and disaster recovery capabilities
- SHOULD assess troubleshooting and debugging tooling
- CAN prioritize technologies with managed service options

### Technology Diversity

- SHOULD limit number of different technologies in stack
- SHOULD avoid introducing technology for single use case
- SHOULD prefer consistency across similar problems
- MAY introduce specialized technology for unique requirements
- CAN accept polyglot architectures when domain boundaries justify it
