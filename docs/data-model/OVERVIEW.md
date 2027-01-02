
# Data Model Overview

## 1. Purpose

The SystemViewer data model provides a structured representation of an enterprise information system and its business, application and technical architecture.

It covers:
- Business and technical capabilities
- Application building blocks and their dependencies
- Actors and organizational structures
- Operational deployments and health
- Technologies, hosting resources and networks

The model is designed to support architecture documentation, visualization, dependency analysis and impact assessment.

## 2. Conceptual Model

The data model is organized around several interconnected architectural domains.

### 2.1 System Structure

System Nodes provide the common foundation for the functional and technical building blocks of the information system.

They include:
- Capabilities and Capability Groups
- Service Components and Service Component Groups
- System Actors and End Users

Capabilities represent sufficiently granular functional or technical capabilities associated with a single Service Component.

Service Components represent the logical and technical building blocks of the information system.

Actors represent the human or organizational entities that interact with or enable capabilities.

### 2.2 Relationships and Dependencies

The model distinguishes between structural membership and dependencies.

System Node hierarchies organize architectural elements through membership relationships.

Dependencies represent relationships between System Nodes, describing how they rely on or interact with each other.

Dependencies can be characterized by:
- Dependency kind
- Protocol
- Execution order
- Additional metadata and labels

### 2.3 Organization and Ownership

Organizations represent the organizational structure associated with the information system.

They can be associated with actors and Service Components, providing organizational context and ownership information.

### 2.4 Operational Architecture

Service Components can have one or more Deployments representing their operational realizations.

Deployments are associated with Hosting Resources that represent the physical, virtual, cloud or SaaS resources participating in the technical architecture.

Hosting Resources can be organized hierarchically and associated with logical Networks.

### 2.5 Technology Architecture

The Technology domain describes the technologies used by Service Components.

It distinguishes:
- Technology Types
- Technology Products
- Technology Versions
- Vendors

The technology stack represents the theoretical technologies associated with a Service Component, rather than an exhaustive inventory of deployed runtime technologies.

### 2.6 Operational Health and Lifecycle

The model captures two distinct dimensions of status:

- Lifecycle: the evolution of a System Node throughout its lifecycle
- Healthiness: the operational health history of Deployments

Health information can be used to identify potentially impacted Service Components and Capabilities through the dependency graph.

### 2.7 Classification and Metadata

Labels provide a flexible classification mechanism for System Nodes and Dependencies.

They support categorization and filtering without introducing additional domain-specific attributes into the entities themselves.

## 3. Conceptual Relationships

The following diagram provides a high-level view of the main entities and their relationships.

```mermaid
flowchart TB
    subgraph STRUCTURE["System Structure"]
        SN["System Node"]
        CAP["Capability"]
        CAPG["Capability Group"]
        SC["Service Component"]
        SCG["Service Component Group"]
        ACT["System Actor / End User"]

        SN --> CAP
        SN --> SC
        SN --> ACT
        CAPG --> CAP
        SC --> CAP
        SC --> CAPG
        SCG --> SC
    end

    subgraph ORGANIZATION["Organization"]
        ORG["Organization"]
        ORG --> ACT
        ORG --> SC
    end

    subgraph RELATIONSHIPS["Relationships"]
        DEP["Dependency"]
        PROT["Protocol"]
        SN --> DEP
        DEP --> SN
        DEP --> PROT
    end

    subgraph OPERATIONS["Operational Architecture"]
        DEPLOY["Deployment"]
        HEALTH["Healthiness"]
        SC --> DEPLOY
        DEPLOY --> HEALTH
    end

    subgraph TECHNOLOGY["Technology"]
        TECH["Technology Stack"]
        VENDOR["Vendor"]
        SC --> TECH
        TECH --> VENDOR
    end

    subgraph INFRASTRUCTURE["Infrastructure"]
        HR["Hosting Resource"]
        NET["Network"]
        DEPLOY --> HR
        HR --> NET
        HR --> VENDOR
    end

    subgraph CROSSCUTTING["Cross-cutting Information"]
        LC["Lifecycle"]
        LABEL["Label"]
        SN --> LC
        SN --> LABEL
        DEP --> LABEL
    end
```

Conceptual overview only. Refer to the individual DBML modules for exact relationships, cardinalities and integrity constraints.

## 4. DBML Module Catalog

The data model is split into cohesive modules, each covering a specific entity family or architectural domain.

| Module | Purpose |
|---|---|
| `system-node.dbml` | Defines System Nodes, their kinds, specialization points and membership hierarchy |
| `capability.dbml` | Defines Capability specialization, nature and associated functional or technical assets |
| `service-component.dbml` | Defines Service Component specialization, nature and organizational ownership |
| `dependency.dbml` | Defines dependencies between System Nodes and their execution characteristics |
| `protocol.dbml` | Defines the protocol catalogue and OSI layer classification |
| `organization.dbml` | Defines organizational entities, levels and hierarchy |
| `actor.dbml` | Defines actor specialization and organizational association |
| `deployment.dbml` | Defines operational realizations of Service Components |
| `healthiness.dbml` | Defines deployment health status and historical health events |
| `lifecycle.dbml` | Defines lifecycle statuses and lifecycle event history for System Nodes |
| `technology.dbml` | Defines technology types, products, versions and Service Component technology associations |
| `vendor.dbml` | Defines vendors providing technology products, hosting products and services |
| `hosting.dbml` | Defines hosting resource kinds, types, resources and Deployment associations |
| `network.dbml` | Defines logical networks, their hierarchy and Hosting Resource associations |
| `label.dbml` | Defines labels, categories and associations with System Nodes and Dependencies |

Each module is documented independently and contains its own models, Modeling Decisions and Integrity Constraints.

## 5. Scope and Modeling Boundaries

The data model intentionally focuses on architectural representation rather than exhaustive technical inventory or operational control.

Examples of these boundaries include:
- Deployments represent logical operational realizations, not necessarily every runtime instance
- Hosting Resources can be documented at different levels of granularity
- Networks represent logical network contexts, not network connectivity or traffic flows
- Technology associations represent the theoretical technology stack, not necessarily the actual runtime inventory
- Dependencies describe architectural relationships and do not constitute an orchestration mechanism
- Healthiness records operational observations without requiring a centralized monitoring or aggregation engine

The model can represent partial architectural information without requiring every technical detail to be documented.

## 6. Documentation Structure and Source of Truth

The data model documentation is organized into distinct documents with different responsibilities:

| Document | Responsibility |
|---|---|
| `README.md` | Documentation entry point, organization and conventions |
| `OVERVIEW.md` | Informative conceptual overview of the data model |
| `MODELING-DECISIONS.md` | Normative global modeling decisions |
| `AGENTS.md` | Normative guidelines for AI agents |
| `ROADMAP.md` | Prospective evolutions and open topics |
| `modules/*.dbml` | Normative entity definitions, modeling decisions and integrity constraints |

The individual DBML modules are the authoritative source for the detailed data model.

This overview is informative and MUST NOT introduce modeling rules, relationships or constraints that are not defined in the corresponding normative documentation.
