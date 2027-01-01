# Global Modeling Decisions

This document defines the modeling decisions that apply across the entire SystemViewer data model.

These decisions are authoritative and MUST be respected by all data model modules.

## 1. Domain-driven Integrity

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

## 2. Persistence Independence

The data model MUST remain independent of the persistence implementation.  
SystemViewer supports multiple persistence implementations:

- Relational database storage (PostgreSQL)
- In-memory storage

Both implementations MUST provide equivalent domain behavior.

Persistence adapters are responsible for storing and retrieving domain data  
while preserving the guarantees established by the domain.

Database constraints MAY provide additional defensive safeguards,  
but MUST NOT replace domain validation.

## 3. Atomicity and Concurrency

Domain operations MUST preserve integrity under concurrent access.

Validation and persistence MUST be performed atomically.

The persistence implementation MUST provide the synchronization and transaction mechanisms required  
to guarantee this behavior.

## 4. Portable Identifiers

Business entities MUST use UUID identifiers (preferably UUID7).

Identifiers MUST:

- Be globally unique
- Remain immutable throughout the entity lifecycle
- Be preserved during import and export
- Be generated independently of the persistence mechanism

Technical or internal entities MAY use local identifiers when portability is not required.
