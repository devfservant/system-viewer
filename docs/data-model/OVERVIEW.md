# Data Model Overview

## 1. Purpose

The System Viewer data model provides a structured representation of an enterprise information system, from business capabilities to underlying technical infrastructure.

It supports:
- Enterprise and solution architecture documentation
- Application and technology mapping
- Deployment and hosting representation
- Network architecture visualization
- Dependency and impact analysis

## 2. Architectural levels

The model separates five main architectural concerns:

| Level | Main entities | Responsibility |
|---|---|---|
| Business | System Node, Capability | Represent the information system and what it provides |
| Application | Service Component, Service Component Group | Represent its logical and technical building blocks |
| Operational | Deployment | Represent operational realizations of Service Components |
| Technology | Technology Product, Technology Version | Describe the technologies used by Service Components |
| Infrastructure | Hosting Resource, Network | Represent hosting infrastructure and network context |

## 3. Key modeling principles

### Separation of concerns

- A Capability describes what the system provides
- A Service Component describes how it is technically implemented
- A Deployment represents an operational realization of a Service Component
- A Hosting Resource represents the infrastructure supporting a Deployment
- A Network represents a logical network boundary or zone

Hosting Resources and Networks are not System Nodes or Service Components.

### Reusable infrastructure

Hosting Resources are independent entities and can be shared by multiple Deployments.

The `deployment_hosting_resource` association describes the role of each Hosting Resource within a Deployment, such as `runtime`, `database`, `storage` or `monitoring`.

Shared resources must not be duplicated simply because several Deployments use them.

### Technology independence

Technology Products are classified through Technology Types and associated with Vendors.

Technology Versions are associated with Service Components through `service_component_technology`.

This represents the theoretical technology stack, not necessarily the actual runtime inventory.

### Cloud-provider independence

Hosting Resource Kinds define generic resource classifications.

Hosting Resource Types represent concrete provider-specific products or services.

For example, Azure Kubernetes Service and Google Kubernetes Engine share the `kubernetes_cluster` kind while retaining distinct resource types and vendors.

### Independent hierarchies

Two distinct hierarchies are maintained:

- `hosting_resource.parent_id`: physical, logical, administrative or architectural resource organization
- `network.parent_id`: logical network organization

The `hosting_resource_network` association connects Hosting Resources to their logical network context.

### Controlled granularity

The model supports both architectural resources and detailed technical resources without requiring exhaustive inventories.

For example, Kubernetes Pods can be represented, but individual Pods do not need to be documented.

### Domain integrity

All integrity constraints MUST be enforced by the domain layer, independently of the persistence implementation.

## 4. Entity relationship overview

```mermaid
flowchart TB
    subgraph BUSINESS["Business"]
        SN["System Node"]
        CAP["Capability"]
    end

    subgraph APPLICATION["Application"]
        SC["Service Component"]
        SCG["Service Component Group"]
    end

    subgraph OPERATIONAL["Operational"]
        DEP["Deployment"]
    end

    subgraph TECHNOLOGY["Technology"]
        SCT["Service Component Technology"]
        TV["Technology Version"]
        TP["Technology Product"]
        TT["Technology Type"]
        V["Vendor"]
    end

    subgraph HOSTING["Hosting"]
        DHR["Deployment Hosting Resource"]
        HR["Hosting Resource"]
        HRT["Hosting Resource Type"]
        HRK["Hosting Resource Kind"]
        DHRR["Deployment Hosting Role"]
    end

    subgraph NETWORK["Network"]
        HRN["Hosting Resource Network"]
        N["Network"]
        NK["Network Kind"]
    end

    SN --> CAP
    SN --> SC
    SCG --> SC
    CAP -.-> SC
    SC --> DEP

    SC --> SCT
    SCT --> TV
    TV --> TP
    TP --> TT
    TP --> V

    DEP --> DHR
    DHR --> HR
    DHR --> DHRR

    HR --> HRT
    HRT --> HRK
    HRT --> V
    HR --> HR

    HR --> HRN
    HRN --> N
    N --> NK
    N --> N
```

*Conceptual overview only. Refer to the individual DBML modules for exact relationships, cardinalities and integrity constraints.*

## 5. DBML modules

| Module | Responsibility |
|---|---|
| `vendor.dbml` | Vendor catalogue |
| `system-node.dbml` | System Nodes and business architecture |
| `service-component.dbml` | Service Components and their organization |
| `deployment.dbml` | Operational Deployments |
| `technology.dbml` | Technology catalogue and associations |
| `hosting.dbml` | Hosting Resource catalogue, instances and deployment associations |
| `network.dbml` | Logical networks and Hosting Resource membership |

## 6. Source of truth

The individual DBML modules are the **single source of truth** for the data model.

They define:
- Entities and attributes
- Relationships and references
- Catalogue records
- Modeling decisions
- Domain integrity constraints

This document provides a high-level overview only.

It MUST NOT introduce modeling rules or constraints that are not defined in the corresponding DBML modules.
