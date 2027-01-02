# SystemViewer — Data Model

## 1. Purpose

This directory contains the data model of SystemViewer.

The model describes the business and technical concepts managed by SystemViewer,  
their relationships and their integrity requirements.

The data model is designed to be independent of the persistence implementation.

## 2. Architecture Principles

The data model follows the global modeling decisions documented in [MODELING-DECISIONS.md](./MODELING-DECISIONS.md).

These decisions are normative and apply to all data model modules.

## 3. File Organization

The data model documentation is organized as follows:

- [OVERVIEW.md](./OVERVIEW.md) — Informative conceptual overview of the data model
- [AGENTS.md](./AGENTS.md) — Normative guidelines for AI agents
- [MODELING-DECISIONS.md](./MODELING-DECISIONS.md) — Normative global modeling decisions
- `modules/` — DBML modules containing local normative modeling decisions and integrity constraints
- [ROADMAP.md](./ROADMAP.md) — Prospective evolutions and open topics

Each `modules/` DBML file represents a coherent family of entities:

- [system-node.dbml](./modules/system-node.dbml)
- [dependency.dbml](./modules/dependency.dbml)
- ...

The [Data Model Overview](./OVERVIEW.md) provides an introduction to the conceptual model and a catalog of all DBML modules.  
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

AI agents working on the data model MUST follow:

- The repository-level [AGENTS.md](../../AGENTS.md)
- The data model specific guidelines defined in [AGENTS.md](./AGENTS.md)
