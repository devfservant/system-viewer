# Architectural Baseline

**Status:** Working Baseline

## 1. Architectural Structure

SystemViewer is organized around four major architectural areas:

1. Technical Foundation
2. Domain Core
3. Domain Applications
4. Extensions

## 2. Technical Foundation

Product-agnostic technical capabilities, designed for potential reuse across projects.

Initial modules:

- Authentication
- User Administration
- Internationalization (front-end)
- Error Management
- Logging and Observability

Modules MUST maintain clear responsibilities and remain independent of domain-specific business rules.

Conceptual modularity does not necessarily imply physical separation into packages or services.

## 3. Domain Core

The Domain Core represents the pure architectural domain of SystemViewer.

It owns the concepts, entities, relationships, constraints and business rules required to represent an Information System.

Principles:

- Conceptually unified domain core
- Internal organization into business subdomains where appropriate
- Technology and presentation independence
- No dependency on domain applications
- No dependency on operational observability mechanisms

The Domain Core is the authoritative owner of the domain data model:

- Conceptual Data Model
- Logical Data Model
- Physical Data Model

Its detailed decomposition remains to be established.

## 4. Domain Applications

Two independent applications consume the same Domain Core.

### 4.1 System Explorer

Front-office application responsible for exploring and consulting the architectural representation of an Information System.

### 4.2 System Modeling

Back-office application responsible for creating, modifying and administering the architectural representation of an Information System.

Both applications:

- MUST rely on the same Domain Core
- MUST NOT maintain competing definitions of the domain model
- MAY share UI components and application services
- MUST retain distinct responsibilities

## 5. Extensions

Extensions provide additional capabilities without unnecessarily expanding the Domain Core.

### 5.1 End-of-Life Management

Manages technology lifecycle information, including end-of-life and end-of-support information.

Lifecycle assessment belongs to this extension, not the Domain Core.

### 5.2 Operational Observability

Collects and exposes operational information about components and relationships.

Initial architectural direction:

- Independently deployed Telemetry Collector
- Potentially multiple specialized collectors
- Common event contract
- Dedicated backend ingestion API
- Stable identifiers referencing Domain Core entities
- Event timestamps and idempotent processing
- Separation between current operational state and event history

Absence of telemetry MUST NOT automatically imply a DOWN state.

Operational state MUST remain separate from structural domain definitions.

### 5.3 Repository Integrations

Integrates SystemViewer with external source code repositories and development platforms.

These integrations remain independent of the Domain Core.

## 6. Architectural Boundaries

| Area | Responsibility |
|---|---|
| Technical Foundation | Cross-cutting technical capabilities |
| Domain Core | Pure architectural domain and data model |
| System Explorer | Front-office exploration |
| System Modeling | Back-office modeling and administration |
| End-of-Life | Technology lifecycle management |
| Operational Observability | Operational telemetry and state |
| Repository Integrations | External repository connectivity |

These boundaries define conceptual responsibilities. Physical deployment, packaging and communication mechanisms remain open.

## 7. Open Architectural Topics

The following subjects remain to be investigated:

- Domain Core decomposition into subdomains
- Domain entities, aggregates and relationships
- Conceptual, logical and physical data models
- Technical Foundation module boundaries
- Application and extension contracts
- Backend and frontend architecture
- API and integration conventions
- Operational event schema and ingestion strategy
- Collector deployment and scaling
- Technology stack and packaging decisions
- Security and authorization boundaries

## 8. Next Steps

1. Review the existing Domain Core data model
2. Identify domain subdomains and responsibilities
3. Define entities, relationships and business invariants
4. Establish the conceptual and logical data models
5. Assess implications for applications and extensions
