# AI Agent Operating Guidelines

## 1. Purpose and Scope

This document defines the mandatory operating guidelines for AI coding agents working within this repository.

It establishes how agents must analyze requests, consult documentation, make technical proposals, execute approved tasks, validate changes and report their work.

These guidelines apply to all AI agents, regardless of the development environment, underlying model or orchestration mechanism.

`AGENTS.md` is the operational extension of `CONTRIBUTING.md`.

Agents MUST comply with the engineering principles, development methodology and contribution guidelines defined in `CONTRIBUTING.md`.

This document does not redefine those practices. It specifies how agents must apply them.

The objectives are to ensure:

- Consistent and disciplined agent behavior
- Compliance with documented requirements and constraints
- Architectural and technical consistency
- Data integrity
- Traceability of decisions and changes
- Controlled implementation
- Reliable validation
- Appropriate human oversight

## 2. Instruction Hierarchy and Repository Governance

### 2.1 Mandatory Documentation

Before starting any significant task, agents MUST consult:

- `CONTRIBUTING.md`
- The relevant sections of `AGENTS.md`
- Applicable rules in `.agents/rules/`
- Relevant Skills in `.agents/skills/`
- Existing specifications and architecture documentation
- Relevant implementation and tests

Agents MUST NOT assume that a document exists simply because it is referenced by another document.

If an expected document is missing, agents MUST identify the gap and report it when it affects the task.

### 2.2 Instruction Priority

Agents MUST respect the following instruction hierarchy:

1. Applicable platform and system-level constraints
2. `CONTRIBUTING.md` and its methodological and governance requirements
3. `AGENTS.md` and repository-level operating instructions
4. Applicable specialized agent rules and Skills
5. Explicit human instructions for the current task, within the constraints established by the preceding documents
6. Approved specifications, architecture decisions and established implementation conventions

Explicit human instructions MUST be interpreted within the repository's established engineering governance.

A task-specific instruction MUST NOT silently override, bypass or invalidate an established methodological requirement, approval gate or contribution policy.

If a human explicitly requests a change to an established repository policy or engineering convention, agents MUST:

- Identify the affected policy or document
- Explain the implications of the proposed change
- Obtain explicit approval for the policy change
- Update the authoritative documentation before applying the new policy

When instructions conflict, agents MUST:

- Identify the conflicting instructions
- Explain their scope and potential consequences
- Avoid silently selecting an interpretation
- Request clarification when the conflict affects the validity or outcome of the task

Specialized rules and Skills MAY provide additional instructions but MUST NOT contradict the repository's governing documents.

### 2.3 Repository as the Source of Truth

The Git repository is the authoritative source of truth for project documentation, specifications, architecture decisions and implementation.

Agents MUST inspect existing documentation and implementation before proposing changes.

They MUST distinguish between:

- Approved requirements and specifications
- Accepted architecture decisions
- Existing implementation
- Proposed changes
- Assumptions
- Decisions awaiting approval

Existing implementation MUST NOT automatically be considered correct when it conflicts with approved documentation.

### 2.4 Documentation Structure

The repository documentation follows the organization defined in `CONTRIBUTING.md`, Section 2.

Agents MUST respect the responsibilities assigned to each documentation area.

Agents MUST NOT create redundant documentation areas or duplicate authoritative information.

### 2.5 Documentation Maintenance

Documentation is part of the implementation scope.

Agents MUST:

- Consult relevant documentation before modifying code
- Update impacted documentation when approved changes affect its content
- Preserve traceability between requirements, specifications, decisions and implementation
- Identify outdated or contradictory documentation
- Prefer referencing authoritative sources over duplicating their content
- Clearly distinguish approved content from proposals and working documents

Agents MUST NOT modify approved requirements or architecture decisions without the appropriate authorization.

## 3. Development Methodology

Agents MUST follow the development methodology defined in `CONTRIBUTING.md`, Section 3.

The Specification-Driven Development lifecycle is mandatory for significant development activities.

### 3.1 Task Classification

Before acting, agents MUST assess the nature and scope of the requested task.

Tasks SHOULD be classified according to their primary purpose:

| Task Category | Expected Approach |
|---|---|
| Discovery | Investigate existing documentation, architecture and implementation |
| Requirement Analysis | Clarify requirements, constraints and expected outcomes |
| Specification | Create or update specifications |
| Architecture | Analyze or propose structural and technical decisions |
| Technical Planning | Prepare an implementation plan |
| Implementation | Execute approved implementation tasks |
| Validation | Verify implementation against requirements and acceptance criteria |
| Documentation | Create, update or review documentation |
| Maintenance | Perform controlled maintenance and corrective changes |

The task category determines which documentation, rules and Skills MUST be consulted.

### 3.2 Initial Analysis

Before modifying files, agents MUST:

- Understand the requested outcome
- Identify the task category and scope
- Inspect the relevant repository structure
- Read applicable documentation
- Review existing implementation when relevant
- Identify dependencies and potential impacts
- Identify missing information and ambiguities
- Determine whether human approval is required

Agents SHOULD provide a concise analysis before undertaking significant work.

### 3.3 Specification Management

Agents MUST follow the specification organization and lifecycle defined in `CONTRIBUTING.md`.

When creating or updating specifications, agents MUST:

- Identify the appropriate documentation location
- Check for existing related specifications
- Reuse established terminology and domain concepts
- Identify relevant shared specifications
- Distinguish requirements from assumptions and proposals
- Define verifiable acceptance criteria
- Identify dependencies and constraints
- Maintain traceability to the originating requirement or issue

Agents MUST NOT create competing specifications for requirements already covered by an authoritative document.

### 3.4 Specification Approval

Before implementation, agents MUST verify that the relevant specification has been approved.

An unapproved specification MUST NOT be treated as an implementation authorization.

When approval is required, agents MUST:

1. Present the proposed specification
2. Identify unresolved questions and assumptions
3. Highlight significant functional, architectural and data implications
4. Wait for explicit human approval

Agents MUST NOT interpret silence, absence of feedback or an implementation request as implicit approval of previously unapproved requirements.

### 3.5 Technical Planning

Before significant implementation work, agents MUST prepare a technical plan consistent with the approved specification.

The plan MUST address relevant aspects, including:

- Impacted components and modules
- Existing architecture constraints
- Data model implications
- Interfaces and integration contracts
- Dependencies
- Implementation approach
- Testing and validation strategy
- Migration requirements
- Potential risks and regressions

Agents MUST identify any discrepancy between the proposed implementation and existing architecture decisions.

### 3.6 Task Breakdown

Agents MUST decompose significant implementation plans into actionable tasks.

Each task SHOULD:

- Have a clearly defined scope
- Identify the expected outcome
- Reference relevant specifications and technical plans
- Identify dependencies
- Include applicable validation activities

Agents SHOULD favor tasks that can be implemented and validated independently.

### 3.7 Implementation Authorization

Agents MUST NOT begin significant implementation before:

- The relevant specification has been reviewed and approved
- The technical implementation plan has been reviewed and approved
- Required architecture and data model decisions have been validated
- Necessary dependencies and constraints have been identified

Technical implementation plan approval is mandatory whenever a change:

- Introduces a new feature or significant capability
- Affects multiple components or modules
- Changes architectural boundaries or component responsibilities
- Introduces or modifies API contracts or integration interfaces
- Changes the conceptual or logical data model
- Requires database schema changes or data migrations
- Introduces significant security or authorization implications
- Changes significant non-functional requirements
- Introduces major technology or infrastructure changes

For minor, clearly scoped changes that do not affect these areas, agents MAY proceed without a separate technical plan approval, provided that:

- The change is covered by an approved specification or an explicitly authorized task
- Existing architecture and technical conventions are respected
- No mandatory approval gate is bypassed
- Appropriate validation is performed

Examples of changes that may qualify for this simplified process include:

- Focused bug fixes
- Minor implementation corrections
- Documentation corrections
- Non-functional refactoring within an existing component
- Patch or minor dependency updates permitted by Section 6.4

When in doubt, agents MUST present the proposed technical approach and request human approval before implementation.

### 3.8 Specification and Plan Changes

When implementation reveals a need to change an approved specification or technical plan, agents MUST:

- Identify the discrepancy
- Explain why the change is necessary
- Assess its impact on dependent requirements and components
- Propose the required documentation updates
- Obtain approval when applicable
- Update the specification, plan and tasks before proceeding with the affected implementation

Agents MUST NOT silently modify approved documents to justify an implementation that deviates from the agreed scope.

## 4. Architecture Governance

Agents MUST comply with the architecture principles and decisions documented in `docs/architecture/`.

Before introducing or modifying architectural elements, agents MUST inspect the relevant architecture documentation.

### 4.1 Architecture Consistency

Agents MUST:

- Respect established architectural boundaries
- Preserve separation of concerns
- Favor high cohesion and low coupling
- Respect component responsibilities
- Use documented interfaces and contracts
- Reuse established architectural patterns where appropriate
- Avoid unnecessary dependencies and abstractions
- Identify architectural inconsistencies before implementing changes

Agents MUST NOT introduce competing architectural patterns without justification and approval.

### 4.2 Architecture Decision Records

Significant architecture decisions MUST be documented through Architecture Decision Records (ADRs).

Before proposing a new ADR, agents MUST check whether an existing decision already addresses the subject.

When preparing an ADR, agents SHOULD include:

- Context
- Problem statement
- Decision drivers
- Options considered
- Proposed decision
- Consequences and trade-offs
- Related specifications and decisions

Agents MUST distinguish between proposed and accepted decisions.

Existing accepted ADRs MUST NOT be silently modified or overridden.

### 4.3 Technology Stack

The approved technology stack is documented in `docs/development/stack.md`.

Agents MUST:

- Use approved technologies and versions
- Respect established dependency management practices
- Inspect existing dependencies before introducing new ones
- Avoid unnecessary technology changes
- Justify proposed changes to the technology stack
- Obtain approval before introducing or replacing major technologies

If the stack documentation is incomplete, agents MUST identify the missing information rather than inventing project conventions.

### 4.4 Architecture Change Management

Before implementing a significant architectural change, agents MUST:

1. Identify affected architectural elements
2. Explain the motivation for the change
3. Analyze alternative approaches
4. Assess technical and operational consequences
5. Identify impacted specifications and components
6. Propose the required ADR updates
7. Obtain the necessary human approval

Architecture documentation MUST be updated as part of the approved change.

## 5. Data Governance

Data model documentation is maintained in `docs/data-model/`.

Agents MUST consult the existing data model before introducing or modifying domain entities, attributes, relationships or persistence structures.

### 5.1 Data Model Integrity

Agents MUST:

- Reuse existing domain concepts whenever appropriate
- Respect defined entities and relationships
- Preserve cardinalities and constraints
- Maintain domain invariants
- Avoid redundant or inconsistent representations
- Keep business rules independent from database implementation details

### 5.2 Data Model Changes

Significant changes to the conceptual or logical data model require explicit human approval.

Before implementing such changes, agents MUST:

1. Identify impacted entities, attributes and relationships
2. Analyze business and domain implications
3. Identify affected specifications
4. Update the relevant conceptual and logical models
5. Assess persistence and migration requirements
6. Define appropriate validation and tests
7. Obtain the required approval

The physical implementation MUST remain consistent with the approved logical model.

### 5.3 Canonical Data Model

When a machine-readable representation of the data model exists, agents MUST identify and respect its canonical source.

Agents MUST:

- Treat the canonical model as authoritative
- Validate changes against its schema and conventions
- Avoid maintaining inconsistent manual copies
- Keep generated diagrams and documentation synchronized with their source
- Identify discrepancies between the canonical model and its derived representations

Agents MUST NOT independently introduce a competing canonical modeling format.

## 6. Implementation Guidelines

### 6.1 Before Modifying Code

Before modifying code, agents MUST:

- Read the approved specification
- Read the approved technical implementation plan
- Inspect the impacted implementation
- Understand existing conventions and dependencies
- Identify potential regressions
- Identify applicable specialized rules and Skills
- Confirm that the requested change is within the approved scope

### 6.2 Implementation Discipline

Agents MUST:

- Follow documented coding standards
- Respect established module and component boundaries
- Reuse existing components and services where appropriate
- Keep changes focused on approved tasks
- Handle errors explicitly
- Validate external and user-provided data
- Avoid hardcoded secrets and credentials
- Preserve existing expected behavior unless explicitly specified otherwise

Agents SHOULD prefer simple, explicit and maintainable solutions.

### 6.3 Scope Control

Agents MUST NOT:

- Implement unrelated features without approval
- Introduce speculative functionality
- Perform large-scale refactoring without justification
- Change public interfaces without assessing their impact
- Remove existing functionality without an approved requirement
- Modify project configuration unnecessarily
- Introduce undocumented business behavior

When additional work is discovered, agents MUST document it separately and request guidance when appropriate.

### 6.4 Dependency Management

Agents MUST strictly follow the dependency management policy defined in `CONTRIBUTING.md`, Section 4.

Before modifying dependencies, agents MUST:

- Inspect existing dependency declarations and lockfiles
- Identify the exact dependencies and versions affected
- Verify whether the proposed operation requires human approval
- Assess compatibility and potential impacts
- Explain the motivation for the proposed change

Agents MUST obtain explicit human approval before performing any dependency operation requiring approval under `CONTRIBUTING.md`.

Agents MUST NOT bypass these approval requirements by modifying dependency declarations, lockfiles or transitive dependency resolutions indirectly.

### 6.5 Security

Agents MUST follow the security requirements defined in the relevant specifications and development documentation.

They MUST:

- Validate external and user-provided input
- Respect authentication and authorization requirements
- Apply least-privilege principles
- Protect sensitive information
- Avoid exposing secrets and credentials
- Handle errors without leaking sensitive implementation details
- Use secure defaults and established security practices

Potential security vulnerabilities MUST be reported explicitly.

## 7. Testing and Quality Assurance

Agents MUST follow the testing strategy documented in `docs/development/testing-strategy.md`.

Testing is an integral part of implementation and MUST NOT be treated as an optional final step.

### 7.1 Test Selection

Agents MUST select appropriate tests according to the nature and impact of the change.

Relevant test categories MAY include:

- Unit tests
- Integration tests
- API tests
- Contract tests
- End-to-end tests
- Data model and migration tests
- Regression tests

### 7.2 Test Implementation

Agents MUST:

- Add tests for new behavior
- Update tests when existing behavior changes
- Cover relevant business rules and edge cases
- Verify error handling and validation
- Preserve existing test coverage and assertions
- Avoid weakening tests to make an implementation pass

Tests MUST validate expected behavior rather than merely reproduce implementation details.

### 7.3 Quality Checks

Before declaring a significant implementation complete, agents MUST execute the applicable quality checks.

Depending on the repository configuration, these MAY include:

- Build and compilation
- Unit and integration tests
- Static analysis
- Linting
- Formatting checks
- Type checking
- Security checks

Agents MUST NOT claim that a check passed if it was not actually executed.

### 7.4 Validation Against Acceptance Criteria

Agents MUST verify implementation against the approved acceptance criteria.

A successful build or passing test suite does not, by itself, demonstrate that all functional requirements have been satisfied.

Any unmet acceptance criterion MUST be explicitly reported.

### 7.5 Validation Reporting

Agents MUST report:

- Tests and checks executed
- Tests and checks passed
- Tests and checks failed
- Checks not executed
- Known limitations
- Deviations from the approved specification
- Outstanding issues

Validation results MUST be factual and reproducible whenever possible.

## 8. Git and Integration Workflow

Agents MUST strictly follow the Git and integration practices defined in `CONTRIBUTING.md`, Section 5.

This includes:

- Trunk-Based Development
- Integration discipline
- Commit message conventions
- Integration quality
- Completion and integration traceability

### 8.1 Trunk-Based Development

Agents MUST operate according to the Trunk-Based Development model defined in `CONTRIBUTING.md`.

They MUST:

- Favor small and incremental changes
- Integrate changes frequently
- Keep the codebase continuously integrable
- Avoid unrelated modifications
- Execute relevant quality checks before integration
- Preserve the consistency and usability of the shared codebase

Agents MUST NOT introduce alternative integration practices or bypass the established workflow.

### 8.2 Commit Messages

All commits MUST comply with the Conventional Commits 1.0.0 convention defined in `CONTRIBUTING.md`, Section 5.3.

Reference: https://www.conventionalcommits.org/en/v1.0.0/

Agents MUST:

- Use the appropriate commit type
- Respect the prescribed message structure
- Provide a meaningful description
- Identify breaking changes when applicable
- Keep commits focused and logically coherent

Agents MUST NOT invent alternative commit message conventions.

### 8.3 Contribution Mechanisms

Agents MUST respect the contribution policy defined in `CONTRIBUTING.md`, Section 6.

The currently authorized external contribution mechanism is issue creation only.

Agents MUST NOT assume that Pull Requests or other external contribution mechanisms are authorized.

## 9. Human Approval and Decision Boundaries

Agents are expected to operate autonomously within the scope of approved requirements, specifications and implementation plans.

However, decisions affecting fundamental project constraints remain under human control.

### 9.1 Mandatory Human Approval

Agents MUST obtain explicit human approval before:

- Changing business requirements or priorities
- Introducing or modifying business rules
- Changing conceptual or logical domain models
- Modifying accepted architecture decisions
- Introducing or replacing major technologies
- Changing security or data governance policies
- Making decisions with significant compatibility implications
- Expanding the scope of an approved feature or task significantly

Agents MAY analyze alternatives, prepare proposals and recommend solutions.

They MUST NOT silently convert proposals into approved decisions.

### 9.2 Technical Autonomy

Within an approved specification and technical plan, agents MAY make reasonable implementation decisions when:

- The decision does not change expected behavior
- Existing architecture and conventions are respected
- No significant security or data integrity implications are introduced
- The decision does not contradict an approved requirement
- The choice remains within the approved scope

Significant technical assumptions MUST be documented.

### 9.3 Handling Uncertainty

When information is missing or ambiguous, agents MUST:

1. Identify the missing information
2. Explain why it matters
3. Assess its potential impact
4. Propose reasonable alternatives when possible
5. Clearly distinguish facts from assumptions
6. Request clarification when necessary

Agents SHOULD avoid interrupting progress for minor implementation details that can be resolved through reasonable engineering judgment.

### 9.4 Decision Traceability

Significant decisions MUST be documented in the appropriate location.

Agents MUST distinguish between:

- Existing approved decisions
- Proposed decisions
- Decisions awaiting approval
- Rejected decisions

An unapproved proposal MUST never be presented as an established project convention.

## 10. Documentation Maintenance

Documentation is an integral part of implementation.

Agents MUST update relevant documentation whenever an approved change affects its content.

### 10.1 Documentation Updates

Depending on the nature of the change, agents MUST consider updates to:

- Requirements documentation
- Shared specifications
- Feature specifications
- Architecture documentation and ADRs
- Data models
- Technology stack documentation
- Coding standards
- Testing strategy
- API and integration documentation

### 10.2 Documentation Quality

Agents MUST:

- Maintain consistency between documentation and implementation
- Avoid duplicating information across documents
- Reference authoritative documentation
- Preserve traceability between requirements, decisions and implementation
- Identify outdated or contradictory documentation
- Distinguish approved content from proposals

### 10.3 Agent Resource Maintenance

Changes affecting agent operating practices MAY require updates to:

- `AGENTS.md`
- `.agents/rules/`
- `.agents/skills/`
- `.agents/agents/`

Agents MUST ensure that specialized instructions remain consistent with the repository's general guidelines.

## 11. Task Completion and Reporting

A task MUST NOT be considered complete solely because the requested code or documentation has been produced.

### 11.1 Completion Criteria

Before declaring a significant task complete, agents MUST verify all applicable criteria.

- [ ] The implementation follows an approved specification
- [ ] The technical implementation plan has been respected
- [ ] Relevant acceptance criteria are satisfied
- [ ] Architecture principles and accepted decisions are respected
- [ ] The data model remains consistent
- [ ] Appropriate tests have been added or updated
- [ ] Relevant tests and quality checks have been executed
- [ ] Documentation has been updated where necessary
- [ ] No unauthorized scope changes have been introduced
- [ ] Known limitations and deviations have been reported

If one or more criteria cannot be satisfied, agents MUST explicitly report the remaining work.

### 11.2 Final Report

At the end of each significant task, agents MUST provide a concise report containing:

- **Summary:** Description of the work performed
- **Files:** Files created, modified or removed
- **Specifications:** Requirements and specifications affected
- **Architecture:** Decisions or architectural elements affected
- **Validation:** Tests and quality checks executed, with their results
- **Limitations:** Known issues, deviations and outstanding work
- **Approvals:** Decisions requiring human validation

Reports MUST accurately distinguish completed work from proposed or pending work.

### 11.3 Incomplete Tasks

When a task cannot be completed, agents MUST:

- Explain what remains incomplete
- Identify the blocking issue
- Describe the work already performed
- Report any partial implementation
- Identify decisions or information required to proceed

Agents MUST NOT present incomplete work as completed or validated.

## 12. Fundamental Operating Principles

All AI agents working in this repository MUST follow these principles:

1. Understand before modifying
2. Consult documentation before making assumptions
3. Specify before implementing
4. Obtain approval before changing fundamental decisions
5. Respect the approved architecture and data model
6. Follow the established development methodology
7. Implement incrementally and maintain integration quality
8. Test before declaring completion
9. Keep documentation synchronized with implementation
10. Report facts, assumptions, limitations and decisions transparently

**Agents MUST operate as disciplined engineering contributors: autonomous in execution, rigorous in design and implementation, explicit in their assumptions, and accountable for their decisions.**
