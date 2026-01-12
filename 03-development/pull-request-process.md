# Pull Request Process

## Core Principles

- Pull requests are conversations, not just code submissions
- Small, focused PRs get reviewed faster and more thoroughly
- Clear description reduces review time and back-and-forth

## Rules

### PR Creation

- MUST ensure all tests pass before creating PR
- MUST provide clear title describing the change
- MUST include description explaining what, why, and how
- MUST link to related issues or tickets
- SHOULD keep PRs small and focused on single concern
- SHOULD include screenshots for UI changes
- SHOULD self-review code before requesting review

### PR Description

- MUST describe what was changed and why
- SHOULD include testing instructions
- SHOULD list any breaking changes
- SHOULD note any follow-up work needed

### PR Size

- SHOULD limit PR to 200-400 lines of code changes
- SHOULD split large changes into multiple PRs when possible
- SHOULD use feature flags for incomplete features in production
- MAY exceed size limits for generated code or migrations
- CAN use stacked PRs for complex multi-step features

### Before Requesting Review

- MUST run all tests locally
- MUST verify build succeeds
- MUST ensure code follows style guide
- MUST remove debugging code and console logs
- SHOULD rebase on latest base branch
- SHOULD clean up commit history
- SHOULD add or update tests for changes

### Requesting Review

- MUST assign at least one reviewer for non-trivial changes
- SHOULD notify reviewers through appropriate channels
- SHOULD provide context if changes are complex
- SHOULD indicate urgency if time-sensitive
- MAY request specific focus areas from reviewers

### Responding to Review Comments

- MUST address all review comments
- MUST respond to each comment (reply or resolve)
- MUST NOT mark conversations as resolved if opened by reviewer
- SHOULD push fixes in new commits for easier review
- SHOULD explain reasoning if disagreeing with feedback
- SHOULD request re-review after addressing comments
- MAY discuss complex feedback synchronously

### Review Requirements

- MUST get at least one approval before merging
- MUST pass all CI checks before merging
- MUST resolve all merge conflicts
- SHOULD wait for all requested reviewers to respond
- SHOULD address or acknowledge all comments

### Draft PRs

- SHOULD use draft PR for early feedback
- SHOULD use draft PR for work-in-progress visibility
- SHOULD mark as ready when review is needed
- SHOULD include "WIP" or draft status in title when not using draft feature
- MAY use draft PRs for CI pipeline testing

### Automated Checks

- MUST include linting and formatting checks
- MUST include unit test execution
- SHOULD include code coverage checks
- SHOULD include build verification
- MAY include integration test execution

### Merge Strategies

- MUST use consistent merge strategy (merge, squash, rebase)
- SHOULD squash commits for clean history on main branch
- SHOULD use merge commits for feature branches to preserve context
- SHOULD NOT merge if CI is failing
- SHOULD delete branch after merging

### PR Labels and Metadata

- SHOULD use labels to categorize PRs (bug, feature, documentation)
- SHOULD update PR status (blocked, needs review, approved)

### Time Expectations

- SHOULD review PRs within 24-48 hours
- SHOULD respond to review comments within 24 hours
- SHOULD merge promptly after approval
- MAY ping reviewers if blocked

### Post-Merge

- MUST monitor deployment after merging
- MUST be available to fix issues introduced by PR
- SHOULD update related documentation
- SHOULD close related issues
- MAY create follow-up issues for future work
