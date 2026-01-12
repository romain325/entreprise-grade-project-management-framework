# Code Organization

## Core Principles
- Organize code by feature or domain, not by technical layer
- Co-locate related code to minimize navigation overhead
- Structure reflects architecture and business domains

## Rules

### Project Structure
- MUST organize code into clear, logical directories
- MUST separate source code, tests, and configuration
- SHOULD organize by feature/domain rather than technical layer (controllers, services, models)
- SHOULD keep related files close together
- SHOULD limit directory nesting depth to 4-5 levels
- MAY use monorepo structure for related projects

### Module Organization
- MUST define clear module boundaries and responsibilities
- MUST minimize dependencies between modules
- MUST export public APIs explicitly, keep internals private
- SHOULD organize modules around business capabilities
- SHOULD use barrel exports/index files for clean public interfaces
- SHOULD document module dependencies and relationships

### File Naming
- MUST use consistent file naming conventions
- MUST use descriptive names that reflect file purpose
- SHOULD use kebab-case or camelCase consistently
- SHOULD include type suffix for clarity (UserService.ts, user.controller.js)
- SHOULD name test files matching source files (user.test.js, UserService.spec.ts)
- MAY use prefixes for special file types (__tests__, .spec, .test)

### File Size
- MUST keep files focused and cohesive
- SHOULD limit file size to 300-400 lines when possible
- SHOULD split large files into smaller, focused modules
- MAY exceed limits for generated code or configuration files

### Layer Organization
- MUST separate concerns into appropriate layers (presentation, business, data)
- MUST define clear boundaries between layers
- MUST ensure dependencies flow in one direction (dependency inversion)
- SHOULD use interfaces/contracts between layers
- SHOULD keep business logic independent of frameworks
- MAY use hexagonal or clean architecture patterns

### Shared Code
- MUST place truly shared code in common/shared directory
- MUST avoid creating premature shared abstractions
- SHOULD prefer duplication over wrong abstraction
- SHOULD extract shared code only after 3+ uses (rule of three)
- SHOULD version shared libraries independently
- MAY use workspaces or packages for shared code in monorepos

### Configuration
- MUST separate configuration from code
- MUST keep configuration files at project root or config directory
- SHOULD group related configuration files
- SHOULD use environment-specific configuration files
- SHOULD validate configuration at startup
- MAY use configuration schema definitions

### Assets and Resources
- MUST organize static assets logically (images, styles, fonts)
- SHOULD co-locate component-specific assets with components
- SHOULD use asset directories for shared resources
- SHOULD optimize asset sizes for production
- MAY use CDN for static assets in production

### Test Organization
- MUST mirror source directory structure in test directories
- MUST co-locate unit tests with source code or in parallel structure
- SHOULD separate unit, integration, and e2e tests into different directories
- SHOULD name test files clearly to indicate test type
- SHOULD organize test fixtures and mocks separately
- MAY use __tests__ directory or .test/.spec suffix

### Documentation Location
- MUST include README in project root
- SHOULD place API documentation with source code
- SHOULD include README files in complex subdirectories
- SHOULD keep architecture diagrams in docs directory
- SHOULD document module purpose in module-level comments
- MAY use docs/ directory for comprehensive documentation

### Build and Tooling
- MUST keep build configuration at project root
- MUST organize build outputs in dedicated directory (dist, build, out)
- SHOULD use .gitignore to exclude generated files
- SHOULD document build process in README
- MAY organize build scripts in scripts/ directory

### Package Structure (Language Specific)
- MUST follow language package conventions (Maven, npm, Go modules)
- MUST use semantic versioning for packages
- SHOULD keep package.json/pom.xml/go.mod at appropriate level
- SHOULD define package metadata completely
- SHOULD minimize package dependencies
