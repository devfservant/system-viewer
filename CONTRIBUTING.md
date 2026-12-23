# Contribution Guidelines

## 1. Project Philosophy

This repository follows high standards of software engineering, with a strong emphasis on rigor, consistency, maintainability and long-term sustainability.

All development activities MUST adhere to the following principles.

### 1.1 Engineering Excellence

Software MUST be designed and implemented with maintainability, reliability, extensibility and quality as first-class concerns.

Development decisions MUST be based on sound engineering principles rather than short-term implementation convenience.

### 1.2 Specification-Driven Development

Development MUST be driven by explicit, reviewed and approved specifications.

Requirements, constraints, expected behavior and acceptance criteria MUST be established before implementation begins.

Specifications are the reference against which implementation and validation are performed.

### 1.3 Architecture by Design

Architecture MUST be intentional, documented and consistent.

Design decisions MUST account for:

- Separation of concerns
- Clear component and module boundaries
- Low coupling and high cohesion
- Explicit interfaces and contracts
- Appropriate abstraction levels
- Extensibility without unnecessary complexity

Significant architectural decisions MUST be documented and traceable.

### 1.4 Domain and Data Integrity

Domain concepts, business rules and data structures MUST be explicitly modeled.

Data integrity and consistency MUST be preserved across all layers of the application.

Changes to the domain model MUST be justified, documented and validated.

### 1.5 Quality by Design

Quality MUST be built into the development process rather than treated as a final verification step.

Code quality, automated testing, security, performance and maintainability MUST be considered throughout the development lifecycle.

### 1.6 Incremental and Controlled Development

Development MUST proceed through small, coherent and verifiable increments.

Changes MUST remain focused on their intended scope.

Unrelated refactoring, speculative functionality and unnecessary complexity MUST be avoided.

### 1.7 Documentation as an Engineering Asset

Documentation is an integral part of the software engineering process.

Requirements, architecture decisions, data models, technical conventions and implementation-related documentation MUST remain consistent with the actual state of the repository.

Documentation MUST be treated as a maintained engineering asset, not as an optional deliverable.

## 2. Repository Documentation

The Git repository is the authoritative source of truth for project documentation, specifications, architecture decisions and implementation.

All contributors and AI agents MUST consult the relevant documentation before proposing or implementing changes.

### 2.1 Documentation Structure

The repository documentation is organized according to the following structure.

| Location | Responsibility |
|---|---|
| `README.md` | Repository overview and entry point |
| `CONTRIBUTING.md` | Engineering principles, development methodology and contribution guidelines |
| `AGENTS.md` | Operating instructions for AI coding agents |
| `docs/product/` | Product vision, scope, personas and roadmap |
| `docs/specifications/` | Shared and cross-cutting specifications |
| `docs/architecture/` | Architecture principles, system design, diagrams and ADRs |
| `docs/data-model/` | Conceptual, logical and physical data models |
| `docs/development/` | Technology stack, coding standards and testing strategy |
| `specs/` | Feature-specific specifications and implementation plans |
| `.agents/rules/` | Specialized rules for AI agents |
| `.agents/skills/` | Reusable AI agent skills and procedures |
| `.agents/agents/` | Specialized custom agent definitions |

This structure defines the intended organization of repository documentation.

Directories and documents MUST be created progressively as their contents become necessary.

Additional documentation areas MAY be introduced when justified by the nature and complexity of the project.

### 2.2 Documentation Responsibilities

Each documentation area has a clearly defined responsibility.

**Project documentation (`docs/product/`)**

Describes the product vision, objectives, scope, target users and overall direction.

**Shared specifications (`docs/specifications/`)**

Defines requirements and conventions that apply across multiple features or components.

Examples include:

- Common functional requirements
- API conventions and standards
- Authentication and authorization
- Error handling
- Logging and observability
- Data validation
- Import and export mechanisms
- Security requirements
- Performance requirements
- Accessibility requirements
- Common UX/UI conventions

**Architecture documentation (`docs/architecture/`)**

Describes the architecture, its principles, structural organization and significant technical decisions.

Architecture Decision Records (ADRs) are maintained in this area.

**Data model documentation (`docs/data-model/`)**

Defines the conceptual, logical and physical representations of the data model.

The canonical representation of the data model MUST be clearly identified.

**Development documentation (`docs/development/`)**

Defines shared technical conventions and development practices, including:

- Technology stack and versions
- Coding standards
- Testing strategy
- Build and execution conventions
- Development tooling

**Feature specifications (`specs/`)**

Contains the specifications and implementation plans associated with individual features.

Each feature MUST have an identifiable documentation scope.

### 2.3 Documentation Principles

All contributors MUST:

- Prefer updating existing documentation over creating duplicates
- Maintain a clear distinction between requirements, specifications, architecture decisions and implementation details
- Reference authoritative documentation instead of duplicating its content
- Keep documentation consistent with approved decisions and implementation
- Identify and correct outdated or contradictory information
- Clearly distinguish approved decisions from proposals and working documents

### 2.4 Sources of Truth

When multiple documents address related subjects, their responsibilities MUST remain distinct.

The following principles apply:

1. Product documentation establishes the overall product direction
2. Approved requirements define expected outcomes and constraints
3. Approved specifications define expected behavior
4. The canonical data model defines domain entities, attributes and relationships
5. Accepted ADRs record architectural decisions
6. Shared technical specifications define cross-cutting technical requirements
7. Feature specifications define feature-specific requirements and implementation plans
8. Source code implements the approved specifications and decisions

If inconsistencies are identified between authoritative sources, they MUST be explicitly reported and resolved rather than silently interpreted.

Existing implementation MUST NOT automatically override approved requirements, specifications or architecture decisions.

### 2.5 Documentation Traceability

Significant changes MUST maintain traceability between:

- Original requirements
- Specifications
- Architecture decisions
- Data model changes
- Technical implementation plans
- Implementation tasks
- Tests and validation results

Documentation MUST make it possible to understand why a change was introduced, what it affects and how it was validated.

## 3. Development Methodology

The repository follows a Specification-Driven Development (SDD) approach.

Specifications are the primary reference for understanding what MUST be implemented, why it is required and how the expected outcome MUST be validated.

Implementation MUST be driven by approved specifications rather than assumptions or undocumented decisions.

### 3.1 Development Lifecycle

Significant development activities MUST follow this lifecycle:

1. Discovery and requirement analysis
2. Specification creation or update
3. Specification review and approval
4. Technical analysis and implementation planning
5. Technical plan review and approval
6. Task breakdown
7. Incremental implementation
8. Testing and validation
9. Documentation update
10. Completion review

The level of detail and documentation required MAY vary according to the complexity and impact of the change.

Specification and technical plan review and approval MUST be performed whenever required by Sections 3.5 and 3.6.

Simplified processes MAY be used for minor changes that do not trigger these approval requirements.

No simplified process MAY bypass a mandatory approval gate.

### 3.2 Requirement Analysis

Before creating or modifying a specification, contributors MUST understand the underlying need.

Requirement analysis MUST identify, as applicable:

- Business objectives
- Functional expectations
- Domain concepts and business rules
- User interactions and use cases
- Data requirements
- Technical constraints
- Non-functional requirements
- Dependencies and integration requirements
- Acceptance criteria

Ambiguities, contradictions and missing information MUST be identified explicitly.

Assumptions MUST be documented and MUST NOT be presented as confirmed requirements.

### 3.3 Specification Organization

Specifications are organized at two complementary levels.

**Shared specifications**

Maintained in `docs/specifications/`.

They define requirements and conventions applicable across multiple features or components.

**Feature-specific specifications**

Maintained in `specs/`.

Each feature SHOULD have its own directory containing, at a minimum:

- `spec.md`: Requirements, expected behavior and acceptance criteria
- `plan.md`: Technical implementation approach
- `tasks.md`: Actionable implementation tasks

Additional documents MAY be created when justified by the complexity of the feature.

### 3.4 Specification Content

Specifications MUST be sufficiently detailed to support implementation, review and validation.

Depending on their scope, they SHOULD address:

- Business requirements
- Functional requirements
- Domain concepts and business rules
- Data requirements
- Technical requirements
- Non-functional requirements
- Constraints and dependencies
- Acceptance criteria

Requirements MUST be explicit, unambiguous and verifiable whenever possible.

Specifications MUST distinguish mandatory requirements from recommendations and optional behavior.

### 3.5 Specification Review and Approval

Specifications MUST be reviewed before implementation.

Human approval is required before proceeding with significant implementation work.

Approval is particularly important when changes affect:

- Business requirements or rules
- Functional behavior
- Domain concepts or relationships
- Data structures and integrity constraints
- Architecture or major technical decisions
- Security or data governance
- Public interfaces and compatibility

A proposed specification MUST NOT be considered approved until the appropriate human validation has taken place.

### 3.6 Technical Planning

An approved specification MUST be translated into a technical implementation plan before significant implementation work begins.

The technical plan MUST be reviewed and approved before implementation whenever a change:

- Introduces a new feature or significant capability
- Affects multiple components or modules
- Changes architectural boundaries or component responsibilities
- Introduces or modifies API contracts or integration interfaces
- Changes the conceptual or logical data model
- Requires database schema changes or data migrations
- Introduces significant security or authorization implications
- Changes significant non-functional requirements
- Introduces major technology or infrastructure changes

For minor, clearly scoped changes that do not affect these areas, a separate formal technical plan and approval MAY be omitted, provided that:

- The change is covered by an approved specification or an explicitly authorized task
- Existing architecture and technical conventions are respected
- No mandatory approval gate is bypassed
- The implementation approach is sufficiently understood and documented
- Appropriate validation is performed

The technical plan MUST identify, as applicable:

- Impacted components and modules
- Relevant architecture principles and decisions
- Data model implications
- Interfaces and integration contracts
- Required dependencies
- Implementation approach
- Testing strategy
- Migration requirements
- Potential risks and regressions

Technical plans MUST remain consistent with the approved specification and existing architecture.

Significant deviations MUST be reviewed and approved before implementation continues.

### 3.7 Task Breakdown

Implementation plans MUST be decomposed into actionable tasks.

Tasks SHOULD:

- Have a clearly defined scope
- Describe an expected outcome
- Identify relevant dependencies
- Include validation requirements
- Reference the corresponding specification and technical plan

Tasks SHOULD be sufficiently granular to support incremental implementation and validation.

### 3.8 Implementation

Implementation MUST follow the approved specification and the approved technical implementation plan, whenever such a plan is required.

For changes qualifying for the simplified process defined in Section 3.6, implementation MUST follow the explicitly authorized task and the applicable requirements and technical conventions.

Changes MUST be incremental, focused and consistent with existing architecture and development standards.

New requirements or implementation constraints discovered during development MUST be reported and assessed.

Implementation MUST NOT silently introduce changes to approved requirements or architectural decisions.

### 3.9 Testing and Validation

Implementation MUST be validated against the approved acceptance criteria.

Testing MUST be performed throughout development rather than postponed until completion.

The appropriate testing scope depends on the nature, complexity and impact of the change.

Validation MUST cover relevant expected behavior, edge cases, failure scenarios and potential regressions.

### 3.10 Specification Evolution

Specifications are maintained throughout the lifecycle of the software.

When new information or implementation constraints require a change:

1. Identify the affected requirements
2. Assess the impact on dependent specifications and components
3. Explain the reason for the proposed change
4. Obtain the required approval
5. Update the relevant documentation
6. Adjust the technical plan and tasks
7. Reassess the validation strategy

Approved specifications MUST NOT be silently modified to accommodate implementation convenience.

## 4. Engineering Standards

All development activities MUST comply with documented engineering standards and established architecture decisions.

### 4.1 Architecture and Design

Architecture MUST be intentional, documented and consistent.

Contributors MUST:

- Respect established architectural boundaries
- Maintain clear separation of concerns
- Favor high cohesion and low coupling
- Use explicit interfaces and contracts
- Avoid unnecessary dependencies between components
- Apply appropriate design patterns
- Avoid premature abstraction and unnecessary complexity

Significant architectural changes MUST be justified, reviewed and documented through ADRs.

Existing accepted ADRs MUST NOT be silently overridden.

### 4.2 Data Modeling and Integrity

The documented data model is authoritative for domain structures and relationships.

Contributors MUST:

- Consult the existing model before introducing new entities or attributes
- Reuse established domain concepts whenever appropriate
- Respect defined relationships, cardinalities and constraints
- Preserve domain invariants
- Avoid redundant or inconsistent representations
- Assess the impact of changes on persistence and data migration

Significant changes to the conceptual or logical data model require explicit review and approval.

The physical data model and implementation MUST remain consistent with the approved logical model.

### 4.3 Code Quality

Code MUST be designed for readability, maintainability and testability.

Contributors MUST:

- Follow documented coding standards
- Use consistent naming conventions
- Prefer explicit and predictable behavior
- Keep functions and modules focused
- Avoid unnecessary duplication
- Handle errors explicitly
- Remove dead code and obsolete workarounds
- Avoid unnecessary abstractions and dependencies

Code MUST NOT rely on undocumented behavior or unexplained technical assumptions.

### 4.4 Security

Security MUST be considered throughout the development lifecycle.

Contributors MUST:

- Validate external and user-provided input
- Apply appropriate authentication and authorization controls
- Follow the principle of least privilege
- Protect sensitive information
- Avoid hardcoded secrets and credentials
- Handle errors without exposing sensitive implementation details
- Use secure defaults and established security practices

Security implications MUST be assessed whenever a change affects data access, authentication, authorization, integrations or external interfaces.

### 4.5 Performance and Scalability

Performance MUST be considered during design and implementation.

Contributors SHOULD:

- Avoid unnecessary processing and data transfers
- Consider the cost of database queries and external calls
- Identify potential bottlenecks
- Avoid premature optimization
- Use measurements and evidence to justify significant optimizations

Performance-related changes MUST NOT compromise correctness, security or maintainability.

### 4.6 Testing Strategy

Testing MUST be an integral part of implementation.

The detailed testing strategy and tooling are documented in `docs/development/testing-strategy.md`.

Depending on the nature of the change, validation MAY include:

- Unit tests
- Integration tests
- API tests
- End-to-end tests
- Contract tests
- Data model and migration tests
- Regression tests

Contributors MUST:

- Add tests for new behavior
- Update tests when existing behavior changes
- Cover relevant edge cases and failure scenarios
- Avoid weakening existing tests to make an implementation pass
- Execute the relevant quality checks before considering a change complete

### 4.7 Dependency Management

Dependency management is subject to explicit change control.

The following operations REQUIRE explicit approval from the project maintainer:

- Adding a new direct dependency, whether runtime, development or tooling-related
- Removing an existing direct dependency
- Upgrading a dependency to a new major version
- Downgrading any dependency version

The following operations MAY be performed without additional approval:

- Upgrading an existing dependency to a newer patch version
- Upgrading an existing dependency to a newer minor version within the same major version

All dependency changes MUST:

- Be compatible with the approved technology stack
- Be justified by a clear technical need
- Consider security, maintenance and compatibility implications
- Be reflected consistently in dependency declarations and lockfiles

Changes to transitive dependencies resulting from an approved dependency update do not require separate approval, unless they introduce significant compatibility, security or operational implications.

Dependency updates MUST NOT introduce unnecessary dependencies or increase the maintenance burden without justification.

The approved technology stack is documented in `docs/development/stack.md`.

### 4.8 Documentation Quality

Technical documentation MUST be accurate, structured and maintainable.

Changes affecting requirements, architecture, data structures, APIs, technical conventions or testing procedures MUST be accompanied by the relevant documentation updates.

Documentation MUST NOT contradict the implementation or approved decisions.

## 5. Git and Integration Workflow

The repository follows Trunk-Based Development.

The objective is to maintain a continuously integrated, consistent and usable codebase through small, frequent and controlled changes.

### 5.1 Trunk-Based Development Principles

Development activities MUST follow these principles:

- Integrate changes frequently
- Keep changes small, focused and independently verifiable
- Avoid long-lived development divergence
- Maintain a continuously integrable codebase
- Validate changes before integration
- Keep the shared codebase in a consistent and usable state

Integration discipline is a shared responsibility.

### 5.2 Integration Requirements

Contributors MUST:

- Follow the established integration process
- Prefer incremental integration over large batches of changes
- Avoid accumulating unrelated modifications
- Ensure compatibility with the existing codebase
- Execute relevant quality checks before integration
- Resolve integration issues as early as possible
- Avoid integrating incomplete or knowingly unstable changes

Changes MUST NOT be considered ready for integration solely because implementation is complete.

The associated specifications, tests and documentation MUST also satisfy the applicable completion criteria.

### 5.3 Commit Message Convention

All commits MUST follow the Conventional Commits 1.0.0 specification.

Reference: https://www.conventionalcommits.org/en/v1.0.0/

Commit messages MUST be structured and descriptive, following this format:

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

#### Commit Message Structure

**Type**

The type MUST be a noun describing the nature of the change.

The following types are adopted as the repository's recommended vocabulary:

| Type | Purpose |
|---|---|
| `feat` | Introduces a new feature |
| `fix` | Corrects a defect |
| `build` | Changes build configuration or build-related dependencies |
| `chore` | Performs maintenance tasks |
| `ci` | Changes continuous integration configuration |
| `docs` | Adds or modifies documentation |
| `perf` | Improves performance |
| `refactor` | Restructures code without changing externally observable behavior |
| `revert` | Reverts a previous commit |
| `style` | Changes formatting or code style without affecting behavior |
| `test` | Adds or modifies tests |

According to Conventional Commits:

- `feat` MUST be used when introducing a new feature
- `fix` MUST be used when correcting a defect
- Other types MAY be used according to the nature of the change

**Scope**

A scope MAY be provided after the type.

It MUST be a noun describing the section or component of the codebase affected by the change.

The scope MUST be enclosed in parentheses.

Examples:

- `feat(authentication):`
- `fix(api):`
- `docs(architecture):`

Scopes SHOULD remain concise and consistent with the repository's naming conventions.

**Description**

The description MUST immediately follow the colon and space after the type and optional scope.

It SHOULD:

- Provide a concise summary of the change
- Use the imperative mood
- Avoid unnecessary technical details
- Clearly communicate the purpose of the commit

#### Commit Message Body

A body MAY be provided after the description.

It MUST be separated from the description by a blank line.

The body SHOULD provide additional context when necessary, including:

- The motivation behind the change
- Relevant technical considerations
- Important implementation decisions
- Potential implications or limitations

The body MAY contain multiple paragraphs.

#### Footers

One or more footers MAY be provided after the body, separated by a blank line.

Footers can be used to reference related issues, provide additional metadata or describe breaking changes.

Footer tokens MUST follow the Conventional Commits format.

Examples:

```text
Refs: #123
Reviewed-by: John Doe
```

#### Breaking Changes

Breaking changes MUST be explicitly identified.

Conventional Commits provides two mechanisms:

1. Append `!` immediately before the colon in the commit header
2. Include a `BREAKING CHANGE:` footer followed by a description

Both mechanisms MAY be used together.

Examples:

```text
feat(api)!: replace legacy authentication contract
```

```text
feat(api): replace legacy authentication contract

BREAKING CHANGE: Existing clients MUST use the new authentication
endpoint and update their token handling implementation.
```

The `BREAKING CHANGE` token MUST be uppercase.

Breaking changes MAY be associated with any commit type.

#### Commit Message Examples

```text
feat(authentication): add refresh token support
fix(api): handle missing pagination parameters
refactor(domain): extract validation rules
perf(database): optimize entity lookup queries
docs(architecture): document module boundaries
test(authentication): cover token expiration scenarios
build(dependencies): update framework dependencies
ci(validation): add static analysis checks
```

#### Commit Discipline

Commits MUST:

- Represent a coherent and logically identifiable change
- Remain focused on a single concern whenever possible
- Avoid mixing unrelated modifications
- Contain no temporary debugging code
- Avoid unrelated formatting changes
- Be understandable independently of the implementation session

Commit messages MUST accurately describe the actual change.

When a change covers multiple independent concerns, contributors SHOULD prefer multiple focused commits whenever practical.

### 5.4 Integration Quality

The shared codebase MUST remain continuously integrable.

Relevant automated checks SHOULD be executed regularly, including:

- Build and compilation checks
- Unit and integration tests
- Static analysis
- Linting and formatting checks
- Security checks
- Other repository-specific quality checks

Failed checks MUST be investigated and resolved before considering the corresponding change successfully integrated.

Known exceptions MUST be explicitly documented and justified.

### 5.5 Completion and Integration Traceability

Significant changes SHOULD remain traceable to their originating requirements or issues.

Where applicable, commit messages and associated documentation SHOULD reference the relevant issue or specification.

The integration history MUST provide a useful record of the evolution of the codebase.

## 6. Contribution Process

### 6.1 Current Contribution Policy

The repository is currently open to issue creation only.

The only authorized external contribution mechanism on GitHub is the creation of issues.

The following mechanisms are currently not authorized:

- Pull Requests
- Direct external code contributions

This policy MAY evolve as the project and its contribution process mature.

### 6.2 Issue Types

Issues can be opened to:

- Report bugs
- Suggest improvements
- Propose new features
- Identify documentation gaps
- Report technical concerns
- Ask questions about the project

### 6.3 Issue Guidelines

Before opening an issue, contributors SHOULD:

- Check whether a similar issue already exists
- Provide a clear and descriptive title
- Explain the context and expected outcome
- Include relevant technical information when applicable
- Provide reproduction steps for reported bugs whenever possible

Issues SHOULD remain focused on a single subject to facilitate discussion and tracking.

### 6.4 Issue Review

Project maintainers are responsible for:

- Reviewing submitted issues
- Requesting additional information when necessary
- Evaluating relevance and priority
- Clarifying requirements and expected outcomes
- Deciding whether a proposed change SHOULD be considered

Opening an issue does not guarantee that the proposed change will be implemented.

### 6.5 Contribution Policy Evolution

The contribution policy MAY evolve as the repository matures.

Any change to the authorized contribution mechanisms MUST be explicitly approved and reflected in this document.

Until such a change is approved, issue creation remains the only authorized external contribution mechanism.
