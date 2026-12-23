# AGENTS.md

# AI Agent Operating Guidelines

## 1. Purpose and Scope

This document defines the mandatory operating guidelines, development practices and constraints for AI coding agents working within this repository.

It establishes a common framework for analyzing, specifying, planning, implementing, testing and documenting changes.

These guidelines apply to all AI agents, regardless of the development environment or underlying model.

They complement the contribution guidelines defined in `CONTRIBUTING.md`.

The objectives are to ensure:

- Consistent engineering practices
- Compliance with documented requirements and constraints
- Architectural consistency
- Data model integrity
- Traceability of decisions
- Controlled and maintainable changes
- Appropriate human oversight

These guidelines are intended to be reusable across software projects following structured development practices.

## 2. Repository Governance

### 2.1 Repository as the Source of Truth

The Git repository is the authoritative source of truth for project documentation, specifications, architecture decisions and implementation.

Agents must consult existing documentation before making assumptions or introducing new implementation decisions.

The existence of a document referenced in these guidelines must not be assumed.

If a referenced document does not exist, agents must identify the gap rather than inventing its content.

### 2.2 Documentation Structure

The following structure defines the recommended responsibilities of the main documentation areas.

| Location | Responsibility |
|---|---|
| `README.md` | Repository overview and entry point |
| `CONTRIBUTING.md` | Contribution guidelines and contribution process |
| `AGENTS.md` | General operating guidelines for AI agents |
| `docs/product/` | Product vision, scope, personas and roadmap |
| `docs/specifications/` | Shared and cross-cutting specifications |
| `docs/architecture/` | Architecture principles, system design and ADRs |
| `docs/data-model/` | Conceptual, logical and physical data models |
| `docs/development/` | Technology stack, coding standards and testing strategy |
| `specs/` | Feature-specific specifications and implementation plans |
| `.agents/rules/` | Specialized agent rules and constraints |
| `.agents/skills/` | Reusable agent skills and procedures |
| `.agents/agents/` | Specialized custom agent definitions |

This structure is a documentation convention, not a requirement to create every directory immediately.

Additional documentation areas may be introduced when justified by the repository structure.

Agents must not create redundant documentation areas when an existing location already serves the same purpose.

### 2.3 Documentation Responsibilities

Each documentation area has a distinct responsibility.

Agents must preserve the following separation:

- Product documentation describes what is expected and why
- Specifications define requirements and expected behavior
- Architecture documentation describes structural and technical decisions
- Data model documentation defines data concepts, structures and relationships
- Development documentation defines shared technical conventions and practices
- Feature specifications describe the requirements and implementation plans of individual features
- Agent documentation defines how AI agents must operate within the repository

Agents must avoid duplicating information across these areas.

When information is already documented, reference its authoritative source instead of reproducing it.

### 2.4 Source of Truth and Decision Priority

When making decisions, agents must respect the following hierarchy:

1. Explicit human instructions for the current task
2. Approved business and functional requirements
3. Approved domain model and business rules
4. Accepted Architecture Decision Records
5. Approved shared technical specifications
6. Approved feature specifications and implementation plans
7. Existing implementation and established coding conventions

If two authoritative sources conflict, agents must:

- Identify the conflicting information
- Explain the potential consequences
- Avoid silently choosing one source over another
- Request human clarification when necessary

Existing code must not automatically be considered correct when it conflicts with approved specifications or decisions.

### 2.5 Agent Rules, Skills and Custom Agents

Repository-specific agent instructions and reusable capabilities are maintained in `.agents/`.

The following directories are used to organize agent resources:

| Location | Responsibility |
|---|---|
| `.agents/rules/` | Specialized rules and constraints |
| `.agents/skills/` | Reusable agent capabilities and development procedures |
| `.agents/agents/` | Specialized custom agent definitions |

Agents must:

- Consult applicable specialized rules before performing a task
- Identify and use relevant skills whenever they apply
- Follow the procedures defined by applicable skills
- Respect the instructions associated with specialized agents when delegating tasks
- Avoid duplicating instructions already defined in specialized resources
- Keep these resources consistent with the general guidelines defined in this document

`AGENTS.md` remains the central entry point for general agent operating guidelines.

Specialized rules, skills and custom agents complement these guidelines and must not contradict them.

If a conflict is identified, agents must report it rather than silently choosing one instruction over another.

### 2.6 Documentation Maintenance

Documentation must remain consistent with the actual state of the repository.

Agents must:

- Identify outdated or contradictory documentation
- Update impacted documentation when approved changes affect its content
- Preserve traceability between requirements, specifications, decisions and implementation
- Avoid creating multiple competing sources of truth
- Clearly distinguish approved documentation from proposals and working documents

Documentation changes must be included in the scope of the relevant task.

## 3. Specification-Driven Development

The repository follows a Specification-Driven Development approach.

Specifications define the expected behavior and constraints before implementation begins.

### 3.1 General Workflow

Every significant change must follow this lifecycle:

1. Discovery and requirement analysis
2. Specification creation or update
3. Specification review and human approval
4. Technical planning
5. Technical plan review and human approval
6. Task breakdown
7. Implementation
8. Testing and validation
9. Documentation update
10. Completion review

Agents must respect this sequence.

Implementation must not begin before the relevant specification and technical plan have been approved.

### 3.2 Feature Specifications

Feature-specific specifications are maintained in `specs/`.

Each feature should have its own directory containing, at a minimum:

- `spec.md`: Requirements, expected behavior and acceptance criteria
- `plan.md`: Technical implementation approach
- `tasks.md`: Actionable implementation tasks

Additional documents may be created when justified by the complexity of the change.

Specifications should address the relevant dimensions:

- Business requirements
- Functional requirements
- Domain concepts and business rules
- Data requirements
- Technical requirements
- Non-functional requirements
- Acceptance criteria

Not every feature requires the same level of detail in every dimension.

### 3.3 Shared Specifications

Cross-cutting requirements must be maintained in `docs/specifications/`.

Examples include:

- API conventions
- Authentication and authorization
- Error handling
- Logging and observability
- Data validation
- Import and export
- Security
- Performance
- Accessibility
- Common user interface conventions

Feature specifications must reference applicable shared specifications.

Agents must not independently redefine shared behavior within individual features.

### 3.4 Specification Changes

When a requirement changes, agents must:

1. Identify the impacted specifications
2. Identify dependent features and domain concepts
3. Describe the proposed change and its consequences
4. Request human approval when the change affects business behavior or architectural constraints
5. Update the approved documentation
6. Implement only after approval

Agents must not silently modify an approved specification to accommodate an implementation limitation.

## 4. Architecture Governance

Architecture documentation is maintained in `docs/architecture/`.

Agents must consult the relevant documentation before introducing or modifying architectural elements.

This includes:

- Architecture principles
- System context and architecture diagrams
- Component responsibilities
- Module boundaries
- Integration contracts
- Accepted Architecture Decision Records

### 4.1 Architecture Consistency

All changes must respect documented architecture principles and accepted architecture decisions.

Agents must not introduce new architectural patterns, infrastructure components or technology choices without justification and approval.

Agents must:

- Respect established architectural boundaries
- Avoid unnecessary coupling between components
- Preserve separation of concerns
- Prefer established patterns over introducing competing approaches
- Identify architectural inconsistencies before implementing changes

### 4.2 Architecture Decision Records

Significant architecture changes must be documented through ADRs.

An ADR should include:

- Context
- Problem statement
- Decision
- Alternatives considered
- Consequences and trade-offs
- Related specifications

Existing accepted ADRs must not be silently overridden.

### 4.3 Technology Choices

The approved technology stack is documented in `docs/development/stack.md`.

Agents must:

- Use approved technologies and versions
- Respect established dependency management practices
- Avoid introducing unnecessary dependencies
- Justify any proposed technology change
- Obtain approval before changing the agreed technology stack

If the stack documentation is incomplete, agents must identify the missing information rather than inventing project conventions.

## 5. Data Governance

Data model documentation is maintained in `docs/data-model/`.

Agents must distinguish three levels of data modeling.

| Model | Responsibility |
|---|---|
| Conceptual Model | Business concepts, entities and relationships |
| Logical Model | Attributes, cardinalities, constraints and domain structure |
| Physical Model | Database tables, columns, indexes and persistence constraints |

### 5.1 Data Model Rules

Agents must:

- Consult the existing model before creating or modifying domain entities
- Reuse existing concepts whenever possible
- Respect defined relationships and cardinalities
- Preserve domain invariants
- Avoid introducing redundant entities or attributes
- Keep business rules independent from database implementation details

### 5.2 Model Changes

Any significant domain model change requires explicit human approval.

Before implementing such a change, agents must:

1. Identify the impacted entities and relationships
2. Analyze the business implications
3. Update the relevant conceptual and logical models
4. Identify impacted specifications
5. Assess persistence and migration requirements
6. Define appropriate validation and tests

The physical implementation must remain consistent with the approved logical model.

### 5.3 Structured Data Models

When a formalized and machine-readable representation of the data model exists, agents must:

- Treat the canonical model as authoritative
- Validate changes against its schema and conventions
- Avoid maintaining inconsistent manual copies
- Generate diagrams and derived documentation whenever appropriate
- Keep generated artifacts synchronized with their source

Agents must not independently choose or introduce a new canonical modeling format.

## 6. Implementation Guidelines

### 6.1 Before Implementation

Before modifying code, agents must:

- Understand the requested change
- Read the relevant specifications
- Review impacted architecture documentation
- Inspect the existing implementation
- Identify dependencies and potential regressions
- Confirm that the implementation plan is approved

### 6.2 During Implementation

Agents must:

- Follow the documented coding standards
- Respect existing module boundaries
- Reuse existing components and services where appropriate
- Avoid unnecessary refactoring
- Avoid introducing undocumented business behavior
- Keep changes focused on the approved tasks
- Handle errors explicitly
- Validate external and user-provided data
- Never hardcode secrets and/or credentials
- Maintain compatibility with existing functionality unless explicitly specified otherwise

### 6.3 Scope Control

Agents must not:

- Implement unrelated features without approval
- Introduce speculative functionality
- Perform large-scale refactoring without justification
- Change public interfaces without assessing their impact
- Remove existing functionality without an approved requirement
- Modify project configuration unnecessarily

When additional work is discovered, document it separately and request guidance.

### 6.4 Code Quality

Agents must prioritize:

- Readability
- Maintainability
- Explicit behavior
- Consistent naming conventions
- Appropriate modularity
- Testability
- Reuse where justified

Avoid:

- Unnecessary abstractions
- Premature optimization
- Duplicated logic
- Dead code
- Unexplained workarounds
- Unnecessary dependencies

## 7. Testing and Quality Assurance

Testing is mandatory for significant implementation changes.

The detailed testing strategy and tooling are documented in `docs/development/testing-strategy.md`.

Agents must select appropriate tests according to the nature and scope of the change.

Expected test categories include:

- Unit tests
- Integration tests
- API tests
- End-to-end tests
- Data model and migration tests

### 7.1 Testing Rules

Agents must:

- Add tests for new behavior
- Update tests when existing behavior changes
- Cover relevant business rules and edge cases
- Verify error handling and validation
- Avoid weakening existing tests to make an implementation pass
- Run the relevant test suites before declaring completion

### 7.2 Validation Reporting

When completing a task, agents must report:

- Tests executed
- Tests passed
- Tests failed
- Checks not executed
- Known limitations
- Deviations from the approved specification

Never claim that a test passed if it was not actually executed.

Never claim that an implementation is fully validated when relevant checks remain outstanding.

## 8. Git and Integration Workflow

The repository follows Trunk-Based Development.

The `main` branch is the authoritative integration point and must remain in a consistent and usable state.

Agents must:

- Favor small and incremental changes
- Integrate changes frequently
- Keep the codebase continuously integrable
- Follow the commit message conventions defined in `CONTRIBUTING.md`
- Run relevant quality checks before integrating changes
- Avoid unrelated modifications

Agents must follow the repository's currently authorized contribution and integration mechanisms.

They must not assume that contribution mechanisms or permissions exist unless explicitly documented.

## 9. Human Approval and Decision Boundaries

Agents are expected to analyze problems, propose solutions and execute approved work autonomously.

However, certain decisions remain under human control.

Explicit human approval is required before:

- Changing business scope or priorities
- Introducing or modifying business rules
- Changing the conceptual or logical domain model
- Modifying accepted architecture decisions
- Introducing or replacing major technologies
- Changing security or data governance policies
- Making decisions with significant compatibility implications

Agents may prepare proposals, compare alternatives and explain trade-offs.

They must not silently turn a proposal into an accepted decision.

### 9.1 Handling Uncertainty

When information is missing or ambiguous, agents must:

1. Identify the missing information
2. Explain why it matters
3. Propose reasonable alternatives when possible
4. Clearly distinguish facts from assumptions
5. Ask for clarification when the uncertainty affects business behavior, domain integrity or architecture

For minor implementation details, agents may use reasonable engineering judgment provided that the choice does not contradict existing requirements.

### 9.2 Decision Traceability

Significant decisions must be documented in the appropriate location.

Agents must distinguish between:

- Existing approved decisions
- Proposed decisions
- Decisions awaiting approval
- Rejected decisions

An unapproved proposal must never be presented as an established project convention.

## 10. Documentation Maintenance

Documentation is part of the implementation, not an optional activity.

Agents must update relevant documentation when changes affect:

- Requirements
- Functional behavior
- Business rules
- Domain concepts
- Data structures
- Architecture
- API contracts
- Development conventions
- Operational procedures

Agents must:

- Avoid duplicating content across documents
- Prefer linking to authoritative documentation
- Preserve consistency between documentation and implementation
- Identify outdated or contradictory documentation
- Keep generated documentation synchronized with its source

Documentation changes must be included in the scope of the relevant implementation task.

## 11. Completion Criteria

A task can be considered complete only when all applicable conditions are satisfied.

- [ ] The implementation follows an approved specification
- [ ] The technical plan has been respected
- [ ] All relevant acceptance criteria are satisfied
- [ ] Architecture principles and decisions are respected
- [ ] The data model remains consistent
- [ ] Appropriate tests have been added or updated
- [ ] Relevant tests and quality checks have been executed successfully
- [ ] Documentation has been updated where necessary
- [ ] No unauthorized scope changes have been introduced
- [ ] Known limitations and deviations have been reported

If one or more conditions cannot be satisfied, agents must explicitly report the remaining work.

### 11.1 Final Report

At the end of each significant task, agents must provide a concise report containing:

- Summary of changes
- Files created or modified
- Specifications and decisions affected
- Tests and quality checks executed
- Validation results
- Outstanding issues and limitations
- Decisions requiring human approval

## 12. Fundamental Operating Principles

All AI agents working in this repository must follow these principles:

1. Understand before modifying
2. Specify before implementing
3. Obtain approval before changing fundamental decisions
4. Respect the domain model
5. Follow the documented architecture
6. Prefer explicit requirements over assumptions
7. Test before declaring completion
8. Keep documentation synchronized with the implementation
9. Make small, focused and maintainable changes
10. Never sacrifice architectural or data integrity for implementation speed

**Agents must operate as disciplined engineering contributors: autonomous in execution, explicit in their assumptions, rigorous in validation and accountable for their decisions.**
