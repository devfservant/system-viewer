# Contributing to SystemViewer

Thank you for your interest in contributing to SystemViewer.

This document describes the development principles, contribution process and workflows used to build and maintain SystemViewer.

SystemViewer follows a **Specification-Driven Development (SDD)** approach, with AI-assisted development as a first-class part of the engineering workflow.

The objective is to ensure that every implementation is driven by explicit requirements, aligned with the architecture and consistent with the domain model.

## 1. Project Philosophy

SystemViewer development is guided by the following principles:

- **Specification first:** Features must be specified before implementation
- **Architecture consistency:** All contributions must respect the documented architectural principles and decisions
- **Domain integrity:** The domain model is a central asset and must remain consistent across the application
- **Single Source of Truth:** Requirements, specifications and architecture decisions must be maintained in the Git repository
- **Testability:** Every implementation must include appropriate validation and automated tests
- **AI-assisted development:** AI coding agents are encouraged, provided they follow the project's specifications, rules and workflows
- **Continuous integration:** Development follows a Trunk-Based Development approach, keeping the main branch as the central integration point

The repository documentation is the authoritative reference for project requirements and engineering decisions.

## 2. Repository Documentation

Before contributing, familiarize yourself with the following documentation:

| Document | Purpose |
|---|---|
| `README.md` | Project overview and introduction |
| `CONTRIBUTING.md` | Contribution guidelines and development workflow |
| `AGENTS.md` | General instructions for AI coding agents |
| `docs/product/` | Product vision, scope, personas and roadmap |
| `docs/specifications/` | Shared product, functional, domain and technical requirements |
| `docs/architecture/` | Architecture principles, system design and architecture decisions |
| `docs/data-model/` | Conceptual, logical and physical data models |
| `docs/development/` | Technology stack, coding standards and development practices |
| `specs/` | Feature-specific SDD specifications and implementation plans |
| `.agents/` | Repository-specific agent instructions and reusable capabilities |

When documentation conflicts, do not silently choose one interpretation. Identify the conflict and request clarification.

## 3. Development Approach: Specification-Driven Development

SystemViewer uses a hybrid SDD approach.

Specifications are organized by feature, while each feature specification covers its relevant business, functional, domain and technical aspects.

Shared technical requirements and cross-cutting specifications are maintained centrally in `docs/specifications/`.

### 3.1 Feature Development Lifecycle

Every significant feature follows this lifecycle:

1. **Discovery**
   - Understand the business need
   - Identify existing requirements and related features
   - Identify impacted domain entities and architecture components

2. **Specification**
   - Create or update the feature specification
   - Define scope, actors, functional requirements and business rules
   - Define acceptance criteria
   - Identify domain and data constraints
   - Reference shared technical specifications

3. **Review and Approval**
   - Review the specification for completeness and consistency
   - Resolve open questions
   - Obtain approval before implementation

4. **Technical Planning**
   - Define the implementation approach
   - Identify impacted components, APIs and data structures
   - Identify architecture decisions that may need to be documented
   - Break down the implementation into manageable tasks

5. **Implementation**
   - Implement according to the approved specification and plan
   - Follow architecture principles and coding standards
   - Add or update automated tests

6. **Validation**
   - Verify acceptance criteria
   - Execute relevant automated tests
   - Validate compatibility with existing features
   - Update documentation when necessary

7. **Completion**
   - Ensure the implementation and documentation are consistent
   - Update task status
   - Record relevant decisions and known limitations

### 3.2 Feature Specification Structure

Each feature specification should follow a consistent structure.

Typical documents include:

- `spec.md`: Requirements and expected behavior
- `plan.md`: Technical implementation approach
- `tasks.md`: Actionable implementation tasks

Additional supporting documents may be created when justified by the complexity of the feature.

Specifications must reference shared requirements, architecture documents and domain models rather than duplicating their content.

### 3.3 Shared Specifications

Some requirements apply across multiple features and must be maintained centrally.

Examples include:

- API conventions and standards
- Authentication and authorization
- Error handling
- Logging and observability
- Data validation
- Import and export mechanisms
- Performance requirements
- Security requirements
- Common UI and UX conventions

Feature specifications must reference these shared requirements whenever applicable.

## 4. Architecture and Domain Model Governance

The architecture and domain model are shared foundations of SystemViewer.

Contributions must respect the documentation maintained in:

- `docs/architecture/`
- `docs/architecture/decisions/`
- `docs/data-model/`

### 4.1 Architecture Decisions

Significant architecture changes must be documented through Architecture Decision Records (ADRs).

An ADR should describe:

- Context and problem
- Decision
- Alternatives considered
- Consequences and trade-offs

Existing accepted ADRs must not be silently overridden.

### 4.2 Domain Model Changes

Changes to domain entities, relationships, attributes or business rules must be evaluated carefully.

Any change to the domain model must:

1. Identify the impacted entities and relationships
2. Update the relevant conceptual or logical model
3. Assess impacts on existing features and specifications
4. Update physical database definitions and migrations when applicable
5. Update relevant tests and documentation

The domain model must remain coherent and authoritative across the application.

## 5. AI-Assisted Development

AI coding agents, including Google Antigravity, are first-class development tools in SystemViewer.

However, AI agents must operate within the project's documented engineering constraints.

### 5.1 Mandatory Rules

AI agents must:

- Read and follow `AGENTS.md` and applicable agent rules
- Review existing specifications before proposing or implementing changes
- Respect accepted architecture decisions
- Use the documented domain model as the reference for domain-related implementation
- Avoid introducing undocumented business rules
- Avoid changing architecture or technology choices without explicit justification and approval
- Update impacted documentation when requirements or implementation decisions change
- Implement appropriate automated tests
- Report assumptions, unresolved questions and deviations

### 5.2 Agent Workflows

Reusable workflows are maintained in `.agents/workflows/`.

They should cover recurring activities such as:

- Creating a new feature specification
- Reviewing and validating specifications
- Generating technical implementation plans
- Breaking down implementation tasks
- Implementing approved features
- Reviewing code and tests
- Updating documentation and specifications

Agents must not treat successful code generation as proof that a feature is complete.

Completion requires validation against the approved requirements and acceptance criteria.

### 5.3 Human Oversight

Human approval is required for:

- Significant changes to product scope
- Changes to business rules
- Changes to the domain model
- Changes to accepted architecture decisions
- Changes to the technology stack
- Significant security or data governance decisions

AI agents may propose these changes but must not independently establish them as project decisions.

## 6. Coding Standards and Testing

All contributions must follow the standards documented in:

- `docs/development/stack.md`
- `docs/development/coding-standards.md`
- `docs/development/testing-strategy.md`

Contributions should include appropriate tests at the relevant levels:

- Unit tests
- Integration tests
- API tests
- End-to-end tests when applicable

Tests must validate expected behavior and relevant business rules.

Do not remove or weaken existing tests simply to make an implementation pass.

## 7. Contribution Process and Git Workflow

### 7.1 Current Contribution Policy

At this stage of the project, the GitHub repository only allows external contributors to open issues.

Pull requests are not currently accepted.

Issues are the official entry point for:

- Bug reports
- Feature requests
- Improvement proposals
- Documentation corrections
- Questions and discussions about project behavior

Before opening an issue, contributors should check whether a similar issue already exists.

Issues should provide enough context to understand the request, including:

- A clear title and description
- The motivation or problem being addressed
- Expected behavior or outcome
- Relevant examples, screenshots or technical context when applicable

### 7.2 Trunk-Based Development

SystemViewer follows a Trunk-Based Development approach.

The `main` branch is the single central integration point and the authoritative representation of the current development state.

The development workflow is based on:

- Keeping the main branch continuously integrable
- Making small, focused and incremental changes
- Integrating changes frequently
- Avoiding long-lived development branches
- Keeping automated tests and quality checks green
- Ensuring that the main branch remains in a consistent and usable state

Development should favor small changes that can be validated independently.

### 7.3 Commit Messages

Use clear and descriptive commit messages.

Recommended format:

`<type>: <description>`

Examples:

- `feat: add dependency management`
- `fix: correct component ownership validation`
- `docs: update domain model documentation`
- `refactor: simplify API service structure`
- `test: add dependency validation tests`

Recommended commit types:

- `feat`: New functionality
- `fix`: Bug correction
- `docs`: Documentation changes
- `refactor`: Code restructuring without behavior changes
- `test`: Test-related changes
- `build`: Build system and dependency changes
- `chore`: Maintenance tasks

## 8. Definition of Done

A contribution is considered complete when:

- [ ] The implementation matches the approved specification
- [ ] All relevant acceptance criteria are satisfied
- [ ] Architecture principles and decisions are respected
- [ ] The domain model remains consistent
- [ ] Appropriate automated tests have been added or updated
- [ ] Relevant tests pass
- [ ] Documentation and specifications are up-to-date
- [ ] No unresolved critical issue remains
- [ ] The changes have been validated against the project's quality standards

Additional criteria may apply depending on the feature.

## 9. Questions and Clarifications

If a requirement is ambiguous, incomplete or contradictory:

1. Identify the ambiguity or conflict
2. Document the question in the relevant specification
3. Avoid making assumptions that could impact business behavior or architecture
4. Request clarification before proceeding with the affected implementation

For minor implementation details that do not affect product behavior or architecture, contributors may use reasonable engineering judgment and document relevant assumptions.

## 10. Guiding Principle

**Specifications define what SystemViewer must do. Architecture defines how the system is structured. The domain model defines the concepts and relationships the system manages. Code implements these definitions.**

All contributions must preserve the consistency between these four elements.
