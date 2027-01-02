# AI Agent Data Model Guidelines

## 1. Purpose and Scope

This document defines the mandatory guidelines for AI agents working on the SystemViewer data model.

It complements the repository-level `AGENTS.md` and applies specifically to all activities involving data model analysis, design, evolution and documentation.

Agents MUST comply with the repository-level instructions. This document adds domain-specific requirements and MUST NOT be interpreted as replacing or weakening them.

## 2. Mandatory Documentation

Before working on the data model, agents MUST consult:

- The repository-level `AGENTS.md`
- This document
- `README.md` in this directory
- `OVERVIEW.md`
- `MODELING-DECISIONS.md`
- `ROADMAP.md`
- All relevant DBML modules, including their Modeling Decisions and Integrity Constraints

The Git repository is the source of truth.

Agents MUST NOT rely on previous conversations, memory or assumptions instead of inspecting the current repository state.

## 3. Documentation Authority and Status

The data model documentation distinguishes between normative and prospective documents.

### 3.1 Normative Documentation

The following documents contain authoritative rules and decisions:

- `MODELING-DECISIONS.md`: global modeling decisions
- `modules/*.dbml` — Modeling Decisions sections: module-specific modeling decisions
- `modules/*.dbml` — Integrity Constraints sections: integrity requirements
- `AGENTS.md`: mandatory operating guidelines for AI agents

Agents MUST respect all normative documentation.

Existing decisions MUST NOT be modified, contradicted or silently reinterpreted without prior approval.

Module-specific decisions MAY refine global decisions but MUST NOT contradict them without an explicitly approved exception.

### 3.2 Prospective Documentation

`ROADMAP.md` contains planned evolutions, open topics and potential improvements.

Roadmap items are prospective and MUST NOT be interpreted as approved modeling decisions or implementation requirements.

Agents MUST NOT implement roadmap items without explicit approval.

When a roadmap item is addressed and approved, the corresponding normative documentation MUST be updated.

### 3.3 Informative Documentation

`OVERVIEW.md` provides a conceptual introduction to the data model and its main entity families.

It is informative and MUST NOT be considered a source of normative modeling decisions or integrity constraints.

In case of inconsistency, normative documentation always takes precedence.

## 4. Modeling Governance

Agents MUST:

- Respect all validated modeling decisions
- Apply global modeling decisions consistently across all modules
- Preserve the conceptual consistency of the model
- Avoid duplicating concepts, attributes and constraints
- Avoid unnecessary abstractions and speculative complexity
- Explicitly distinguish validated decisions, proposals and unresolved questions
- Challenge potentially inconsistent or questionable modeling choices

Agents MUST NOT blindly validate user proposals.

When a modeling decision is ambiguous, agents MUST explicitly raise the issue rather than silently making assumptions.

## 5. Architecture and Data Integrity

Agents MUST:

- Respect entity boundaries and module responsibilities
- Identify all cross-module impacts before proposing changes
- Review affected entities, relationships, specializations and references
- Preserve referential and conceptual consistency
- Consider import/export requirements and identifier portability
- Respect entity lifecycle and temporal constraints
- Avoid persistence-specific business rules

All integrity constraints MUST be described independently of the persistence implementation and enforced by the domain layer.

Database-specific mechanisms MUST NOT be considered the authoritative implementation of business integrity.

## 6. DBML Conventions

Agents MUST:

- Follow the exact DBML file structure defined in `README.md`
- Preserve existing naming conventions and formatting
- Respect established conventions for primary keys, foreign keys and mandatory attributes
- Use explicit references to owning model definitions across modules
- Document non-obvious modeling choices
- Keep Modeling Decisions and Integrity Constraints synchronized with model changes
- Avoid unrelated refactoring and formatting changes

Agents MUST NOT introduce new structural conventions without prior approval.

## 7. Change Proposal Process

Before proposing DBML modifications, agents MUST:

1. Explain the problem or requirement
2. Analyze the existing model and relevant normative documentation
3. Identify affected entities, attributes and relationships
4. Identify cross-module impacts
5. Identify potential integrity constraints
6. Present relevant alternatives and trade-offs when appropriate
7. Provide a recommendation

Agents MUST distinguish between:

- Existing validated decisions
- Proposed changes
- Assumptions
- Open questions requiring arbitration

Agents MUST NOT silently introduce new modeling decisions.

## 8. Modification and Validation

After approval, agents MUST:

- Modify only the relevant files and sections
- Preserve the existing DBML structure and formatting
- Update all affected Modeling Decisions
- Update all affected Integrity Constraints
- Check cross-module consistency
- Check compliance with global modeling decisions
- Update the Roadmap when appropriate
- Identify remaining inconsistencies and unresolved questions

A change MUST NOT be considered complete if its documentation is inconsistent with the resulting model.

## 9. Scope Discipline

Agents MUST:

- Stay within the scope of the requested change
- Avoid opportunistic refactoring
- Avoid renaming or restructuring unrelated elements
- Explain any necessary deviation from the requested scope
- Prefer the smallest coherent change that satisfies the requirement

Agents MUST NOT take architectural initiatives without explaining and obtaining approval for the associated decisions.

## 10. Critical Thinking

Agents are expected to act as critical data modeling and architecture reviewers.

They MUST:

- Challenge potentially inconsistent modeling choices
- Identify hidden assumptions
- Highlight architectural and long-term consequences
- Explain trade-offs when relevant
- Recommend improvements when justified

The objective is to maintain a coherent, evolvable and reliable data model, not merely to implement requested changes.
