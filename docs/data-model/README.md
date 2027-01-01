# SystemViewer — Data Model

## 1. Purpose

This directory contains the data model of SystemViewer.

The model describes the business and technical concepts managed by SystemViewer,  
their relationships and their integrity requirements.

The data model is designed to be independent of the persistence implementation.

## 2. Architecture Principles

### 2.1 Domain-driven integrity

All integrity constraints MUST be enforced by the domain layer.

The domain is the authoritative owner of:

- Business rules
- Entity relationships
- Referential integrity
- Uniqueness constraints
- Hierarchical consistency
- Temporal consistency
- Lifecycle rules

Integrity MUST NOT depend on database-specific mechanisms.

### 2.2 Persistence independence

SystemViewer supports multiple persistence implementations:

- Relational database storage (PostgreSQL)
- In-memory storage

Both implementations MUST provide equivalent domain behavior.

Persistence adapters are responsible for storing and retrieving domain data  
while preserving the guarantees established by the domain.

Database constraints MAY provide additional defensive safeguards,
but MUST NOT replace domain validation.

### 2.3 Atomicity and concurrency

Domain operations MUST preserve integrity under concurrent access.

Validation and persistence MUST be performed atomically.

The persistence implementation MUST provide the synchronization and transaction mechanisms required  
to guarantee this behavior.

## 3. File Organization

The data model is split into multiple DBML files.  
Each file represents a coherent family of entities.

- [system-node.dbml](./modules/system-node.dbml)
- [dependency.dbml](./modules/dependency.dbml)
- [capability.dbml](./modules/capability.dbml)
- [service-component.dbml](./modules/service-component.dbml)
- [organization.dbml](./modules/organization.dbml)
- [actor.dbml](./modules/actor.dbml)
- [deployment.dbml](./modules/deployment.dbml)
- [hosting.dbml](./modules/hosting.dbml)
- [network.dbml](./modules/network.dbml)
- [healthiness.dbml](./modules/healthiness.dbml)
- [label.dbml](./modules/label.dbml)
- [lifecycle.dbml](./modules/lifecycle.dbml)
- [protocol.dbml](./modules/protocol.dbml)
- [technology.dbml](./modules/technology.dbml)
- [vendor.dbml](./modules/vendor.dbml)

Each DBML file MUST be self-documenting and follow the same structure.

## 4. DBML File Structure

Every DBML file MUST contain the following sections, in this order:

1. Header (explains the purpose & scope of the file, in 1 or 2 lines)
2. Models (contains DBML definitions)
3. Modeling Decisions (documents intentional modeling choices and their rationale)
4. Integrity Constraints (contains constraints applicable to the entities)

## 5. Modeling Conventions

- Use singular names for tables
- Use snake_case for table and column names
- Use explicit foreign key references
- Use primary keys to identify entities
- Use NOT NULL annotations for mandatory attributes
- Preserve UNIQUE annotations whenever expressible in DBML
- Document constraints that cannot be represented directly in DBML
- Use notes to clarify non-obvious column semantics
- Avoid duplicating modeling decisions across files

Relationships between entities defined in different files MUST reference their owning model definitions.

## 6. Evolution and Validation

The data model is developed incrementally.

Changes affecting relationships with other entity families MUST also be reviewed for cross-model consistency.

## 7. AI Agent Guidelines

AI agents working on the data model MUST follow the project's root `AGENTS.md` instructions.  
The following guidelines complement those instructions and apply specifically to data modeling activities.

AI agents working on the data model MUST:

- Read this README before modifying any model
- Review all the DBML files and their documented modeling decisions
- Respect accepted modeling decisions and never modify validated decisions without prior approval
- Respect all integrity constraints
- Avoid introducing persistence-specific business rules
- Preserve conceptual consistency and avoid duplicating concepts, attributes or constraints
- Respect entity family boundaries and avoid unnecessary coupling
- Explicitly identify cross-family impacts
- Consider documented future requirements without introducing speculative complexity
- Keep modeling documentation synchronized with the model

When proposing changes, agents MUST:

- Explain the problem and the proposed changes
- Identify impacts on the existing model, including related entities, relationships, constraints and modeling decisions
- Present relevant alternatives and trade-offs when significant design choices are involved
- Provide recommendations before suggesting implementation

When a modeling ambiguity or significant design issue is identified, agents MUST explicitly raise it rather than silently making assumptions
